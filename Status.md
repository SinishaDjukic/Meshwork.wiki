### Implemented
* Direct, Routed (up to 8 hops, excluding src and dst) and Flood modes
* Network-level ACK (regardless of whether RF-level ACK is supported by the driver)
* ACK payload can be sent by the receiver
* Preprocessor directives for disabling the three modes and rerouting support. However, note that the dependencies are rerouting -> flood -> routed -> direct
* Configurable timeouts and retries
* Minimalistic receiver sketch with serial support
* Serial console sketch for manual testing (big, but still fits 32K)
* Design and implement L3 NetworkSerial API
* Refactor namespaces and folders to make a clearer distinction of protocol layers; make it easier to choose a functionality subset for a given deployment
* Implement L3 Serial Host-based performance tests for Direct, Routed and Flood
* Implement L3 Serial Router Java Library (in JMeshwork) for L3 NetworkSerial API
* Better logging, which can be disabled at compile time
* L3 Serial Router sketch for Mega, utilizing UART3 for debug/logs prints
* Fix namespaces of non-public API classes (like NetworkV1)
* Fully implement Persistent (EEPROM-based) and Caching (RAM-based) route providers

### Tested and Verified to be Working
* Send payload via Direct, Routed and Flood modes on NRF24L01+ with two nodes, including empty NOP
* Returning ACK payload, including empty NOP
* Routed mode on NRF24L01+ with three nodes
* L3 Serial Router Java library

### Not Tested / Not Working
* CC1101 RF
* RF Link Kits

### TODO
#### High Prio
* Test RAM and EEPROM route caches
* Test Flood mode on NRF24L01+ with 5 nodes
* Test Broadcast on NRF24L01+ with 5 nodes
* Allow service discovery based on Flood Dst ID 0xFF and ability to handle such an ACK by the sender (Flood Dst ID would be different than the Routed Dst ID in the ACK)
* Design Device Monitor service discovery on a dedicated system port
* Implement Device Monitor node discovery and reporting in slave nodes
* Code footprint reduction (besides removing logs)
* Sample sketch, which loads initial configuration from EEPROM (can be written to e.g. via TSB bootloader)
* Test TSB bootloader

#### Medium Prio
* Implement L3.5 ZeroConf Serial for controller and slave
* Low-power sketch battery testing (goal: less than 5uA @ 3V cell)
* Design and implement L3 NetworkSerial API for a sniffer node (may not be possible for all Wireless::Driver implementations and may require their modification)
* Implement PC Host UI for L3 NetworkSerial API
* Implement PC Host UI for L3 Sniffer node

#### Low Prio
* Test Routed and Flood modes on NRF24L01+ with up to 10 nodes
* Test Broadcast on NRF24L01+ with up to 10 nodes
* Implement a flood handling shortcut on routing nodes: if a router already knows the correct route it could "fake" an ACK instead of the Dst node, and fill out the route itself. The potential drawback is that such a stored route may not be valid anymore
* Discard LineReader.h in favor of Cosa's new equivalent
* Cleanup TODOs in the code
* Improve and cleanup traces
* Improve documentation and comments
* Add more example sketches (minimalistic sender, low-power wakeup template sketch, etc.)
* Sanity checks for message and structure lengths
* Test with other RF chips (first RF Link Kits, then TI CC1101)
* Continue Network Management Layer (L4) design and implementation
* Implement PC Host UI for L4 ControllerBaseSerial API
* Implement PC Host UI for L4 SlaveBaseSerial API
