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

A WAL entry ensures that a given update is written to the database *and* durably acknowledged to the dispatcher (and ultimately the client). Both database writes and update acknowledgement are idempotent; they must be performed at least once, and once they are both known to have succeeded, the WAL record is no longer needed.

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

When a worker is instantiated for an existing CRDT, it must get the last known logical clock value from the logical clock service and read the CRDT from the database. For the time being, it will assume read-your-writes consistency and crash if the DB version is older than the last version written. (Selective recovery would also work.)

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

This maintains an ETS `ordered_set` tracking the outstanding WAL records, and is notified when a DB write or dispatcher update has been confirmed. The first element always indicates the appropriate starting LSN for recovery. This should periodically be written to the log header.

TODO: relate LSN to file offset

### Logical clock service

Logical clocks are kept per CRDT for Optimized OR-Sets. A server must not reuse a logical clock value; at the same time, a value may have been generated and logged but not written to the DB.

Each server must therefore keep a persistent set of logical clocks for known CRDTs. To prevent reuse, at startup time, the WAL recovery process must proceed from the last checkpoint and record any newer logical clock values seen.

A public ETS table checkpointed with `tab2file/3` should be fine; concurrent updates to a public table wouldn't be a problem, since they would only be incrementing clock values. CRDT workers could therefore directly update their clock record with `update_counter/3`. Setting `{write_concurrency,true}` would be in order.

### Recovery

Note: this is a simple, conservative scheme leaving plenty of room for optimization.

On startup, the WAL service will open its log file and determine the first outstanding LSN. That and all subsequent LSNs will need to be recovered. While recovery is taking place, no external requests may be accepted.

For each WAL entry, the owning CRDT process will be started in recovery mode if needed; it must look up the current value from the database. It will then be sent each WAL entry in turn. 

Any entry with a newer logical clock than is observed in the database must be written to the DB. The dispatcher must be notified about each entry.

Once the end of the log is reached, the WAL service will verify that each CRDT worker has successfully recovered, take a new checkpoint, and begin accepting requests.
