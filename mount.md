`mount` is a command that exists in the **imgtool** shell that allows you to mount a disk image for use within the **imgtool** sandbox environment. The `mount` command will attempt to identify the type of file system on the disk image and instantiate a driver for it and then construct a new virtual file system instance for it. Once the virtual file system is instantiated the shell will be able to access and perform operations on the disk.

An example of the `mount` command for mounting the currently attached disk image is

```
mount
```

### Details
The `mount` command is dependant on a disk image being attached to **imgtool**. If a disk image is not attached, or has a valid file system, then the command will fail. See the [[attach]] and [[format]] commands for details.

| Argument | Description |
|---|---|
| mount | The command itself. |