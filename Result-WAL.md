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
- Server sends `(e, uid, dot)` confirmation to client (and/or to tracking queue/record), concurrent with CRDT write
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

If a client is eventually able to contact the server a write was submitted to, it will be able to determine the state of the write and make progress. A server which is indefinitely or permanently unreachable will block clients with in-doubt writes.

#### Determining write states

Asynchronous / read-only WAL replication could help for resolving the state of an in-doubt write when a server is dead or unreachable. 

Information:
 - Last LSN written to WAL replica
 - CRDT, UID, and LSN lower bound from client write request
 - Last observed CRDT version from the server in the DB (highest logical clock value)

All log entries would be read, starting from the lower bound. This would require a high degree of assurance that all extant CRDT versions had been read, including stray ones on secondary nodes due to hinted handoff etc.

If the write request is found in the log and the CRDT includes that version already: 
 - The write succeeded
 - The client can merge the CRDT as-is
 - safe regardless of server state

If the write request is found in the log, but the CRDT does *not* include that version:
 - Can replay the log entries for the CRDT after the last observed version to compute the desired version.
 - Can merge that into the DB on the server's behalf
 - Can send the client the merged CRDT
 - Safe regardless of server state; merges are idempotent

If the write request is *not* found in the log, and the last observed CRDT version corresponds to a visible log entry:
 - All visible versions from the server are accounted for
 - The write in question has not made it off the server
 - If the server can be prevented from coming back up and/or writing to the DB, the write can be safely re-executed
 - **Only** safe if the server is known to be offline, i.e. powered down, EC2 instance terminated, etc.
 - A new incarnation of the server could perhaps be brought up based on the replicated log, with LSN suitably advanced?

If the write request is *not* found in the log, and the last observed CRDT version is also not found in the log:
 - The write remains in doubt
 - Synchronous replication can prevent this
 - possibly Riak WAL with W=1 or DW=1?

### Replicated WAL with leases

If the WAL is replicated, clients can determine the state of a write when the server is partitioned by contacting a replica. A positive result (either success or aborted) from such a 'cold read' is valid, but a negative result (not found) is inconclusive.

We can reduce the period of exposure to this by giving replicas (i.e. vnodes) leases, Chubby/BigTable style. On lease expiration/takeover, WAL replicas should write a tombstone. When a client contacts the new post-takeover incarnation of a server, it can get a definitive result. Given sufficiently stable connectivity, the lease period gives an upper bound on the period of uncertainty.

