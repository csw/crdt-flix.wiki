# Design concepts

## OR-Set GC

In a garbage-collected OR-Set, GC runs define *epochs*. Each epoch signifies a set of tombstones considered 'well-known' and removed. (The greatest lower bound of the tombstone sets considered, to be precise.) Logically, the effective tombstone set of an OR-set in epoch *n* consists of the union of its actual tombstone set and the tombstones in each previous epoch.

To merge CRDTs from two different epochs, an *update* function must first be used to bring the older one into the newer epoch. See below for details.

If merges of client changes all take place at servers, and servers all have access to epoch data, this effectively just becomes a compression mechanism. Given a client CRDT from any prior epoch, a server can bring it up to date without involving the client by applying successive epoch updates. The resulting updated CRDT can then be merged with the server CRDT, stored, and returned to the client.

Replicas must have access to all necessary tombstone data in order to perform an epoch update. If a server cannot access tombstone data, write operations against it involving those epochs will fail, as discussed below. Tombstone data must therefore be stored in a suitably durable way.

### Updates

To *update* an OR-Set S = (E, T, P) from epoch P to a newer epoch Q, let T<sub>u</sub> be the union of tombstones in the intervening epochs. Then:

> S&prime; = (E \ T<sub>u</sub>, T \ T<sub>u</sub>, Q).

### GC protocol

Epoch states (should be explicitly tracked; in ZK?):
- pending
- determined
- established

