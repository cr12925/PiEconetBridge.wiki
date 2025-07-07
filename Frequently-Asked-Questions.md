## The HP Bridge says it cannot open `/etc/econet-gpio` ?

Either your hardware is not working, or (much more likely) the kernel driver has not loaded. 

Run the following command:

`lsmod | grep econet_gpio`

If no output is produced, your kernel driver hasn't loaded. The cause may be one of the following:

* You haven't installed the driver - see documentation in the GitHub wiki.
* You have installed the driver, but your hardware needs an EEPROM update, or use of overlay. (See kernel driver installation instructions.)

If output _was_ produced when you ran `lsmod` then your driver is loaded, but is probably in use. Have you checked that you don't have another instance of the bridge running? E.g. does the following show another HP Bridge process:

`ps aux | grep econet-hprbridge`
