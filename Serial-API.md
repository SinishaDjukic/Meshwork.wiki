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
| NOK       | 1    | X   | X          | -        | ERRORCODE | Previous message caused error |
| UNKNOWN   | 2    | X   | X          | -        | -       | Previous message code unknown |
| INTERNAL  | 3    | -   | X          | -        | -       | Previous message handled as internal |
| CFGBASIC  | 10   | X   | -          | OK, NOK  | <see below> | Basic device configuration |
| CFGNWK    | 11   | X   | -          | OK, NOK  | <see below> | Device network configuration |
| RFINIT    | 20   | X   | -          | OK, NOK  | -       | Initialize the RF module |
| RFDEINIT  | 21   | X   | -          | OK, NOK  | -       | Deinitialize the RF module|
| RFRECV    | 22   | -   | X          | RFRECVACK | <see below> | Notifies with a message that has been received |
| RFRECVACK | 23   | X   | -          | OK, NOK  | <see below> | Returns ACK payload to the received message |
| RFSTARTRECV | 24 | X   | -          | NOK, RFRECV, OK_MESSAGE_INTERNAL | <see below> | Puts the module in RF receive mode |
| RFSEND    | 25   | X   | -          | NOK, RFSENDACK | <see below> | Sends a message |
| RFSENDACK | 26   | -   | X          | OK, NOK  | <see below> | Message ACK received |
| RFBCAST   | 27   | X   | -          | OK, NOK  | <see below> | Send broadcast message |

MSGDATA for MSGCODE:

    ERRORCODE = <list of possible errors TBD>
    CFGBASIC = NKWCAPS | DELIVERY | RETRY
    CFGNWK = NWK ID | NODE ID
    RFRECV = SRC | PORT | DATALEN | DATA
    RFRECVACK = DATALEN | DATA
    RFSTARTRECV = TIMEOUT
    RFSEND = DST | PORT | DATALEN | DATA
    RFSENDACK = DATALEN | DATA
    RFBCAST = PORT | DATALEN | DATA