**Goal:** To provide an overview of the running processes on the device including *process name* and *process id*.

## Linux
### `xwininfo -tree -root | grep "SomethingToSearchFor"`
This will give the opened windows when on linux distro for xWin. This in combination with 
* `xprop -id %window id% (sth like 0x600052% | grep _NET_WM_PID | cut -d'=' -f2 | grep -oP "^\K.*"` will return the main PID of the application.
* `xwininfo -tree -root | grep -w -o "0x[0-9a-zA-Z]*` will give all window ids

#### Getting names and proces names based on the opened windows
**Running it from terminal**
`bash nameofscript.sh`

**Script Code**

    #!/bin/sh

    known_windows=$(xwininfo -tree -root | grep -w -o "0x[0-9a-zA-Z]*")

    for windowid in ${known_windows}
    do
       #echo "$windowid"
       pid=$(xprop -id $windowid | grep _NET_WM_PID | cut -d'=' -f2)
       if ! [ "x$pid" == "x" ]; then
         pidlength=$(printf "%s" "$pid" | wc -c)
         if [ $pidlength -gt 3 ]; then
    
           #echo "-GET WIN TITLE: $windowid" 
           title=$(xprop -id $windowid | grep _NET_WM_NAME | cut -d'=' -f2)    
    
           #echo "-GET PROCESS NAME: $pid" 
           process=$(ps -p $pid -o comm=)
    
           echo "--RESULT: $windowid -$pid ($process) -$title"
         fi
       fi
    done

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