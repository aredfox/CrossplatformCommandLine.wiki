**Goal:** To provide an overview of connections from the *local address* to the *foreign address*, with the given *port numbers* as well as the *protocol* and *process id* invoking it.

## Linux
### `netstat -pant`

| Proto      | Recv-Q     | Send-Q     | Local Address | Foreign Address  | State      | PID/Program name |
|:----------:|:----------:|:----------:|:-------------:|:----------------:|:----------:|:----------------:|
| `string`   | `number`   | `number`   | `ip:port`     | `ip:port`        | `string`   | `number/string`  |

* **State**: The state of the socket. Since there are no states in raw mode and usually no states used in UDP, this column may be left blank. Normally this can be one of several values: *ESTABLISHED, SYN_SENT, SYN_REC, FIN_WAIT1, FIN_WAIT2, TIME_WAIT, CLOSE, CLOSE_WAIT, LAST_ACK, LISTEN, CLOSING, UNKNOWN*.

## macOS
## Windows