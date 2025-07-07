# Obtaining a copy of the repository

If you do not yet have the 'git' command installed, install it as follows:

`sudo apt install git`

To obtain the current Pi Econet Bridge software and kernel driver, clone the repository as follows:

`git clone https://github.com/cr12925/PiEconetBridge`

The software should now have been cloned to a directory called 'PiEconetBridge' inside the one from which you executed the 'git' command above.

You can ask git to clone into a different directory if you want, for example to clone into a subdirectory 'peb' you can use

`git clone https://github.com/cr12925/PiEconetBridge peb`

# Building the Pi Econet Bridge driver & software

In order to install the kernel driver and user-space software for the bridge, you will need a number of libraries, headers and so forth installed on the machine upon which you wish to run it.

## Econet HAT driver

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



