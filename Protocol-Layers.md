## Introduction
Meshwork follows the layered [OSI model](http://en.wikipedia.org/wiki/OSI_model) in which one layer is implemented on top of another.

## L1: Physical Layer
* The PHY layer is implemented in Cosa within `Wireless::Driver` implementations for each supported chip
* Defines medium properties, frequency, modulation, bitrate
* Optional message CRC support
* Depending on the implementation it might be reliable (with PHY-based ACK) or unreliable (send-and-forget)
* Depending on the implementation this layer may implement “listen before talking” within the driver or within the chip
* Automatic retry may be implemented within the driver or the chip, though Meshwork also allows implements retry on a higher level

## L2: Data Link Layer
* Provided in Cosa with the `Wireless::Driver` public API
* Adds a reliable point-to-point communication based on following entities:
    * Network ID
    * Source Node ID
    * Destination Node ID
    * Destination Node Port (used to differentiate between application and system messages)
    * L2 Payload
* L2 provides the following functions:
    * Send + ACK (optional)
    * Receive + ACK (optional)
    * Broadcast (no ACK)

Message parameters:
* Nwk ID: network identifier
* Dst ID: destination node (for singlecast) or 0xFF (for broadcast)
* Dst Port: destination port
* L2 Payload: L2 byte payload

Although the above data is not necessarily transferred (entirely) as data via the physical medium we will use the following payload notation for the sake of simplicity:

    Nwk ID | Dst ID | Dst Port | L2 Payload

## L3: Network Layer
* Adds network routing and mesh capabilities based on L2
* Based on new entities:
    * Delivery Mode: Direct, Routed, Flood
    * Network-level ACK (regardless of the routing mode)
    * ACK with payload
    * Routing Path
* Provides new functions:
    * Send a Direct message from source node to destination node
    * Send Routed message using a known route (intermediate hops)
    * Send a message using the Flood mechanism, which discovers a path to the destination mode automatically
    * Send back a routed ACK (optionally with payload) to the source node
    * Automatic message rerouting on qualified nodes
    * Automatic flood message rebroadcasting on qualified nodes

Payload structure:

    Nwk ID | Dst ID | Dst Port | L2 Payload
    L2 Payload = Seq | Nwk Ctrl | Delivery Info | L3 Payload
    Seq = Sequence Number
    Nwk Ctrl = Direct OR Routed OR Flood | ACK Flag
    Delivery Info = Direct Info OR Routed Info OR Flood Info
    Direct Info = (empty/none)
    Route Info = Node Count X | Node 1 | … | Node X | Breadcrumb Bitfield
    Exploratory Info = Discovered Node Count X | Src ID | … | Dst ID


`Nwk Ctrl` (network control) defines how a message should be delivered based on the following routing modes:
* Direct: classical “in sight” delivery from Src to Dst
* Routed: specifies all nodes (ordered) to be used as a delivery route between Src and Dst
* Flood: specifies only Src and Dst nodes, and sends the message as broadcast
* ACK: a bitflag defining a network-level ACK message for the above modes. ACK messages are created by the Dst node and sent back to Dst. When delivering Direct ACK the message is sent as a direct singlecast. For Routed ACK the entire route and order or nodes is preserved as in the original singlecast, but the intermediate hops resend the message to the next hop in the route in the reverse order (from Dst to Src). An ACK for the Flood delivery is always sent as a Routed ACK by using the route from the flood discovery

### L3: Direct Mode
* If Src and Dst are within direct range the sender may decide to use Direct delivery
* In this mode Direct Info is currently defined as empty (no bytes) as no additional network control information is needed
* A message is sent from Src to Dst, and Dst replies with an ACK
* Direct mode can also be used for broadcast messages, which will be handled only within direct range (no routing). In this case Dst ID is set to 0xFF and no ACK is expected

In the below example we have Src ID 0x01 and Dst ID 0x05 exchanging one message and one ACK:

![Direct Message](https://raw.github.com/wiki/SinishaDjukic/Meshwork/Documentation/Wiki/ProtocolLayers/Direct_01.png)

    (1) Singlecast:
    0xCO5A | 0x05 | 0x00 | Direct | L3 Payload

    (2) Singlecast ACK:
    0xCO5A | 0x01 | 0x00 | Direct + ACK | L3 ACK Payload

### L3: Routed Mode
* Routing requires that the entire path/route of intermediate nodes is included in the Routing Info, as well as the source and destination nodes. Any intermediate hop, as well as the receiver, can also use container received route for maintenance purposes (e.g. update its routing table)
* Routed messages are always sent as singlecast

A routed message and ACK follows with one intermediate node with ID 0x02:

![Routed Message](https://raw.github.com/wiki/SinishaDjukic/Meshwork/Documentation/Wiki/ProtocolLayers/Routed_01.png)

    (1) Singlecast:
    0xC05A | 0x02 | 0x00 | Routed | 1 | 0x01 | 0x02 | 0x05 | 0 | L3 Payload

    (2) Singlecast:
    0xC05A | 0x05 | 0x00 | Routed | 1 | 0x01 | 0x02 | 0x05 | 2 | L3 Payload

    (3) Singlecast ACK:
    0xC05A | 0x02 | 0x00 | Routed + ACK | 1 | 0x01 | 0x02 | 0x05 | 0 | L3 ACK Payload

    (4) Singlecast ACK:
    0xC05A | 0x01 | 0x00 | Routed + ACK | 1 | 0x01 | 0x02 | 0x05 | 2 | L3 ACK Payload
