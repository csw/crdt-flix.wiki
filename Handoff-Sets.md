Or, an adaptation of [Handoff Counters](http://arxiv.org/abs/1307.3207) to Optimized OR-Sets.

## Analysis

### Write availability

The Handoff Counters scheme gives excellent write availability in the sense that if a server is partitioned after a client has prepared a *token* for it, the client can hand off the token, with associated value / operations, to a different server.

However, this mechanism requires that the original destination server eventually become reachable and complete the handoff, before the handed-off value actually becomes visible. This is obviously not ideal for interactive use, or for servers such as EC2 instances which might die permanently.

If a handoff has been attempted but has definitively failed (e.g. ECONNREFUSED, or an error before a `100 Continue` HTTP response), I *believe* the client could simply abandon the token and restart the handoff to another server. However, an in-doubt handoff must be executed as specified, and wait for the original destination to come back up.

Perhaps some kind of vnode scheme could allow a failed destination to be taken over, á la Bigtable. This would require replication of its logical clock and slots, but that could perhaps be amortized over many CRDTs. Note that [Riak Core](https://github.com/basho/riak_core/wiki) provides vnodes and all sorts of tools ready-made for this.

I'm confused by the remark in 7.3, on restricting transmitted state, where the authors mention that nodes must send their full slot maps to peers:

> Only when communicating with a node j of the same tier must the full slots<sub>i</sub>
> map be sent, as j may be caching tokens from some greater tier client, with i as destination.

The definition of `fillslots` makes it clear that slots are only filled at the destination node, *i* in this example. It is not clear to me what use slots<sub>i</sub> would be for *j*.

### Causal delivery

By itself, this scheme does not ensure causal delivery ordering, as required for Optimized OR-Sets.

When a client interacts with a single server, this should not be an issue, but if a client merges the state from server A, then interacts with server B, there could be problems.