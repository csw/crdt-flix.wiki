### Overview

For use with Optimized OR-Sets, servers as actors, clients in passive mode. The trick here is that clients want to perform `add` operations, but can't independently allocate the dots used to uniquely identify added elements.

Fundamental problem: an in-doubt `add` operation is not idempotent and cannot be retried against a different server. A client with an in-doubt `add` cannot sync its CRDT state until that operation is resolved. (At best it could sync everything *but* the in-doubt elements, but that adds all sorts of hairiness.) With an Optimized OR-Set, even if it can contact the same server, a client can't determine the result of an `add` from the CRDT state; an existing element might be the result of a concurrent `add`, and a nonexistent element might be the result of an intervening `remove`.

Concept: clients locally generate a unique ID for an `add`, the server handling the `add` maps this to a version-vector dot, the (*unique ID*, *dot*) association is recorded in a write-ahead log before the write actually executes. Once the association is in the WAL, all subsequent versions of the CRDT from that server are guaranteed to reflect the `add` operation, starting with *dot*. Explicitly, durably recording the mapping from *unique ID* to *dot* allows a client to determine the result of any write once it is able to reach a sufficiently recent copy of the log.

### Sketch

Clients keep track of the last logical clock value (in the CRDT version vector already) and the last reported LSN they've seen from a given server.

Operations:
- Client generates UID for write tracking, sends write request with UID included
- Server allocates dot for element
- Server commits `(e, uid, dot)` tuple to WAL
- Server writes updated CRDT to storage (DB)
- Server sends `(e, uid, dot)` confirmation to client (and/or to tracking queue/record)
- Client acks write
- (Recovery) Client polls server for outcome of `add(e, uid)`, based on LSN
- (Error) Server records 'aborted *uid*' entry in WAL on network error/timeout/etc.?

Client states:
- **Pending**: add performed locally, not sent
- **Sent**: request sent, no dot
- **Succeeded**: dot obtained

