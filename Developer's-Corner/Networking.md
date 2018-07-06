With this document I (xMAC94x) try to explain our Networking model and why we choose it.

# Background 

Our Game uses a Client Server architecture. Even in Singleplayer a Server is started in the background.
We need a way to communicate between client and server and have multiple options:

## Protocol
* UDP: packet based, order of packets is not guaranteed, no guarantee that messages arive, fast
* TCP: stream based, fixed order, guaranteed delivery, higher latency
* Interprocess on same host: various OS have methods to share information between 2 processes on the same computer. Like Pipes, shared memory, or other 

## Blocking non Blocking
* Blocking: Application waits till message is send or received
* Non-Blocking: Application continues and sending/receiving is done in parallel

# Needs
Depending on the situation Packages must be fast, or low-latency, guaranteed delivery or in a order.
Currently we have Entety packages which must be low-latency and Actions (e.g. Buy from Shop) which must be guaranteed delivery. I don't know of packages which must be in a specific order. i could think of buying a item and then using it. but you could prevent the client to use it until the server ack the buying.

Client and Server Create want's to receive Messages from the other one and send their own. a Message is a logic information, like: Player sets his username to A, or Plaxer A moves to X,Y or this is the Chunk from (0,0) to (10,10).
There should be no restrictions for a Message other that it's serialize-able and deserialize-able to some form of stream or byte vector.

# Architecture

* Message: Logical Data send from Client or Server to "network crate". To the Manager. serialize-able and deserialize-able.
* Manager: handles all Data activities between 2 participants (there are no broadcast managers or p2p managers yet).
 This can be via multiple protocols. The Manager decides when to send a Message and via which protocol. (currently a message cannot be send over multiple protocols). The manager needs to be the one aware of which protocols are available. You can send a message via the send method of the manager. You can receive message via the Callback you provided when creating the manager. Manager handles priority and knows the Bandwidth of the connection. Manager returns a ID of the package, with this ID we can ask Manager about the status of the package. and request deletion. Optional we could provide a timeout to a package and set it to a second, to mark a package only valid for a specif time, after that it can be dropped by manager because it's no longer needed.
* MessageData: once a message is send via a Manager, he will serialize it, and store the Data and a ID for the Message in a MessageData structure. Additionally it create a "Pointer" to this structure which contains information about the current send bytes. With this a broadcast could be implemented later without copying the Data more than needed. because multiple Managers share the same MessageData. The Message is consumed by the send function and no longer needed.
* Threads: Every Manager creates 2 Threads with a start function (and removes them with stop). One for sending and one for receiving. These threads might actually block, however the manager itself does not block (only wait for lock).
* Frames: The Sendframe won't send a message at once. Depending on the Protocol it creates a Frame with a specific size. There are 2 types of frames: HeaderFrames and DataFrames: every Message will need 1 Headerframe and at least 1 Dataframe to be send. Having the message split in frames of maximum 60kb (for TCP) we can let send Dataframes of Entity updates while sending chunk data in parallel over the same protocols. 

Receiving: The above handles more the sending side. from the receiving side we are blocking in a thread until something enters our socket. Then it will read a frame and try to assign it to a Message. Once all Frames arrived needed for a Message the final Message is build together and send to the callback function.

Implantation differs currently from this description and needs adjustments here and ther

# better approach
The current approach is not the best one. We are planning to update this once we have a final version of the Manager and his api. e.g. because we only have few large packages, it makes sense to only split data in frames if it's a Message with a variable size. if the size is constant, e.g. 3 bytes and not bigger than 60kb we could send it in one piece.