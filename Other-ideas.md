## WAL

### Overview

For use with Optimized OR-Sets, servers as actors, clients in passive mode. The trick here is that clients want to perform `add` operations, but can't independently allocate the dots used to uniquely identify added elements.

Fundamental problem: an in-doubt `add` operation is not idempotent and cannot be retried against a different server. A client with an in-doubt `add` cannot sync its CRDT state until that operation is resolved. (At best it could sync everything *but* the in-doubt elements, but that adds all sorts of hairiness.) With an Optimized OR-Set, even if it can contact the same server, a client can't determine the result of an `add` from the CRDT state; an existing element might be the result of a concurrent `add`, and a nonexistent element might be the result of an intervening `remove`.

Concept: clients locally generate a unique ID for an `add`, the server handling the `add` maps this to a version-vector dot, the (*unique ID*, *dot*) association is recorded in a write-ahead log before the write actually executes. Once the association is in the WAL, *dot* and all subsequent versions will reflect the `add` operation, and the client can merge *dot* in.

Each server maintains a WAL, ARIES-style, for durably guaranteed writes.

### Sketch

Operations:
- Client generates UID for write tracking, begins write request with UID included
- Server indicates WAL LSN lower bound, pre-write logical clock to client
- Client sends payload
- Server allocates dot for element
- Server commits `(e, uid, dot)` tuple to WAL
- Server writes updated CRDT to storage
- Server sends `(e, uid, dot)` confirmation to client (and/or to tracking queue/record)
- Client acks write
- (Recovery) Client polls server for outcome of `add(e, uid)`, based on LSN
- (Error) Server records 'aborted *uid*' entry in WAL on network error/timeout/etc.?

Client states:
- **Pending**: add performed locally, not sent
- **Located**: server ID, clock+LSN obtained, body not sent
- **Sent**: body sent, no dot
- **Succeeded**: dot obtained

Client recovery from **Sent** state (when no response received):
- Have server ID, lower bounds on LSN and pre-write logical clock.
- Possible server states:
 - no record of write (never made it to WAL)
 - write still in progress, not yet in WAL (server partitioned?)
 - recorded in WAL (== in server's current version)
 - server is administratively marked permanently dead at cluster level (e.g. it burned up)
- Note that server could be partitioned.
- Server's logical clock and WAL could have advanced arbitrarily far past their pre-write positions before write was actually committed.
- WAL between pre-write position and current position will contain the commit record (i.e. the dot) iff write was performed.
- If server is down/partitioned, can't determine state.

### Thoughts

Consider:
- Establishing an *upper* bound on LSN and/or logical clock
 - If server is up: get its current state
 - If server is down: ???
- Servers with lease periods + replicated WAL, Chubby/BigTable style
 - On lease expiration/takeover, WAL replicas should write a tombstone
 - Would need to think hard about the guarantees here
 - If a server had time issues (GC/thrashing/forkbombed/etc) and its lease expired, could we guarantee its replicated WAL writes would fail? What if it wrote its local WAL record and one replica before then, 2/3 total?
 - Partitioned server with 1/3 replicas: can't establish majority
 - 5 replicas: 1 local, 4 remote, quorum 3; 1 local + 2 remote = quorum
 - WAL takeover logic: highest LSN wins, *not* majority!
 - Server writes local WAL record, loses lease
  - WAL replicas block its writes
  - on takeover, WAL replicas write tombstones
  - 
- write WAL to Riak: `<server>/<LSN>`, W=N for [read-your-own-writes][riak-ec]
 - with [If-None-Match][riak-http-store] to help avoid dups?
 - would really want stronger consistency guarantees
 - Cold WAL read (server partitioned):
  - UID found: usable
  - UID not found: can't conclude anything

Using a WAL guarantees that a client can determine the result of a write operation if it can contact the server. If the WAL is replicated, a positive result (either success or aborted) from a cold read is valid, but a negative result (not found) is inconclusive. 

Really want libDistributedARIES (but not libPaxos)!

### Infrastructure

- [BookKeeper][], ZK-based distributed WAL; see also [*Building Applications with ZooKeeper* reference][BookKeeper-safari]

[100-continue]: http://www.w3.org/Protocols/rfc2616/rfc2616-sec8.html#sec8.2.3
[riak-ec]: http://docs.basho.com/riak/latest/theory/concepts/Eventual-Consistency/
[riak-http-store]: http://docs.basho.com/riak/latest/dev/references/http/store-object/
[BookKeeper]: http://zookeeper.apache.org/bookkeeper/
[BookKeeper-safari]: http://proquest.safaribooksonline.com.proxy.lib.umich.edu/book/databases/hadoop/9780596521974/building-applications-with-zookeeper/id3454343?reader=html