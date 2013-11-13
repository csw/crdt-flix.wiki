## GC role

A GC coordinator could be designated administratively (for an initial implementation) or Chubby-style using ZooKeeper or similar.

## Consensus set

If the servers are organized in a ring, the coordinator can send its tombstone set around the ring. Each recipient can take the intersection of that and its own tombstone set, and propagate that.

The set received by the coordinator will contain the tombstones present at all servers.

## Active client tracking

Servers could maintain a Bloom filter of clients which have been active in a given epoch.

This might be useful for version vector compaction, at least.
