`touch` is a command that exists in the **imgtool** shell that allows you to update access information for a file on the disk image that is currently mounted in the sandbox environment. It operates largely the same as the UNIX [ls(1)](http://man7.org/linux/man-pages/man1/touch.1.html) program.

An example of the `touch` command is

```
touch hello.c
```

### Details
The `touch` command is dependant on a valid file system being currently mounted. See the [[mount]] command for details.

| Argument | Description |
|---|---|
| touch | The command itself. |
| -a | **Only** update the access time of the file. | Optional |
| -c | Do **not** create the file |
| -m | **Only** update the modification time of the file. |


### Notes
This command is not currently implemented fully. All it currently does is create the file in the file system.