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
    * Node ID
    * Node Port (used to differentiate between application and system messages)
    * L2 payload
* L2 provides the following functions:
    * Send + RF ACK (optional)
    * Receive + RF ACK (optional)
    * Broadcast

Payload structure:

    `Nwk ID | Dst ID | Dst Port | L2 Payload`

