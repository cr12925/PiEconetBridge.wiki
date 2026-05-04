# File server

* Fileserver code restructured to be extensible, and a single thread per server
* Limit on number of fileservers supported removed
* Limit on number of logged on users and open files (at system level) removed. (Limit on maximum number of handles for a logged in user remains 30.)
* Fileserver now dynamically allocates memory instead of statically, which should save on RAM
* `*FLOG` has been removed in favour of `*LOGOFF`
* `*PRIV` will now take an expanded privilege parameter (see file server commands page)
* `*NEWUSER` takes a new privilege parameter to set privileges at user creation time.
* `*NETCONF`/`*NETCONFIG` have been retired in favour of `*FSCONFIG`
* `*FNLENGTH` has been retired in favour of `*FSCONFIG FNLENGTH <n>`
* `*FSDEFPERM` has been retired in favour of `*FSCONFIG DEFPERM <(D)perm>`
* `*NETCONF BIGHANDLE` has been retired. The FS now determines how many handles a user can have based on their machine type / NFS version.
* The FS will now send larger data burst packets to Archimedes and RISC PC class machines, if it discovers one at login
* Human-readable output of FS Examine now pads filenames to 10, 40 or 80 characters depending on the length of the longest
  filename in the directory in question, in order to make output tidier.
  * `*INFO` output modified similarly based on length of the one filename being returned.
* The previous, rather heavyweight, load dequeuer has been retired in favour of one which simply reads the relevant file on demand.
* MDFS tape interface implemented, with up to four drives by default (MDFS had one only).
  * Further tape management commands:
    * (MDFS `*TAPEINFO` should work on currently selected tape - see `*TAPESELECT`)
    * `*TAPEMOUNT <tapename> [<drive no.>]`
    * `*TAPEDISMOUNT <drive no.>`
    * `*TAPESELECT <drive no.>` - Selects the drive to use if none specified, either on cmd line or when using MDFS calls
    * `*TAPEFORMAT <tapename>`
    * `*TAPEBACKUP <discname> <partition> [<drive no.>]` - Back up FS disc "discname" onto partition nn of the tape in either the currently selected drive, or the specified drive.
* User quotas implemented. No quota is adjusted for System users. If a user has an unexpected quota (which may default to nil!), use the Acorn `*SETFREE` utility to set it to something else. The utility takes a username and a number of bytes free in hex. E.g.

  `*SETFREE CHRIS 1000`

  sets CHRIS's free space to 65,536 bytes irrespective of what the user presently has stored. `*CREDIT` and `*DEBIT` are implemented (see file server documentation) which set the figure in Kb.


# Bridge generally

* Legacy configuration form is now internally converted to JSON and implemented from the JSON. The resulting JSON can be written to a file using a command line switch `--json-config-write`
* The bridge will look for `/etc/econet-gpio/econet-hpbridge.{cfg,json}` and will read the most recently modified. If the JSON is more recent, it will use that. Alternative config files (both legacy and JSON) can be specified with `-c` and `-j` respectively.
  * Thus you can convert your legacy config to JSON using the switch above, and then save it as `econet-hpbridge.json` and
  unless you subsequently modify your legacy file (.cfg), the bridge will use the JSON version.
* The JSON config is intended to facilitate web-based configuration of the HPB. When that is done, it will hopefully also be friendly to text-browsers such as lynx so as to provide an effect text-based config tool.
* The JSON config "general" key can have within it keys which reflect the long command line parameters so that those settings can be made semi-permanent without having to have them on the command line.
* Machine types now vary depending on platform; NFS version set to 0x05 and LSB matches main bridge version (&22). Machine types are:
  * Manufacturer
    * &EC - Generic (or unknown)
    * &EE - Raspberry Pi
  * Machine type
    * &E0 - Unknown non-ARM
    * &E1 - Unknown ARM
    * &ED - Pi 5 (bridge will run but the hardware is incompatible at present)
    * &EE - Pi 4
    * &EF - Pi 3
* Bridge will attempt to calculate an approximate network clock speed in kHz based on time taken to transmit packets of more than 500 data bytes in a 4-way transaction. It isn't that accurate, but it's somewhere near.

