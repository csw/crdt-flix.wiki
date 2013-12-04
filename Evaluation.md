## General criteria

### Correctness

### Space efficiency
 - Request sizes
 - Response sizes
 - Client footprint
 - Server footprint
 - Auxiliary data (logs, GC epoch data, etc.)

### Performance (upper bounds)
 - # synchronous writes (`fsync()` calls)

### Availability
 - Extent of impact of partitions

### Anomalies

### Restrictions
 - cutoff time for stale clients?

## GC

### Anomalies
 - non-monotonic state transitions
 - lost writes due to concurrent GC (naive implementation)

## Passive

### Anomalies
 - duplicate writes (shouldn't happen!)
 - server precondition failure from async writes (shouldn't happen!)

### Availability
 - Clients forced to switch servers or merge due to stale server data (from partition)
 - Clients with in-doubt operations forced to wait for servers