Client recovery from **Sent** state (when no response received):
- Have server ID, lower bounds on LSN and pre-write logical clock.
- Contact server, ask for the result of an operation from client *C* with uid *uid*, with an LSN after the given lower bound.
- Possible server states:
 - no record of write (never made it to WAL)
 - write still in progress, not yet in WAL (server partitioned?)
 - recorded in WAL (therefore reflected in server's current version)
 - server is administratively marked permanently dead at cluster level (e.g. it burned up)
- The server could be partitioned, and the client temporarily unable to reach it.
- Server's logical clock and WAL could have advanced arbitrarily far past their pre-write positions before write was actually committed.
- WAL between pre-write position and current position will contain the commit record (i.e. the dot) iff write was performed.

### Initial handshake + LSN reporting

At the cost of an extra round-trip, the client could reduce its exposure to network problems and obtain a better bound on the LSN lower bound.

The client would send its request with `Expect: 100-continue`, and then await a `100 Continue` response from the server, which would include headers indicating its current LSN and logical clock value. The client would record these and then send the actual request body.

Given an error before the complete request body has been sent, the client could safely retry against any other server.

This would add an additional client state:
- **Located**: server ID, clock+LSN obtained, body not sent

### Thoughts

Using a WAL guarantees that a client can determine the result of a write operation if it can contact the server. 

Consider:
- Establishing an *upper* bound on LSN and/or logical clock
 - If server is up: get its current state
 - If server is down: ???

### Replicated WAL

If the WAL is replicated, a positive result (either success or aborted) from a cold read is valid, but a negative result (not found) is inconclusive. 

Really want libDistributedARIES (but not libPaxos)!

### Replicated WAL with leases

Servers with lease periods + replicated WAL, Chubby/BigTable style. On lease expiration/takeover, WAL replicas should write a tombstone. If a cold WAL read finds a tombstone, that's a definite negative result.

Takeover issues:
 - Would need to think hard about the guarantees here
 - If a server had time issues (GC/thrashing/forkbombed/etc) and its lease expired, could we guarantee its replicated WAL writes would fail? What if it wrote its local WAL record and one replica before then, 2/3 total?
 - Partitioned server with 1/3 replicas: can't establish majority
 - 5 replicas: 1 local, 4 remote, quorum 3; 1 local + 2 remote = quorum
 - WAL takeover logic: highest LSN wins, *not* majority
  - But need to consider partition/quorum/commit issues to ensure writes are not lost due to takeover during partition
  - Server must *write* to a quorum of replicas
  - Takeover must *involve* a quorum of replicas
  - Highest LSN visible among that quorum is treated as the end of the log, tombstone appended
 - Server writes local WAL record, loses lease
  - WAL replicas block its writes
  - on takeover, WAL replicas write tombstones

### Riak WAL

- write WAL to Riak: `<server>/<LSN>`, W=N for [read-your-own-writes][riak-ec]
 - DW=N? DW=quorum? PW=quorum?
 - with [If-None-Match][riak-http-store] to help avoid dups?
 - would want to clarify the visibility/consistency guarantees here
 - have to consider handoff/failover issues
 - DW=N

### Performance

Naturally WALs and LSNs would be per-server, not per-CRDT.

Sending write results to something like memcached under `/<client>/<uid>` in the normal case would obviously be better than actually reading the WAL. Also see below.

Events (no group commit):
 1. Client: `POST /<key>` (C -> S)
 1. Server: `100 Continue` + (LSN, clock) (S -> C)
 1. Client: `add(e, uid)` (C -> S)
 1. Server: append `(ADD, e, uid, dot)` to WAL (WAL write)
 1. Server: write updated CRDT to DB (DB write)
 1. Server: send `(ok, uid -> dot, LSN)` reply (S -> C)

Total latency: 2 client-server round-trips + WAL write + DB write.

We could maybe count time for the client to record the LSN, clock, and dot, but I'm not sure it's that relevant.

As an optimization, if a client knows which server it's communicating with (either from the hostname or an existing HTTP connection), it can use a cached LSN position and logical clock value. This saves a round-trip at the cost of giving a worse lower bound on the log search. It also increases the window of uncertainty; any error after the full request has been sent leaves the write in doubt. 

Note: this 'optimization' is probably a better tradeoff in general, especially if these values are periodically updated/broadcast, and the above should probably be changed to treat it as the normal case.

Events (no group commit, skip initial LSN update):
 1. Client: `POST /<key>: add(e, uid)` (C -> S)
 1. Server: append `(ADD, e, uid, dot)` to WAL (WAL write)
 1. Server: write updated CRDT to DB (DB write)
 1. Server: send `(ok, uid -> dot, LSN)` reply (S -> C)

Total latency: 1 client-server round-trip + WAL write + DB write.

#### Group commit performance

Group commit is an obvious direction to explore here. 

Events (using group commit):
 1. Client: `POST /<key>: add(e, uid)` (C -> S)
 1. Server: wait for other writes (group commit period)
 1. Server: append `(ADD, e, uid, dot)` entries for group to WAL (WAL write)
 1. Server: write updated CRDT to DB (DB write)
 1. Server: send `(ok, uid -> dot, LSN)` reply (S -> C)

Total latency: 1 client-server round-trip + group commit period + WAL write + DB write.

Would WAL writes need to be issued sequentially? As soon as a group commit period ends, the write request for the current log record LSN=*L* would be issued. Incoming writes for different CRDTs could be accumulated for *L*+1 as normal. In principle, non-overlapping log records could be committed out of order if holes in the log were killed on takeover (olive-day style), I think. But we probably shouldn't have multiple independent writes to a single CRDT in flight at once.

### Retention

As in other WAL scenarios, keeping log records permanently would not be ideal. At periodic checkpoints, all logged operations could be flushed into ordered per-client result queues.

Ensuring that clients check and ack their result queues regularly while they are performing writes should ensure that any given client can only accumulate a relatively small queue of results. Ill-behaved clients accumulating results past an age or size threshold could have their queues trimmed.

The normal path would be to pass results directly to clients in HTTP responses. Clients could ack these in a subsequent HTTP request (in the same connection); servers could track acked responses, record them at checkpoints, and skip sending them to result queues.

### Infrastructure

- [BookKeeper][], ZK-based distributed WAL; see [docs][BookKeeper-docs] and also [*Building Applications with ZooKeeper* reference][BookKeeper-safari].
- Apache [Helix][], ZK-based cluster management, used in [Skuld][]. Considerable overlap with Riak Core; not sure whether it does leases etc.

[100-continue]: http://www.w3.org/Protocols/rfc2616/rfc2616-sec8.html#sec8.2.3
[riak-ec]: http://docs.basho.com/riak/latest/theory/concepts/Eventual-Consistency/
[riak-http-store]: http://docs.basho.com/riak/latest/dev/references/http/store-object/
[BookKeeper]: http://zookeeper.apache.org/bookkeeper/
[BookKeeper-docs]: http://zookeeper.apache.org/bookkeeper/docs/r4.2.2/
[BookKeeper-safari]: http://proquest.safaribooksonline.com.proxy.lib.umich.edu/book/databases/hadoop/9780596521974/building-applications-with-zookeeper/id3454343?reader=html
[Helix]: http://helix.incubator.apache.org/
[Skuld]: https://github.com/Factual/skuld