And if a cold WAL read finds a tombstone, that could be a definite negative result regardless. (We'd need to think about clients with out-of-date WAL positions, multiple takeovers, etc.; possibly include an epoch number as in Raft?)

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

- write WAL records to Riak: `/<server>/<LSN>`, W=N for [read-your-own-writes][riak-ec]
 - DW=N? DW=quorum? PW=quorum?
 - with [If-None-Match][riak-http-store] to help avoid dups?
 - would want to clarify the visibility/consistency guarantees here
 - have to consider handoff/failover issues
 - DW=N

Single designated writer, read support for recovery:
 - write with PW=1,DW=1, `If-None-Match`
 - read with PR=N
 - alternatively: write PW=2, read PR=N-1

### Paxos WAL

Each vnode/actor WAL could be maintained via Paxos/Raft consensus among groups of replicas, with a leader holding a lease as in Chubby.

There is an intrinsic tension between the desire for high availability of CRDT servers and the use of majority consensus for logs. Presumably log replica groups should be small, perhaps 3 servers, and co-located, so that a partitioned cluster would be likely to contain replica groups with a connected quorum.

### Performance

Naturally WALs and LSNs would be per-server, not per-CRDT.

Sending write results to something like memcached under `/<client>/<uid>` in the normal case would obviously be better than actually reading the WAL. Also see below.

Events (no group commit):
 1. Client: `POST /<key>: add(e, uid)` (C -> S)
 1. Server: append `(ADD, e, uid, dot)` to WAL (WAL write)
 1. Server: write updated CRDT to DB (DB write)
 1. Server: send `(ok, uid -> dot, LSN)` reply (S -> C)

Total latency: 1 client-server round-trip + WAL write + DB write.

### Retention

As in other WAL scenarios, keeping log records permanently would not be ideal. At periodic checkpoints, all logged operations could be flushed into ordered per-client result queues.

Ensuring that clients check and ack their result queues regularly while they are performing writes should ensure that any given client can only accumulate a relatively small queue of results. Ill-behaved clients accumulating results past an age or size threshold could have their queues trimmed.

The normal path would be to pass results directly to clients in HTTP responses. Clients could ack these in a subsequent HTTP request (in the same connection); servers could track acked responses, record them at checkpoints, and skip sending them to result queues.

### Server-side state management

All retry logic could be encapsulated on the server side; clients could simply submit a request with a PUT to a unique request URI, wait for a result, and poll that URI for a result if needed. Request state could be maintained more explicitly on the server, and an in-doubt result could be automatically checked on and retried. Such clients should DELETE request objects after obtaining a result.

This would simplify the client implementation and allow clients to be ignorant of server/vnode identity.

This would also permit LSN lower bounds to be kept relatively current via gossip, without involving clients at all.

#### Causal delivery

Optimized OR-Sets also require that updates be performed in causal order. This type of request queueing/dispatch mechanism could also ensure this; if the server selected to handle a write sees a CRDT version which is not a successor of the client's reference point, the dispatcher could try a different server and/or wait for the appropriate version to become visible.

### Group commit performance

Group commit is an obvious direction to explore here. 

Events (using group commit):
 1. Client: `POST /<key>: add(e, uid)` (C -> S)
 1. Server: wait for other writes (group commit period)
 1. Server: append `(ADD, e, uid, dot)` entries for group to WAL (WAL write)
 1. Server: write updated CRDT to DB (DB write)
 1. Server: send `(ok, uid -> dot, LSN)` reply (S -> C)

Total latency: 1 client-server round-trip + group commit period + WAL write + DB write.

Would WAL writes need to be issued sequentially? As soon as a group commit period ends, the write request for the current log record LSN=*L* would be issued. Incoming writes for different CRDTs could be accumulated for *L*+1 as normal. In principle, non-overlapping log records could be committed out of order if holes in the log were killed on takeover (as with the 'olive-day decree' in Paxos), I think. But we probably shouldn't have multiple independent writes to a single CRDT in flight at once.

### Initial handshake + LSN reporting

At the cost of an extra round-trip, the client could reduce its exposure to network problems and obtain a better bound on the LSN lower bound.

The client would send its request with `Expect: 100-continue`, and then await a `100 Continue` response from the server, which would include headers indicating its current LSN and logical clock value. The client would record these and then send the actual request body.

Given an error before the complete request body has been sent, the client could safely retry against any other server.

This would add an additional client state:
- **Located**: server ID, clock+LSN obtained, body not sent

### Clients and security

Passive clients would retain a verbatim copy of a CRDT obtained from a replica, and track added and removed elements with separate sets for op-based delivery.

If a client's update fails due to the causal delivery requirement not being met, the client would in principle be able to merge its local copy into the server's state before retrying the update.

However, if clients are untrusted, merging a user-supplied CRDT could corrupt system state. CRDT integrity could be verified using a message authentication code (MAC) or digital signature algorithm.

Using a MAC would require a shared secret among the servers. This could be generated per-CRDT and stored alongside it, or in it. HMAC-SHA1 would give 20-byte (40-byte hex) MACs, with perhaps a 64-byte key. [SipHash][] is claimed to be much more efficient with short messages, using a 128-bit key and producing 64-bit MACs (16 bytes hex-encoded).

RSA signatures with an *n*-bit key, with PKCS#1 encoding, will be *n* bits long; 256 bytes for a 2048-bit key. DSA signatures are 320 bits, or 40 bytes. This would avoid shared secrets but require key pair generation and public key exchange.

[SipHash]: https://131002.net/siphash/siphash.pdf

### Incrementing version vector for removes

Would this be sensible? Would help enforce strict causal ordering.

### Other

Consider:
- Establishing an *upper* bound on LSN and/or logical clock
 - If server is up: get its current state
 - If server is down: ???

### Infrastructure

- [BookKeeper][], ZK-based distributed WAL; see [docs][BookKeeper-docs] and also [*Building Applications with ZooKeeper* reference][BookKeeper-safari].
- Apache [Helix][], ZK-based cluster management, used in [Skuld][]. Considerable overlap with Riak Core; not sure whether it does leases etc.

WAL implementation from scratch (probably not ideal...):
 - [posix_fadvise(2)][http://pubs.opengroup.org/onlinepubs/009695399/functions/posix_fadvise.html] with `POSIX_FADV_DONTNEED`; also [file:advise/4][http://www.erlang.org/doc/man/file.html#advise-4]
 - `fdatasync(2)`, see also [file:datasync/1][http://www.erlang.org/doc/man/file.html#datasync-1]

## Literature

[Designing a Commutative Replicated Data Type][designing-crdt]: 6.1, p. 15:
> Every site logs all its operations (whether locally initiated or remote) on persistent storage. When a site that was disconnected for some time reconnects with the rest of the system, it simply exchanges with other sites the missing information. If a site fails and recovers the situation is the same. If a site crashes, losing its memory, then when it restarts it behaves like a new site, and copies over the state of some other site; operations that it initiated before the crash and never sent to another site are lost.

 - We can do better than this!

An Optimized Conflict-Free Replicated Set:
 - defines OR-Set and Optimized OR-Set
 - system model:
  - formalization out of scope; check on this
  - object replicated at replicas
  - 'mixed state- and operation-based' updates
  - a client invokes an *update* stored at a replica
  - applied first to source, then to downstream replicas
 - separates *prepare-update* and *effect-update* operations
 - conceptually, log the results of *prepare-update* along with request ID etc. before invoking *effect-update*

[designing-crdt]: http://hal.archives-ouvertes.fr/docs/00/17/80/36/PDF/RR-6320.pdf

[100-continue]: http://www.w3.org/Protocols/rfc2616/rfc2616-sec8.html#sec8.2.3
[riak-ec]: http://docs.basho.com/riak/latest/theory/concepts/Eventual-Consistency/
[riak-http-store]: http://docs.basho.com/riak/latest/dev/references/http/store-object/
[BookKeeper]: http://zookeeper.apache.org/bookkeeper/
[BookKeeper-docs]: http://zookeeper.apache.org/bookkeeper/docs/r4.2.2/
[BookKeeper-safari]: http://proquest.safaribooksonline.com.proxy.lib.umich.edu/book/databases/hadoop/9780596521974/building-applications-with-zookeeper/id3454343?reader=html
[Helix]: http://helix.incubator.apache.org/
[Skuld]: https://github.com/Factual/skuld