At any time, one node will be the GC coordinator. When it determines that GC should be run for a CRDT, it uses a consensus mechanism to create a new, *pending* epoch with a higher number than any existing epoch. It then determines the intersection of all visible tombstone sets (perhaps with a ring/gossip approach, or simply a read with [Riak's R=all](http://docs.basho.com/riak/latest/dev/advanced/cap-controls/)). This should require all CRDTs it considers to be in the current epoch already; any outdated ones must be updated before proceeding.

Once the epoch's tombstone set has been determined, the coordinator must store this in a globally-durable way, TBD. The epoch is now *determined*.

The coordinator should then update the most current value to the new epoch and store it in a sufficiently durable way that it will be seen by some future reads; the epoch is now *established*. (Something like Riak `pw=quorum,dw=quorum`.)

If a coordinator fails when an epoch is *pending*, the epoch can be permanently treated as having an empty tombstone set; updating to it will be a no-op.

If a coordinator fails when an epoch is *determined*, it is possible that no CRDT has actually been updated to this epoch. In effect, all replicas will have an out-of-date CRDT, but this is a special case as no newer epoch number will be in circulation. Therefore, a newly-chosen coordinator should begin by establishing all *determined* epochs across its CRDTs.

### Consensus

One of the major CRDT papers (citation in original proposal) notes that GC, in general, requires consensus. As far as I can see, this only applies to determining the epochs and their contents. The epochs themselves must be created strictly sequentially, and without diverging. (Coordinators must not create duplicate epochs, or out-of-sequence epochs, or create a new epoch while a previous one is not yet *determined*.)

However, the replicas need not participate in consensus other than for coordinator election, if needed. A new epoch need not be established by cluster-wide compare-and-swap; if it is present at even one replica, it will eventually propagate.

### Liveness

Garbage collection does not need to block any replica operations at any time. Neither GC itself nor read/write operations will fail due to the other.

Server-side writes *may* fail iff the server cannot look up epoch data, as discussed below.

### Epoch mismatches

A replica could see an epoch mismatch in the following scenarios:
- sent by client (client is out-of-date)
- sent by client (DB is out-of-date; probably partitioned)
- read by client (client is out of date)
- read by client (server is out of date; no action needed)
- read sibling in client read (different epochs in DB)
- read sibling in client write (client is out-of-date)

In all cases, if a replica can retrieve the appropriate epoch data, it will be able to bring all versions up to date and merge them. (A server should return the new merged value to the client afterward.)

If a client sends a value from a newer epoch than the value the server reads from the DB, this may be due to inconsistency at the DB level. Retrying the read with a larger R value might solve the problem.

### Client-side updates

If a client issues a read (in order to merge the current server-side state) and sees a newer epoch, it will need to either fetch the necessary epoch data and perform the update itself, or synchronously write its current value to a server in order to obtain an updated version.

### Client operations concurrent with sync

Adds on the client concurrent with a sync+update are safe; their uids are guaranteed not to be in the tombstone set.

Removes on the client concurrent with a sync+update may duplicate those in the tombstone sets of intervening epochs. If the sync operation (er... perhaps we need a better name for it) needs to be made asynchronous, the client should fetch the epoch data and perform the update directly.

Or, this could be made pessimistic, as in the core/nebula scheme.

### Inaccessible epoch data

If a replica cannot obtain data for the newest epoch encountered, this means that either epoch data has been permanently lost, or there is a partition between the replica and the location of sufficiently current epoch data. Permanently lost epoch data would lead to either undead elements and useless tombstones, or permanently divergent histories. An implementation would need to ensure epoch data is durably stored. (e.g. write a WAL into S3.)

We should at least consider how to *detect* permanent loss of epoch data.

Under partition, a replica will need to defer merges when it cannot perform the necessary updates. Writes against a CRDT in an older epoch are safe and will converge when an update is possible. A partition preventing updates is effectively a partition between replicas in different epochs. However, this means servers will become read-only.

In principle, in a client write, storing an outdated CRDT sent by the client as an explicit DB-level sibling, without modification, would be safe; the sibling would persist until some server is able to merge it. 

However, this could be problematic with Riak; with its [vector clocks][riak-vc], a write either merges all visible siblings or creates a new explicit sibling. In other words, any write is interpreted as fully resolving a conflict, and we can't maintain a forked causal history. Therefore, a server which can't perform a necessary epoch update must fail on writes, or else risk a replica explosion. (And Riak gives us *more* latitude here than any other database I'm aware of!)

Alternatively, we could store values from different epochs separately, either under different DB keys or lumped into a single value. This would improve write availability for clients, but also add another layer of housekeeping.

### Epoch lifecycle

Note that epoch data can, and probably should, be stored separately from the live CRDT itself. The frequency of GC and client synchronization will determine the period when an epoch is in active use. If these are both relatively frequent, older epochs will soon fall out of use entirely.

Old epochs could be compressed and moved to near-line storage. They could also be deleted entirely, if invalidating stale CRDTs past the epoch lifetime is acceptable. If the latter approach is taken, clients should track the validity of their CRDTs, and become read-only with an appropriate error message rather than accept writes which would have to be discarded.

## Triggering GC

Garbage collection reduces the bandwidth and storage required for a CRDT, at the cost of extra I/O, running consensus, and updating clients.

Presumably, the main criteria would be tombstone count and total size. Others might include:
- time since last write (should we avoid GC on a busy CRDT?)
- activity level
- incremental bandwidth cost of updating clients

We should also consider how to efficiently track these parameters with very large numbers of CRDTs.

## Amortizing GC

Performing GC on many CRDTs at once might be a good way to amortize its cost. We should probably consider this separately for the consensus process and for writing epoch data.

# Assorted details

## Op-based OR-Set access

Servers should be able to provide an op-based interface to GC'd OR-Sets:
- `add(e, uid)`
- `remove(e, uid, epoch)`

Bloom filter for client-side tombstone removal? Resync if # removed doesn't match expected value, to catch false positives? A synced client might not have all tombstones, so this wouldn't quite be safe. Maybe Bloom filter + SHA1(removed)?

## GC role

A GC coordinator could be designated administratively (for an initial implementation) or Chubby-style using ZooKeeper or similar.

## Consensus set

If the servers are organized in a ring, the coordinator can send its tombstone set around the ring. Each recipient can take the intersection of that and its own tombstone set, and propagate that.

The set received by the coordinator will contain the tombstones present at all servers.

## Active client tracking

Servers could maintain a Bloom filter of clients which have been active in a given epoch.

This might be useful for version vector compaction, at least.

[riak-vc]: http://docs.basho.com/riak/latest/theory/concepts/Vector-Clocks/