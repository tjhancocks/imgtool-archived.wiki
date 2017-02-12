`attach` is a command that exists in the **imgtool** shell that allows you to specify the location of a disk image in your host environment. This disk image does not need to currently exist.

An example of the attach command is simply

```
attach ~/Documents/floppy-disk.img
```

Or if you want to be more explicit

```
attach -m fdd ~/Documents/floppy-disk.img
```

### Details

| Argument | Description |
|---|---|
| attach | The command itself. |
| [-m val] | The type of media that the device is. This value should be either `fdd` or `hdd`. This will be assumed to be `fdd` if not supplied. |
| [-c] | Instructs the attach command to fail if it finds an existing disk file. |
| path | The path to the disk image in the host environment that should be "attached" to the tool. |

### Notes & Advice
Care should be used with the `attach` command to ensure you have actually attached the correct file. If you accidentally attach it to another file or an existing file it **will overwrite** that file. For this same reason you should _avoid_ using **imgtool** with root privileges as you could potentially cause harm to your system or physical media. Of course this is just advice.