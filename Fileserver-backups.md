# Introduction

The HPB's file server does not do any form of automatic backups. However, it does emulate the MDFS tape drive functionality and FS Operations. This enables the use of the MDFS `SETBACKUP` utilitty to schedule backups. That utility schedules only a single backup, and so the HPB FS has a built-in command for System users `*TAPEREPEAT` which will make the same backup repeat at a given interval.

# Getting started

Having installed your Pi Econet Bridge, first log in to the fileserver you want to back up as a System user. E.g.

`*I AM SYST`

Next, you need to create some virtual 'tapes' onto which the server's discs can be backed up. You need do this only once. The easy way is to use the `*TAPEFORMAT` command whilst logged in as a System user. E.g. to create a tape called `MYTAPE`, try:

`*TAPEFORMAT MYTAPE`

Executing that command where the specified tape already exists will cause it to be "formatted" again - i.e. made blank.

Virtual tapes are stored as `tar` archives in a directory called `Tapes` underneath the top level directory housing the fileserver's discs. When the virtual tapes are "mounted" they are unpacked into a directory in the same place, and symbolically linked in the host's filesystem to a directory entry called `0`, `1`, `2`, etc. representing the virtual tape _drive number_. By default the HPB FS supports up to 4 drives (`0` - `3`). There is no real limit however but a constant needs to be changed in the fileserver code to increase the maximum number, and the code recompiled.

# Tape Drives

As above, there are 4 virtual drives by default. The MDFS system only ever know about one. Any operations undertaken with MDFS FS Operation calls, or MDFS utilities, will operate on the _currently selected_ tape drive. The currently selected tape drive is by default `0` at boot, but can be changed with

`*TAPESELECT <drive no.>`

# Mounting and unmounting tapes

A tape must be mounted before a backup to it is possible. This is the virtual equivalent of putting a physical tape into the tape streamer drive in the 1980s and 1990s. This is achieved with the following command:

`*TAPEMOUNT <tape name>`

Optionally a drive number can be specified if you wish to mount the tape in a drive other than the currently selected drive:

`*TAPEMOUNT <tape name> <drive no.>`

Mounting a tape causes the `tar` archive to be unpacked and made available through one of the symlinked directories named with a digit in the `TapeDrives` directory underneath your fileserver's top level directory in the host filesystem.

To unmount a tape (which is the equivalent of pressing the eject button, and causes the unpacked directory to be re-archived into a `tar` and the unpacked copy removed):

`*TAPEDISMOUNT`

Or with an optional drive number:

`*TAPEDISMOUNT 3`

# Partitions

Each tape has up to 14 virtual partitions into which a single fileserver drive can be backed up. There is no facility to back up just _part_ of a fileserver drive.

# Warning

It is not advised to try modifying files in the directories containing the unpacked files, or to try untarring or re-tarring the files/directories yourself. The `tar` files are created with specific command line options to make them safe to un-tar/re-tar and to preserve the fileserver's meta data such as ownership, load/execute addresses and so on.

# Backup on the command line

The following command causes a tape backup of `<discname>` to partition `<n>` on the virtual tape in the currently selected drive:

`*TAPEBACKUP <discname> <partition>`

Optionally a drive number can be given to override the currently selected drive:

`*TAPEBACKUP <discname> <partition> <drive no.>`

# `*TAPEINFO`

This is not an HPB FS built in command, but rather an MDFS library utility. It displays information about the currently mounted tape in the currently selected drive. Because MDFS only understands a single tape drive, there is no option to specify a different tape drive.

# Scheduling a backup

The easiest way is to use the MDFS `SETBACKUP` utility. This is fairly self-explanatory and schedules a backup to a particular tape name. It is your responsibility to ensure that, when the backup attempts to run, the relevant tape is mounted somewhere.

That utility will not schedule a regular backup. If you want to do that, the HPB FS can be told not to take the backup out of the schedule when it completes, but instead to automatically re-schedule it for some time later. This is achieved with the `*TAPEREPEAT` command:

`*TAPEREPEAT <interval> <time type>`

It operates only on the currently selected tape drive. `interval` is a number (or `0` to cancel a present repeat). `time type` is one of `M` or `Months`, `D` or `Days`, or `H` or `Hours`. For example, having set up a backup for 11pm today, that backup can be caused to repeat at 11pm _every_ day with:

`*TAPEREPEAT 24 Hours`

To cancel a repeat, use `*TAPEREPEAT 0`. However, this will _not_ cause the existing scheduled backup to be removed from the schedule. To do that, use `SETBACKUP` and cancel it.

When your backup is done, the system will unmount the virtual tape. You will need to re-mount it ready for a subsequent scheduled backup.

Once complete, the unmounted tape exists as a `tar` archive within `<fileserver top level>/Tapes/TAPENAME.tar`. There are various options here:

* Arrange to copy that `tar` archive somewhere else.
* Just keep it where it is in case you need it.
* Arrange for `<fileserver top level>/Tapes` to be a partition on a fileserver somewhere else that is backed up separately.
* Use a helper script to do something else with it (see below).

# Accessing tapes

When mounted, a tape drive is accessible to all users on the fileserver as:

* `%TAPE` for the currently selected drive (e.g. `*DIR %TAPE`)
* `%TAPEn` for drive `n`

The files within that special directory (which does not appear in any directory listing) retain their permissions, load, execute and other metadata from when they were backed up. So users who did not have permission to access file or directory `FOO` in the fileserver's storage cannot access it when it is visible on a mounted tape either.

To restore, use utilities such as `*COPY` or `TREECOPY` to restore what you need.

# Password files and configuration

Each backup (of any disc) will have stored with it a hidden copy of the server's password file and configuration files. They will appear in the root of each partition as a file beginning with the `#` character. They can be stored by copying them over or alongside an existing such file on the host's command line if you need to.

# How it works

Under the hood, a tape helper script which is by default at `/etc/econet-gpio/tapes.sh` is used with various command line arguments to cause the various tape operations to occur.

That script does all the legwork for creating and unpacking `tar` archives, performing backups, and so forth. If you are brave, feel free to try modifying it if you want it to do something different.

If you want to completely avoid the default tape handler, you can tell any given fileserver to use a different script (providing it takes the same input arguments and yields the same exit codes in the same situations!) by using the key `"fileserver-tapehandler"` in the relevant `diverts` section of the JSON configuration.

However, it also has a hook to allow you to add your own functionality _after the usual script has done its job_ by specifying the `"fileserver-tape-completion-handler"` key in the same section.

