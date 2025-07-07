The following steps are only necessary if you wish to use an Econet HAT with your bridge. (Most users do.)

# Build the driver

First, follow the preparation instructions [here](https://github.com/cr12925/PiEconetBridge/wiki/Preparing-the-Raspberry-Pi-%E2%80%90-Software).

Having rebooted, build the driver with the following command in the top level directory:

`make install-module`

# Installing the device tree blob

If you have a version of the Econet HAT which is marked as version 3 or later which has an old version of the EEPROM contents, use the procedure for a version 2 board whose EEPROM is writable (Procedure E, below). If you do not wish to modify the EEPROM but it is still out of date, use procedure D below.

## Boards marked version 1 (Procedure A)

These are the original circuitry and have no EEPROM on board. So it is necessary to provide a device tree file so that the kernel can locate the driver you have just installed.

_There are very few of these boards 'in the wild'. If you think you have one but are unsure, please check before following these instructions!_

### Fixing the system clock speed

Version 1 boards also need the system clock for the Pi fixing, and will only work on Pi 4 class machines.

If you have a version 1 board, edit your `/boot/firmware/config.txt` (`/boot/config.txt` on older systems) file by inserting the following two lines using your favourite text editor, then save the file:

`arm_freq=1000`
`force_turbo=1`
`dtoverlay=econet-gpio-v1`

### Installing the device tree blob

First, build the device tree blob for version 1 boards by executing the following command in the top level directory:

`make eeprom-v1`

That will build the relevant device tree file. You then need to put it in the `overlays` directory. That is `/boot/firmware/overlays` (or `/boot/overlays` on older systems, in which case modify the command below appropriately). The following command will do so:

`cp dts/econet-gpio-v1.dtbo /boot/firmware/overlays`

## Boards marked version 2

There are a number of variants of these boards and each requires a different approach. Please be sure which variant you have if you are unsure. The board is unlikely to work if you pick the wrong one!

### Version 2 boards without an EEPROM (Procedure B)

Make the device-tree blobs:

`make eeprom-general`

Copy the version 2 full overlay into your /boot/firmware/overlays directory (or /boot/overlays on older systems):

`sudo cp dts/econet-gpio-v2.dtbo /boot/firmware/overlays`

Edit your /boot/firmware/config.txt file with your favourite editor so as to include the following line and save it:

`dtoverlay=econet-gpio-v2`

Finally, reboot. Your kernel should load the HAT driver automatically. See the 'Checking for correct driver installation' section below.

### Version 2 boards with an EEPROM which is _blank_ unfortunately cannot be written to (Procedure C)

Use the same procedure as if your Version 2 board had no EEPROM, above.

### Version 2 boards with an EEPROM which is _not blank_ and cannot be written to (even by enabling a solder bridge), and for those who do not wish to attempt overwriting an existing writable EEPROM (Procedure D)

These boards have a EEPROM which the Pi can read, but it has old contents which are not compatible with the v2.2 kernel module. This is remedied by providing the kernel with an overlay ("update") to the device tree contained in the EEPROM.

First make the overlays:

`make eeprom-general`

Then copy the v2 update overlay to `/boot/firmware/overlays` (or `/boot/overlays` on older systems):

`sudo cp dts/econet-gpio-v2-overlay.dtbo /boot/firmware/overlays`

Then update your `/boot/firmware/config.txt` (`/boot/config.txt` on older systems) with your favourite text editor to include the following line, and save:

`dtoverlay=econet-gpio-v2-overlay`

Then reboot and check the driver is loaded: see the 'Checking for correct driver installation' section below.

### Version 2 boards with an EEPROM which is _not blank_ but _can_ be written to (Procedure E)

The content of the EEPROMs on these HATs can be updated. Once updated, they will still be compatible with a v2.1 kernel module should you wish to downgrade for some reason later. 

If you have one of these boards, but you just don't want to try updating its EEPROM, use the procedure above for an EEPROM which is not blank but cannot be written to.

The upgrade procedure is as follows.

First, you need to enable writing to the EEPROM.

* Board revisions up to and including rev. 4c have a solder bridge on the underside labelled JP1 which will be unmade when supplied. You need to make that solder bridge in order to write to the EEPROM.
* Board revisions 4d onwards have a DIP switch which must be set to **EAST** (ON) to enable writing to the EEPROM, and which can safely be turned off again after this procedure to avoid accidental overwriting.

Next, you need to build the new overlay to go in the EEPROM:

`make eep`

`make eeprom-v2`

Then reboot and check for correct driver installation (see below).

# Checking for correct driver installation

After you have completed the steps above as required, shut down your machine and connect the HAT to your Pi.

Then boot the Pi and log in. You can see whether the kernel driver has loaded by executing the following command:

`lsmod | grep econet_gpio` (note: that's an _underscore_, not a dash, even though the source files uses dashes!)

If the driver is loaded, you should see output such as the following:

`econet_gpio           274432  0`

_Note_ The kernel driver will not load unless the HAT is connected. (On a v1 board, it will load but then exit in that scenario.)
