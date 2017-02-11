**imgtool** provides the ability to install the GRUB bootloader to your disk image. This document will go over the basics of how it works and how to use it.

### Preparation for use
For this you will require a local copy of GRUB Legacy in your host environment somewhere. You can download GRUB Legacy (version 0.97) [here](http://alpha.gnu.org/gnu/grub/grub-0.97-i386-pc.tar.gz). Place this somewhere in your host environment that suits you. Be sure to expand the archive. For the purpose of this article it has been placed in `~/Documents/grub-0.97`.

There are now two methods in which we can point **imgtool** to the GRUB files.

**Method 1**
```
$ export GRUB_PATH=~/Documents/grub-0.97
$ imgtool
...
```

**Method 2**
```
$ imgtool
<unmounted> # set GRUB_PATH "~/Documents/grub-0.97"
```

Both of these methods will set the variable `GRUB_PATH` in the shell so that the installation command (`grub install`) can find the appropriate files.