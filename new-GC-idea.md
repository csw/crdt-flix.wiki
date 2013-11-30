One of the things that makes GC difficult is intermittent nature of apps that are run by the user. It is hard to know...

## Add Operation
The client(the web/mobile app) generates a universally unique identifier(uuid) before attempting an add. It can request a uuid from a server or generate one itself. The server will not generate a new uuid but  it sends this uuid to the server with the item it is trying to add. the reply from the server should contain the list of items currently in the list and their uuids(if the item has multiple uuids associated with it, all of them must be returned). These uuids are necessary for proper remove operation as described below. The clients do not need to be aware of the tombstone set as the actual add and remove operations are performed on the server.

This add request could fail in two ways:
1. The request makes it through but the no ACK is received by the client. In this case, no problem will be caused if the client retrys with the same uuid, weather it is to the same server or to another replica. In either case, the system will converge to the same state.
2. The request does not make it through to the server. No problem to retry adding in this case as well

## Remove Operation
The client will simply send a remove request to the server with the item and its list of uuids.  The uuid list for the item is used to make sure that adds that this clients has not seen are not removed. The remove operation proceeds as follows:
1. If the remove request is issued to a replica that 



