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
* Fully implement RouteCache (RAM) and RouteCachePersistent (RAM+EEPROM)
* Implement tests for RouteCache
* Implement more examples: Beacon, Router, SerialRouter, ZeroConfRouter
* Send payload via Direct, Routed and Flood modes on NRF24L01+ with two nodes, including empty NOP
* Returning ACK payload, including empty NOP
* Routed and Flood mode on NRF24L01+ with three nodes
* L3 Serial Router Java library
* Low-power design and sketches implemented in examples (e.g. Ex_Beacon). Power consumption during deep sleep on Pro Mini is ~20 uA. HW modifications and setup: removed PWR LED, removed voltage regulator, wakeup every 60s, read DS18B20 temperature, read bandgap voltage (powered by 3.7 LiPo)

### In Progress
* Ensure L3 NetworkSerial and L3 ZeroConf node-side implementation reads out the full message length before replying and before further message processing
* Implement L3 ZeroConf Serial for controller and slave
* Implement PC Host UI for L3 ZeroConf Serial API
* Test sketches with high MW_DELAY_FACTOR and multiple LEDs to visualize the traffic via multiple routers
* Implement test for RouteCachePersistent
* Test RAM and EEPROM route caches in practice
* Improve serial disconnection and error robustness (implement serial communication init/reinit based on a marker byte sequence, e.g. 32 bytes 0x00)

### TODO
#### High Prio
* Test Flood mode on NRF24L01+ with 5 nodes
* Test Broadcast on NRF24L01+ with 5 nodes
* Allow service discovery based on Flood Dst ID 0xFF and ability to handle such an ACK by the sender (Flood Dst ID would be different than the Routed Dst ID in the ACK)
* Continue Network Management Layer (L4) design and implementation
* Sample sketch, which loads initial configuration from EEPROM (can be written to via e.g. TSB bootloader)

#### Medium Prio
* Test TSB bootloader, which allows for easy mass-flashing and mass-configuration of nodes
* Design Device Monitor service discovery on a dedicated system port
* Implement Device Monitor node discovery and reporting in slave nodes
* Test with other RF chips (TI CC1101, RF Link Kits)
* Test various HW mods to achieve less than 5uA on 3.7 LiPo during deep sleep
* Code footprint reduction (besides removing logs)

#### Low Prio
* Design and implement L3 NetworkSerial API for a sniffer node (may not be possible for all Wireless::Driver implementations and may require their modification)
* Implement PC Host UI for L3 Sniffer node
* Cleanup TODOs in the code
* Improve and cleanup traces
* Improve documentation and comments
* Sanity checks for message and structure lengths
* Implement PC Host UI for L4 ControllerBaseSerial API
* Implement PC Host UI for L4 SlaveBaseSerial API
* Discard LineReader.h in favor of Cosa's new equivalent
