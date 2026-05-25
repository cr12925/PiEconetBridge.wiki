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

It's an experimental new kernel module being developed to assist with porting the IRQ routines to a Pi Pico. It is API-compatible with the old module and is a drop-in replacement, but is _very very_ alpha. On the face of it, it is generally more reliable at flagfilling and so on than the old module, and so under heavy load it already causes fewer problems. However, it is absolutely likely to cause kernel panics and other undesirable stuff. It is _definitely_ not friendly to v1 Econet hardware - however superficially 'working' it might first appear. 

Try it if you like, but please don't ask for support as yet! 

The intention is that by the time of release of v2.2, it will be reliable enough to be used as an alternative to the mainstream module, but still very much beta, and will become the default module in v2.3.

Some of its advantages are:

* It supports a separate `econet-monitor` device which can be used _at the same time_ as the main userspace bridge device
* It is more reliable on Pi 3-class hardware including Pi Zero2. (It still will not work on original Pi Zero or new Pi 5 hardware; as to the latter, a SPI-based interface is planned.)
* It splits the IRQ routine into two halves _and_ uses a workqueue, so the heavy lifting is all gone out of the IRQ handler. This means it interferes with other IRQs and general system performance a lot less than the old one.
* As much as possible of the ADLC communications happens in a fast path, hard IRQ handler. This improves its general performance, and means it can run the bridge on a clock of 4/1 or 4.5/1 (i.e. faster than the previous maximum clock speed of 5/1), though even on a Pi 4, a clock of 4.0/1 will be a bit lumpen - though it seems reliable.
* It has a whole new AUN state machine which detects and resolves problems rather better than the old one.

## How to I try `module-fast` ?

In essence, on a running system you need to compile it up, remove the old module, load `module-fast` and then (ideally) use your bridge on the command line instead of from a service. The following should achieve that (assuming you are already in the repo top level directory). It is *not* recommended that you install `module-fast` using `make install` - it is not likely to end well (yet).

```
cd module-fast
make
sudo systemctl stop econet-hpbridge
sudo rmmod econet-gpio
make
make reload
cd ../utilities
./econet-hpbridge [put your command line options here]
```

You should be able to start & stop your bridge (on the command line) in a conventional way. If the module locks up, go back into the `module-fast` directory and do `make reload` again.

To switch back to your old module, either reboot or (if you don't want to reboot), stop your bridge and do the following:
```
cd {repo directory}/module
sudo rmmod econet-fast
make reload
```

# File server

## I've been using v2.2 and all of a sudden my fileserver does not start?

The configuration format has changed. Instead of using the `fileserver-path` key, please insert the following configuration in the diverted station:

```
   "fileserver": {
       "directory":"<wherever it was>"
   }
```

See the main FS documentation for other keys.

## Why do directories show as `DWR/R` (or similar) instead of `D/` like they do on Acorn L3 servers ?

Because the bridge's FS implements a wider set of permissions on directories.

If you want directories to _display_ `D/` or `DL/` when the permissions are really `DWR/R` or `DLWR/R` respectively, then you can cause the FS to do that with

`*FSCONFIG +ACORNDIR`

However, it will still implement the wider set of permissions - until I write a switch that puts makes it do a full Acorn number on the permissions system (which is coming). It will _also_ show you the real permissions on a directory if they are not `(L)WR/R`.

# Miscellaneous

## Why did you put quotation marks round "Bridge" on the front page of the wiki?

Because whilst the project started out as a bridge between AUN stations (such as BeebEm) and wired Econet stations, it rapidly evolved into what was effectively a combination of a router (between Econet networks), a firewall (it can filter traffic), a network address translation device (both 1:1 and by way of 'pools'), and a hoster-of-virtual-Econet-devices (such as fileservers, print servers, teletext servers and sundry other things).

So it's not really a bridge any more. In truth, it didn't spend much time being a bridge at all. But the time for changing its name was years ago, and everyone knows it as the Pi Econet Bridge now, so appeasing my nomenclature-anxiety will just have to fade into history.