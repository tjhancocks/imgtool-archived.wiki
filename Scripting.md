**imgtool** contains basic scripting support that will allow you to create predefined scripts that accomplish a set of tasks. This page will introduce you to the core aspects of scripting in **imgtool**.

This is a simple script that creates a blank floppy disk image with a folder called `SYSTEM` on it

```
# Create floppy disk image
attach ~/Documents/FloppyDisk.img
init -b 512 -c 2880
format fat12

# Create the SYSTEM directory
mount
mkdir system

# Finish off and clean up everything
unmount
detach
exit
```

Assuming that script is located in the file `~/Documents/CreateFloppyDisk.imgscript`, we can run it like so

```
imgtool -s ~/Documents/CreateFloppyDisk.imgscript`
```

### Explanation of the script
First of all let's think about what the script is trying to accomplish overall. It is trying to create a new floppy disk image with a `SYSTEM` folder in it. To do this it needs to initialise a disk image with the size and dimensions of a floppy disk (2880 sectors, each 512 bytes long) and then specify the file system that the disk should be formatted with. In the case of a floppy disk this is almost always `FAT12`.

This is accomplished with the first 3 commands, [[attach]], [[init]] and [[format]]. You can find out more details about those commands on their respective pages.

It should be noted that the [[attach]] command is _not strictly_ required when writing a script or even using the tool normally. Let's amend the launch arguments of the tool to automatically attach a disk image.

```
imgtool -s ~/Documents/CreateFloppyDisk.imgscript -o ~/Documents/FloppyDisk.img
```

This will automatically attach a disk image to the shell environment before any script or user prompt is displayed. Of course our script will ignore this attached disk image as it attach's its own image. We could simply remove that command however.

``` 
# Create floppy disk image
init -b 512 -c 2880
format fat12

# Create the SYSTEM directory
mount
mkdir system

# Finish off and clean up everything
unmount
detach
exit
```

The next section of the script involves mounting the disk image and file system. This is _required_ if you wish to work with the file system on the disk image in any way beyond formatting. You can see the [[mount]] command for more details.

After we have successfully mounted the disk image we can then perform whatever operations on it we wish. In this case we use the [[mkdir]] command to make a new directory.

Finally we clean up the shell environment and exit the tool using the [[unmount]], [[detach]] and [[exit]] commands.

### Variables
**imgtool** scripting does have support for variables, and these can really provide a boost to flexibility and usefulness in scripts. There are two ways to set a variable.

```
set BPS 512
setu COUNT 2880
```

The [[set]] and [[setu]] commands both create a new variable, however they each have slightly differing rules on the creation process. `set` will happily override prior variables should they exist. `setu` will only set the value of a variable if it is unique (as in the variable does not already exist).

The reason the `setu` command exists is because **imgtool** will import and set all environment variables into the shell. So this means that in BASH for example you can have something along the lines of

```
export BPS=512
export COUNT=2880
export FORMAT=fat12
export IMAGE=~/Documents/FloppyDisk.img

imgtool -s ~/Documents/CreateFloppyDisk.imgscript
``` 

And then your script could instead look something like

``` 
# Ensure environment variables exist
setu BPS 512
setu COUNT 2880
setu FORMAT fat12
setu IMAGE /tmp/disk.img

# Create floppy disk image
attach $IMAGE
init -b $BPS -c $COUNT
format $FORMAT

# Create the SYSTEM directory
mount
mkdir system

# Finish off and clean up everything
unmount
detach
exit
```