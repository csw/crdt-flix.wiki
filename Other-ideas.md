## WAL

For use with Optimized OR-Sets, servers as actors, clients in passive mode. The trick here is that clients want to perform `add` operations, but can't independently allocate the dots used to uniquely identify added elements.

Each server maintains a WAL, ARIES-style, for durably guaranteed writes.

Operations:
- Client generates UID for write tracking
- Server indicates WAL position lower bound, pre-write logical clock to client
- Client sends payload
- Server allocates dot for element
- Server commits `(e, uid, dot)` tuple to WAL
- Server writes updated CRDT to storage
- Server sends `(e, uid, dot)` confirmation to client (and/or to tracking queue/record)
- Client acks write
- (Recovery) Client polls server for outcome of `add(e, uid)`, based on WAL position

Client states:
- **Pending**: add performed locally, not sent
- **Located**: server ID, clock+WAL position obtained, body not sent
- **Sent**: body sent, no dot
- **Succeeded**: dot obtained

Client recovery from **Sent** state (when no response received):
- Have server ID, lower bounds on WAL position and pre-write logical clock.
- Possible server states:
 - no record of write (never made it to WAL)
 - write still in progress, not yet in WAL (server partitioned?)
 - recorded in WAL (== in server's current version)
 - server is administratively marked permanently dead at cluster level (e.g. it burned up)
- Note that server could be partitioned.
- Server's logical clock and WAL could have advanced arbitrarily far past their pre-write positions before write was actually committed.
- WAL between pre-write position and current position will contain the commit record (i.e. the dot) iff write was performed.
- If server is down/partitioned, can't determine state.

Consider:
- Servers with lease periods + replicated WAL, Chubby/BigTable style
 - On lease expiration/takeover, WAL replicas should write a tombstone
- write WAL to Riak: `<server>/<LSN>`, W=N for [read-your-own-writes][riak-ec]
 - with [If-None-Match][riak-http-store] to help avoid dups?
 - would really want stronger consistency guarantees
 - Cold WAL read (server partitioned):
  - UID found: usable
  - UID not found: can't conclude anything

Really want libDistributedARIES (but not libPaxos)!

[100-continue]: http://www.w3.org/Protocols/rfc2616/rfc2616-sec8.html#sec8.2.3
[riak-ec]: http://docs.basho.com/riak/latest/theory/concepts/Eventual-Consistency/
[riak-http-store]: http://docs.basho.com/riak/latest/dev/references/http/store-object/