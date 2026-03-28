# Obtaining a copy of the repository

If you do not yet have the 'git' command installed, install it as follows:

`sudo apt install git`

To obtain the current Pi Econet Bridge software and kernel driver, clone the repository as follows:

`git clone https://github.com/cr12925/PiEconetBridge`

The software should now have been cloned to a directory called 'PiEconetBridge' inside the one from which you executed the 'git' command above.

You can ask git to clone into a different directory if you want, for example to clone into a subdirectory 'peb' you can use

`git clone https://github.com/cr12925/PiEconetBridge peb`

From here on in, the commands which appear below are intended to be executed from within the PiEconetBridge directory (or whatever you've named it, if different), unless the instructions say otherwise. That directory is also referred to as the "top level" directory.

# Preparing the Pi's operating software for installation

In order to install the kernel driver and user-space software for the bridge, you will need a number of libraries, headers and so forth installed on the machine upon which you wish to run it.

## Steps required if you have a hardware Econet HAT

The following steps are only needed if you wish to connect an Econet HAT to your Pi. (It is possible to run the user space software to run a bridge without attached hardware - for example if you only wish to provide services over AUN or trunks.)

### Upgrading your system

This requires the system kernel headers to be installed on a recently updated system. Although it is not strictly necessary to be running the most recent kernel, it is advised.

To update to the most recent version use the following commands:

`sudo apt update`
`sudo apt full-upgrade`

Then reboot:

`sudo shutdown -r now`

### Installing the kernel headers

Log back in, and install the kernel headers:

`sudo apt install raspberry-pi-kernel-headers`

### Short cut

The following command in the top level directory will short cut the above for you, but you will need to reboot after running it.

### Pi operating systems other than Pi OS

If you are using a different Linux flavour on your Pi, you will need to replace `raspberry-pi-kernel-headers` above with the package name for your operating system. For example on Ubuntu, it will be one of the many `linux-headers-XXX` packages.

`make kernel-depend`

## Packages to be installed in all cases

The user space programmes use a number of libraries which may not be installed by default in your environment.

If you are installing on an operating system other than Pi OS (including on x86/x64 architectures) some of these package names may be different.

To install the necessary packages, run this command:

`sudo apt install libexplain51 libexplain-dev libexplain-doc libssl-dev libglib2.0-dev cmake libssh2-1-dev libjson-c-dev libsystemd-dev`

If your platform does not have libexplain (some don't), then there is no loss of functionality but a reduction in a small amount of error reporting. You can cause the system to build without libexplain by running the following command from the top level directory:

`touch utilities/.noexplain`

### Short cut

Running the following command in the top level directory will attempt to install the necessary libraries:

`make depend`





