### Introduction
Meshwork follows the layered [OSI model](http://en.wikipedia.org/wiki/OSI_model) in which one layer is implemented on top of another.

### L1: Physical Layer
* The PHY layer is implemented in Cosa within `Wireless::Driver` implementations for each supported chip
* Defines medium properties, frequency, modulation, bitrate(s), CRC
* Depending on the implementation it might be reliable (with PHY/RF-based ACK) or unreliable (send-and-forget)
* Depending on the implementation this layer may implement “listen before talking” within the driver or within the chip
* Automatic retry may be implemented within the driver or the chip, though Meshwork also allows implements retry on a higher level

### L2: Data Link Layer
* Provided in Cosa with the `Wireless::Driver` public API
* Adds a reliable point-to-point communication based on following entities:
    * Network ID
    * Source Node ID
    * Destination Node ID
    * Destination Node Port (used to differentiate between application and system messages)
    * L2 Payload
* L2 provides the following functions:
    * Send + RF ACK (optional)
    * Receive + RF ACK (optional)
    * Broadcast

Payload structure:

    `Nwk ID | Dst ID | Dst Port | L2 Payload`

### L3: Network Layer
* Adds network routing and mesh capabilities based on L2
* Based on new entities:
    * Delivery Mode: Direct, Routed, Flood
    * Network-level ACK (regardless of the routing mode)
    * ACK with payload
    * Routing Path
* Provides new functions:
    * Send a Direct message from source node to destination node
    * Send Routed message using a known path (intermediate hops)
    * Send a message using the Flood mechanism, which discovers a path to the destination mode automatically
    * Send back a routed ACK (optionally with payload) to the source node
    * Automatic message rerouting on qualified nodes
    * Automatic flood rebroadcasting on qualified nodes
