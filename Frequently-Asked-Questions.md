# Something's not working and I'd like some help

Ok, we'll need some debug from you. A good start is to provide:

* The debug output from the bridge with the following command line flags (or the equivalent in your JSON): `-zz -piO -n40`
* Any part of your dmesg log which pertains to `econet-gpio` that happened at the same time
* A description of what you were doing and what appeared to go wrong.

# Econet hardware

## The HP Bridge says it cannot open `/etc/econet-gpio` ?

Either your hardware is not working, or (much more likely) the kernel driver has not loaded. 

Run the following command:

`lsmod | grep econet_gpio`

If no output is produced, your kernel driver hasn't loaded. The cause may be one of the following:

* You haven't installed the driver - see documentation in the GitHub wiki.
* You have installed the driver, but your hardware needs an EEPROM update, or use of overlay. (See kernel driver installation instructions.)

If output _was_ produced when you ran `lsmod` then your driver is loaded, but is probably in use. Have you checked that you don't have another instance of the bridge running? E.g. does the following show another HP Bridge process:

`ps aux | grep econet-hprbridge`


***

# Kernel module

## What is `module-fast` ?

It's experimental and not working is what it is. Don't use it. (No, really.)

# File server

## Why do directories show as `DWR/R` (or similar) instead of `D/` like they do on Acorn L3 servers ?

Because the bridge's FS implements a wider set of permissions on directories.

If you want directories to _display_ `D/` or `DL/` when the permissions are really `DWR/R` or `DLWR/R` respectively, then you can cause the FS to do that with

`*FSCONFIG +ACORNDIR`

However, it will still implement the wider set of permissions - until I write a switch that puts makes it do a full Acorn number on the permissions system (which is coming). It will _also_ show you the real permissions on a directory if they are not `(L)WR/R`.

