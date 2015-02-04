# L4 Protocol Layer

Work in progress!

## L4: Network Management Layer
* Adds network management capabilities, such as:
    * Network discovery
    * Network services
    * Adding and removing nodes to/from a network
    * Node enumeration, discovery and rediscovery
* The current design does not require a well-known centralized "network controller", but rather uses the concept of services (combined with Flood delivery) to discover a node, which is able to provide the needed management functionality. Thus, network management can be carried out by multiple nodes in a distributed manner, while any possible synchronization between those management nodes (if needed) is carried out on higher levels of the stack
* Definition of Network Services is based on the Dst Port for any message sent. The L3 Payload of a message is specific to the target service itself, but advertising the service on the port level, which is already available on L2, allows us to have simple and efficient routing implementations, and to intercept service calls without the need for parsing these messages within the routing nodes
* Below are some service definitions and their respective ports:

| Port | Broadcast | Singlecast | Service | Description |
| :--- | :-------: | :--------: | :------ | :---------- |
| 0xFF | Yes | Yes | NOP | No Operation service. Acts as a ping and expects an ACK on the same port from the destination node |
| 0xFE | Yes | Yes | Network Info Request | Requests network information (available nodes, etc.) |
| 0xFD | Yes | No | Add Mode Announce | Sent periodically by a node capable of adding new nodes |
| 0xFC | No | Yes | Add Mode Request | Sent by a device that would like to be included |
| 0xFB | Yes | No | Remove Mode Announce | Sent periodically by a node capable of removing nodes |
| 0xFA | No | Yes | Remove Mode Request | Sent by a device that would like to be removed |
| 0x64 - 0xF9 | - | - | - | Reserved for future usage |
| 0x00 - 0x63 | Yes | Yes | Application Service | 3rd-party application message ports (128 total) |

### L4: NOP Service
* NOP service (No OPeration) can be used for "ping" services, much like it is used in IP networks
* NOP/Singlecast can be used with both Direct and Routed Modes
* NOP/Broadcast may technically be used with Direct Mode, but would only make sense for nodes in direct range
* NOP/Broadcast is typically meant to be used with Flood Mode, where we know the destination, but not the route
* The current implementation supports implicit NOP on L3 as well (when the L3 Payload is empty)

### L4: Network Info Request
* Provides detailed information about the network
* At least, it needs to provide a list of known node IDs
* There may be multiple nodes that can respond to this request. How the information between them is synchronized is a matter of another service/mechanism

### L4: Add Mode Announce
* A node capable of including a new device can send out periodic Add Mode Announces, whenever it is in "adding" mode. For simplicity, we can call these nodes "controllers". Announce messages are needed, so that devices, which are not yet part of the network can discover which network is currently open, and which node ID to talk to
* Add Mode Announce is delivered as Broadcast/Flood Mode with Dst Node 0x00, which means the entire network will be flooded and maximum range is guaranteed
* Once the new device has received the Add Mode Announce it will assume a temporary node ID 0xFF and send an Add Request message to the controller, which needs to ACK it. From this point on a route and communication between the controller and a new candidate for adding has been established and the real adding process can begin

### L4: Add Mode Request
* New nodes joining the network must always assume a temporary node ID 0xFF and use it for communication with the respective controller, until the controller allocates and assigns a usable node ID for them
* The new node sends an Add Request to the controller (which then stops broadcasting Add Announce immediately). The controller responds with an ACK and then continues processing the request by allocating a new ID, sending it to the end device via Singlecast/Routed, which must ACK the message, so that the controller can consider the ID finally allocated (otherwise the allocation fails within a predefined timeout)

### L4: Remove Mode Announce
* A node capable of removing a new device can send out periodic Remove Mode Announces, whenever it is in "removing" mode. For simplicity, we can call these nodes "controllers". Announce messages are needed, so that devices, which are part of the network can discover which node ID to talk to to ask for removal
* Remove Mode Announce is delivered as Broadcast/Floog Mode with Dst Node 0x00, which means the entire network will be flooded and maximum range is guaranteed
* Once a device has received the Remove Mode Announce it will send a Remove Request message to the controller

### L4: Remove Mode Request
* A node sends a Remove Request to the controller (which then stops broadcasting Remove Mode Announce immediately). The controller responds with an ACK and then continues processing the request by sending a confirmation message to the end device, waiting for its ACK, and then removing the ID from the used list (otherwise the removal fails within a predefined timeout)

### L4: Rules and Definitions
* Based on L2, L3 and L4 definitions we can now summarize some information
* Dst ID 0x00 is used for Broadcast messages
* Dst ID 0xFF is used as a temporary node ID for new nodes that are candidates for adding
* Dst Port 0x00-0x63 is available for 3rd-party code
* Dst Port 0x64-0xF9 is reserved by the protocol for future usage
* Dst Port 0xFA-0xFE is used for network management functions
* Dst Port 0xFF is used for NOP

Note that it is possible to use Meshwork without the L4 layer, if network management functionality is not required (or doesn't fit the MCU). In such case the network setup is done statically within the code and all mesh capabilities of the network are still preserved and utilized.

### L4: Add Mode Sequence Example
![Add Mode Sequence ](../blob/master/Documentation/Wiki/ProtocolLayers/SEQ_AddMode_01.png?raw=true)
