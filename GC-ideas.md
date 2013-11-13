## GC role

A GC coordinator could be designated administratively (for an initial implementation) or Chubby-style using ZooKeeper or similar.

## Consensus set

If the servers are organized in a ring, the coordinator can send its tombstone set around the ring. Each recipient can take the intersection of that and its own tombstone set, and propagate that.

The set received by the coordinator will contain the tombstones present at all servers.

## OR-Set tombstone archiving

In a garbage-collected OR-set, GC runs define *epochs*. Each epoch signifies a set of tombstones considered 'well-known' and removed. Logically, the effective tombstone set T<sub>eff</sub> of an OR-set in epoch *n* consists of the union of its actual tombstone set T and the tombstones in each epoch E<sub>i</sub>, where i is in [1, n-1].

If merges of client changes all take place at servers, and servers all have access to epoch data, this effectively just becomes a compression mechanism. Given a client CRDT from any prior epoch, a server can bring it up to date without involving the client by applying successive epoch updates. The resulting updated CRDT can then be merged with the server CRDT, stored, and returned to the client.

Concurrent adds on the client side are safe; their uids are guaranteed not to be in the tombstone set.

Concurrent removes on the client may be duplicate those in the tombstone sets of intervening epochs. If the sync operation (er... perhaps we need a better name for it) needs to be made asynchronous, the client should fetch and apply the epoch tombstone sets directly.

Or, this could be made pessimistic, as in the core/nebula scheme.

### Epochs, servers, and consistency

Regardless, this should also mean that as long as epochs are unique, servers with mismatched epochs should be acceptable.

Because out-of-date clients might duplicate a tombstone in a prior epoch, servers must check epochs before accepting client writes. This may require a prior DB read.

A server could see an epoch mismatch in the following scenarios:
- sent by client (client is out-of-date)
- sent by client (DB is out-of-date)
- read sibling in client read (different epochs in DB)
- read sibling in client write (client is out-of-date)



## Op-based OR-Set access

Servers should be able to provide an op-based interface to GC'd OR-Sets:
- `add(e, uid)`
- `remove(e, uid, epoch)`

Bloom filter for client-side tombstone removal? Resync if # removed doesn't match expected value, to catch false positives? A synced client might not have all tombstones, so this wouldn't quite be safe. Maybe Bloom filter + SHA1(removed)?

## Active client tracking

Servers could maintain a Bloom filter of clients which have been active in a given epoch.

This might be useful for version vector compaction, at least.
