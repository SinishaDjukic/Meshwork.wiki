## Purpose
Every Meshwork layer has its own serial API, which ensures modularity, so that only subset of features can be used both via local code and via serial.

### L3 Serial API
To avoid robustness and ensure simplicity of implementation the L3 Serial API is purely request-response based. The controller (MCU) side never sends any unsolicited messages. All messages are sent as a response to a command sent by the host. Below is a list of commands and possible responses.

General command format:

    SEQ | LEN | MSG
    MSG = MSGCODE | MSGDATA

| MSGCODE | Value | Host | Controller | Response | MSGDATA | Description |
| :------ | :---: | :--: | :--------: | :------- | :------ | :---------- |
| OK        | 0    | X   | X          | -        | -       | Previous message handled OK |
| NOK       | 1    | X   | X          | -        | ERRORCODE | Previous message handled with error |
| UNKNOWN   | 2    | X   | X          | -        | -       | Unsupported or unknown message command |
| INTERNAL  | 3    | -   | X          | -        | -       | Indicates an internal message |
| CFGBASIC  | 10   | X   | -          | OK, NOK  | <see below> | Configure basic settings |
| CFGNWK    | 11   | X   | -          | OK, NOK  | <see below> | Configure controller network |
| RFINIT    | 20   | X   | -          | OK, NOK  | -       | Initialize RF chip |
| RFDEINIT  | 21   | X   | -          | OK, NOK  | -       | Deinitialize RF chip |
| RFRECV    | 22   | -   | X          | RFRECVACK, RFROUTEFOUND | <see below> | Returns a received message |
| RFRECVACK | 23   | X   | -          | OK, NOK  | <see below> | Complete received message with ACK |
| RFSTARTRECV | 24 | X   | -          | NOK, RFRECV, OK_MESSAGE_INTERNAL | <see below> | Waits for a message to be received |
| RFSEND    | 25   | X   | -          | NOK, RFROUTEFAILED, RFGETROUTECOUNT, RFGETROUTE, RFSENDACK | <see below> | Sends a singlecast message |
| RFSENDACK | 26   | -   | X          | OK, NOK  | <see below> | Returns an ACK from a signglecast |
| RFBCAST   | 27   | X   | -          | OK, NOK  | <see below> | Sends a broadcast message |
| RFROUTEFOUND   | 28 | - | X         | -        | <see below> | Notifies that a route has been found |
| RFROUTEFAILED	 | 29 | - | X         | -        | <see below> | Notifies that a route has failed |
| RFGETROUTECOUNT | 30 | - | X        | RFGETROUTECOUNTRES | <see below> | Asks for available route count to node X |
| RFGETROUTECOUNTRES | 31  | X        | - | - | <see below> | Returns available route count to node X |
| RFGETROUTE | 32 | - | X | RFGETROUTERES, NOK | <see below> | Gets routes R to node X |
| RFGETROUTERES | 33 | X | - | - | <see below> | Returns route R to node X |

MSGDATA for MSGCODE:

    ERRORCODE = <list of possible errors TBD>
    CFGBASIC = NKWCAPS | DELIVERY | RETRY
    CFGNWK = NWK ID | NODE ID | NWKKEYLEN | NWKKEY
    NWKKEY = <char seq>
    RFRECV = SRC | PORT | DATALEN | DATA
    RFRECVACK = DATALEN | DATA
    RFSTARTRECV = TIMEOUT
    RFSEND = DST | PORT | DATALEN | DATA
    RFSENDACK = DATALEN | DATA
    RFBCAST = PORT | DATALEN | DATA
    RFROUTEFOUND = HOPCOUNT | SRC | <list of HOPs> | DST
    RFROUTEFAILED = HOPCOUNT | SRC | <list of HOPs> | DST
    RFGETROUTECOUNT = DST
    RFGETROUTECOUNTRES = ROUTECOUNT
    RFGETROUTE = DST | ROUTEINDEX
    RFGETROUTERES = HOPCOUNT | SRC | <list of HOPs> | DST
