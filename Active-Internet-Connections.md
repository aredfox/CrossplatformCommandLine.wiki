**Goal:** To provide an overview of connections from the *local address* to the *foreign address*, with the given *port numbers* as well as the *protocol* and *process id* invoking it.

## Linux
* `netstat -pant`



| Proto      | Recv-Q     | Send-Q     | Local Address | Foreign Address  | State      | PID/Program name |
|:----------:|:----------:|:----------:|:-------------:|:----------------:|:----------:|:----------------:|
| `string`<br/>- tcp<br/>- tcp6 | `number` | `number` | `ip:port` | `ip:port` | `string` | `number/string`

## macOS
## Windows