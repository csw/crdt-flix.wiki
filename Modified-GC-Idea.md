One of the things that makes GC difficult is intermittent nature of apps(web or mobile) that are run by the user. It is hard to know how many clients are currently involved and if any of the clients that are disconnected will be back. The operation described below are meant to simplify garbage collection be removing the necessity of storing tombstones on clients.

## Add Operation
The client(the web/mobile app) generates a universally unique identifier(uuid) before attempting an add. It can request a uuid from a server or generate one itself. The server will not generate a new uuid but  it accepts this uuid from the item along with item to be added. The reply from the server should contain the list of items currently in the list and their uuids(if the item has multiple uuids associated with it, all of them must be returned). The server returns this list after performing an add in accordance with the normal CRDT semantics. These uuids are must be stored on the client for proper remove operation as described below. The clients do not need to be aware of the tombstone set as the actual add and remove operations are performed on the server.

This add request could fail in two ways:
1. The request makes it through but the no ACK is received by the client. In this case, no problem will occur if the client retrys with the same uuid, whether it is with the same server or to another replica. In either case, the system will converge to the same state.
2. The request does not make it through to the server. No problem to retry adding in this case as well

## Remove Operation
The client will simply send a remove request to the server with the item and its list of uuids.  The uuid list for the item is used to make sure that adds that this clients has not seen are not removed. The remove operation proceeds as follows:
1. If the remove request is issued to a replica that has not yet seen one or more of the uuids for the added item, the item and it's uuids are simply added to the tombstone set currently on that server and the item will be deleted form the list.
2. If the remove request is issued to a server that has more uuids than the ones sent by the client, it means a new add has occurred that the client is not yet aware of. In this case, only uuids that are observed by the client are moved to the tombstone. 

Again, the two failure cases mentioned above for the add operation should not cause any problem for the remove as well.


## Additional Points
1. Replicas should try to merge their state before replying to a client request. If replicas are partitioned, the merge operation can be delayed. We can implement something like Dynamo's CAP "knobs": n, r, and w. The list of available servers can be tracked using ZooKeeprs ephemeral znodes.

2. The GC operation now simply becomes discarding the tombstone after all the servers have been merged