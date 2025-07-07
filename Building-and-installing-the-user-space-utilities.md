These utilities include the main bridge code. There are a few other utilities which are ancillary.

# Building the user space utilities

Ensure you have first prepared the system for installation by following the instructions [here](https://github.com/cr12925/PiEconetBridge/wiki/Preparing-the-Raspberry-Pi-%E2%80%90-Software).

Then, from the top level directory, run the following command:

`make build-utilities`

The utilities can then be used, without installing them, by changing to the utilities directory and running them. For example to run the main bridge with basic debugging output:

`cd utilities`

`./econet-hpbridge -z`

It is, however, better to install the utilities - which will also cause them to automatically start.

# Installing the utilities

To install the utilities (which will also build them if you have not yet done that), run the following from the top level directory:

`make install-hp-utilities`

(The 'hp' stands for 'High Performance', in distinction to the (now retired) original bridge code.)

The installation routine will:
* Recompile the utilities as necessary
* Create a configuration directory (`/etc/econet-gpio`) if it does not exist
* Create a printer handler directory if it does not exist (`/etc/econet-gpio/printers`), and copy the default printer handler to it
* Create a directory `econetfs` in your user's home directory, for use by a fileserver, if it does not exist. If created, it will also create a first disc for the fileserver, number `0`, called `PIBRIDGE-00`. (If you plan to use a different directory, you can simply remove what the install script has created.)
* Copy the `PIFSTOOL` into a directory called `SYSTEM` underneath the `PIBRIDGE-00` disc directory, in each case if the directory/file does not already exist.
* Copies the default "tape" backup handler, `tapes.sh`, into `/etc/econet-gpio`
* Copies the utilities as a whole into `/usr/local/bin` - having first changed their group to `econet` (which group it will have created)
* Copies sample configuration files to `/etc/econet-gpio`
* Creates a system service `econet-hpbridge` and sets it to enabled, and starts it.
* Copies a 32K BBC Memory dump into `/etc/econet-gpio`, which is used for *VIEW emulation for virtual stations within the bridge



