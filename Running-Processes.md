**Goal:** To provide an overview of the running processes on the device including *process name* and *process id*.

## Linux
### `?`

## macOS
### `?`

## Windows
### `tasklist /v /fo table`

| Image Name    | PID        | Session Name | Session# | Mem Usage          | User Name   | CPU Time  | Window Title |
|:-------------:|:----------:|:------------:|:--------:|:------------------:|:-----------:|:---------:|:------------:|
| `string`      | `number`   | `string`     | `number` | `number` `string`  | `string`    | `time`(*1)   | `string`     |

(*1)`time`: `number`:`number`:`number` (e.g.: `0:01:56`).

### `tasklist /v /fo list`
Same as above, but in a list format.