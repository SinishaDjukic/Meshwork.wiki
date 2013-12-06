# Implemented
* Direct, Routed (up to 8 hops, excluding src and dst) and Flood modes
* Network-level ACK (regardless of whether RF-level ACK is supported by the driver)
* ACK payload can be sent by the receiver
* Preprocessor directives for disabling the three modes and rerouting support. However, note that the dependencies are rerouting -> flood -> routed -> direct
* Configurable timeouts and retries
* Minimalistic receiver sketch with serial support
* Serial console sketch for manual testing (big, but still fits 32K)

# Tested and Verified to be Working
* Direct, Routed and Flood modes on NRF24L01+ with two nodes
* Returning ACK payload

# Not Working
* Cannot compile against latest Cosa sources

# TODO
* Direct, Routed and Flood modes on NRF24L01+ with several nodes
* Check performance and timeouts while sending and replying to messages
* Fully implement Persistent and Caching route providers
* Allow for intercepting flood messages on system ports and responding upon application's consent
* Discard LineReader.h in favor of Cosa's new equivalent
* Cleanup TODOs in the code
* Improve and cleanup traces
* Improve documentation, comments, double-check .h define naming scheme
* Add more example sketches (minimalistic sender, low-power wakeup template sketch, etc.)
* Sanity checks for message and structure lengths
* Test with other RF chips (most likely RF Link Kits at first)
