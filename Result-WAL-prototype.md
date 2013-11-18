## Phase 1

No replicated logs, no HTTP.

Clients send requests to dispatcher, dispatcher tracks request state and hands off to server, server keeps WAL and performs CRDT updates.

### Update Request

Contains:
 - client ID
 - request ID (unique per-client)
 - CRDT key
 - operations (opaque `term()` payload)
 - state
 - server
 - LSN lower bound
 - LSN
 - logical clock (dot)

### WAL entry

For an initial implementation, each WAL record will hold a single set of changes against a single CRDT.

Each WAL entry contains:
 - LSN
 - timestamp (wall clock)
 - CRDT key
 - CRDT logical clock value for result dot
 - client ID
 - request ID
 - operations (verbatim, from client)

### Dispatcher

Given

### Update worker

Each active update request has a corresponding update worker process, a `gen_fsm`, to drive its execution.

States:
 - init: request received, must select a server
 - issued: request sent to server, LSN lower bound recorded
 - succeeded: server performed operation, dot recorded
 - acked: terminal state, client acknowledged success

### CRDT Server

Each node runs a set of per-CRDT `gen_server` instances, each serving as an Optimized OR-Set actor and update ordering/resolution context. 

### CRDT worker

A `gen_server` managing a single CRDT.

When a worker is instantiated for an existing CRDT, it must get the last known logical clock value from the logical clock service and read the CRDT from the database. If the DB is behind, it must perform recovery.

On a client update, a worker:
 1. validates the request
 1. allocates a logical clock value
 1. applies the update to a local CRDT instance
 1. writes a WAL record
 1. concurrently:
  - updates the DB
  - reports the LSN, logical clock value, etc. to the update request service

### WAL service

Each CRDT server runs a WAL service managing a local write-ahead log, stored on disk.

### Logical clock service

Logical clocks are kept per CRDT for Optimized OR-Sets. A server must not reuse a logical clock value; at the same time, a value may have been generated and logged but not written to the DB.

Each server must therefore keep a persistent set of logical clocks for known CRDTs. To prevent reuse, at startup time, the WAL recovery process must proceed from the last checkpoint and record any newer logical clock values seen.