# Firewalls

* Each interface and device can have an inbound and outbound firewall chain associated with it to provide granular filtering. Inbound means from the device - e.g. received on a trunk or from a pipe. Outbound is the converse. Inbound filters must be configured to filter traffic with network / station numbers as received, i.e. before any NAT or pooling. Outbound filters are the reverse - the matching is done prior to the undoing of any NAT etc.

# Code generally

* Fileserver, Printserver, IP Gateway server, teletext server and FindServer server have all been modularised out into separate source files for ease of coding.

* Bridge can now be configured to listen for local network AUN/IP broadcasts on port 32768 and deal with them appropriately

* The MDFS `*ENABLE`/`*DISABLE` functionality (which controls whether the library is searched on `LOAD`/`OPEN` as well as `RUN`, short saves, and `*DELETE` with wildcards) is now implemented but is only operational if in MDFS mode. See the Fileserver documentation for these options.

* BeebEm / Other emulators AUN 'gateway' functionality implemented, allowing emulators to send traffic for any station to the bridge on a dedicated port, to save mapping every possibly AUN host via an exposure on the bridge. Also saves exposing AUN hosts and networks in the bridge if you are only using emulators and not true AUN devices like RISC OS.

* Virtual file `%CLOCK` implemented in fileservers which allows read-only access to a file containing a list of clock rates, per Econet device, configured on the local bridge. NB: this cannot and does not work out the clock speed of a hardware clock elsewhere on the network. It will only ever report clock speeds configured on the HPB itself. If there are none, this will give `"Not found"` to a client station.

* Read users from FS now will not show a non-privileged user where the privileged users are logged on.

* AUN broadcasts will now be sent to the local LAN  (but not to AUN clients on distant subnets via routers, since Acorn's systems don't do that either). Where an exposed host needs to broadcast, and its exposure is on the loopback, the bridge will construct a bespoke ethernet frame using a packet socket. This requires either setuid root or (better) cap_net_raw, the latter being what the installer will try to set. If your filesystem does not support xattrs (which is where Linux stores capabilities), then this won't work.

* The bridge also listens for AUN broadcasts on the LAN and will process them accordingly, allocating the source of the traffic a dynamic AUN host if dynamic AUN is enabled. If you have two or more such broadcast listeners on the LAN, it is even more important that your bridge / trunk topology does not have loops in it otherwise a broadcast storm will result.

* Bridge now implements a special AUN-extended gateway for emulators (though at the time of writing BeebEm's development branch is the only implementation) to avoid having to configure the emulator with all your AUN hosts / networks. Once a client uses the gateway, the bridge will send ALL AUN traffic for that client (except broadcasts) through the gateway, though it will still handle traffic it receives on ordinary exposures if it turns up. Broadcasts are sent both on the LAN and via gateways. Recipient AUN machines are expected to work out which to process, based on whether they are LAN-local to the bridge. See the AUN extended gateway documentation.

* Teletext server now implemented.

# Known problems

Using the "Fileserver shutdown" command, either in `*FAST` or through the Fileserver Operations interface will crash the bridge. There appears to be some heap corruption somewhere I have not yet tracked down.

The `*FAST` server itself remains a little temperamental, specially in terms of triggering more output when required.

# IMPORTANT - Migration of files for RISC OS Users

If you have RISC OS files in your fileserver which have filenames involving a hard space (character &A0) then they will need to be renamed on the linux command line. The old fileserver used the `#` character as a substiute for hard space, unnecessarily. Support for this was removed in 2.2 to facilitate the tape system believe it or not. I will try and come up with a way of doing this 'en masse' for users.

# The TODO list prior to release

* Migrate FS, PS, IPGW and Findserver modules to use the new extensible module interface
* Alongside that, move FS parameters into a separate block within each virtual station
* Provide JSON tag in FS parameters which defines which named users have the `bridge` privilege, rather than having to enable it for all `SYST` users on all fileservers
* Make the bridge (and any compiled in modules) produce JSON schema automatically so that the web interface just 'learns' about new changes
* Finish the web configuration interface
