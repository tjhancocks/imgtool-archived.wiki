`format` is a command that exists in the **imgtool** shell that allows you to format the attached disk image to a specified file system format.

An example of the `format` command for formatting a disk image to _FAT12_ is

```
format fat12
```

### Details
The `format` command is dependant on a disk image being attached to **imgtool**. If a disk image is not attached then the command will fail. See the [[attach]] command for details.

| Argument | Description |
|---|---|
| format | The command itself. |
| type | The type of file system to format the disk image with. |

### Notes & Advice
Care should be used with the `format` command to ensure you are actually working on the intended disk image. This _may_ eliminate any previously held data in the disk image.