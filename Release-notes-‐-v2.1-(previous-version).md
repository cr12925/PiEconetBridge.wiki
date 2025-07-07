# Fileserver updates

* supports long filenames - but will cause display problems for certain client machines depending on which FSOps the client uses
* defaults to file handles with only 1 bit set for compatibility with NFS 3. Previous behaviour can be re-enabled if you are not using NFS 3 with `*NETCONF` (see below). Fileserver version string now starts "3 " to indicate to 32bit clients that a limited number of file handles is available so that the `MANYHANDLES` option is now largely redundant.
* A future version will do what Level 4 FS does and do a Machine Peek query to a station at logon, and then provide more filehandles if the station is ANFS or 32 bit.
* Changing a password to something in quotes now works properly
* Allows a system user to change another user's password with *SETPASS (see below)
* `*RENAME` now works if the fileserver storage area is mounted on an NFS share.
* Translates '/' in Acorn filenames to '.' in the underlying filesystem
* Allow system users in the FS to (i) change another user's `OPT4`/boot setting, and (ii) stop the user from changing it. See `*SETOPT` and `*PRIV <user> <+/->O`
* Some `*PRIV` options can now be used with + or - modifiers to turn on (+) or off (-)
* `*NOTIFY` messages received by locally emulated machines now display at debug level 1
* Command aliases `*NETCONFIG` (for `*NETCONF`) and `*LOGOFF` (for `*FLOG`) added
* `*FSDEFPERM` added to set default file / directory permissions (two separate tunables)
* Outbound databurst on `*LOAD` and FS Getbytes now waits for AUN ACKs.
* Econet retry time increased to 25ms from development branch of 2.1 so as to improve RISC OS Econet compatibility due to RISC OS 'Not listening' bug
* Added `*BRIDGEVER` to fileserver
* Added FS Op &60 (96) to control fileserver and bridge from client stations. See PIFS-v2.1-FSOP

# Kernel updates

* Kernel module and the bridge supports all the immediate operations which in fact use a 4-way handshake (e.g. OSPROC, USRPROC, JSR).
* Kernel now supports 64 bit operations, and uses the Linux kernel's own calls for accessing GPIO Clock and PWM function (for the ADLC clock and Network clock respectively). It continues to write directly to the GPIO hardware for speed, having attempted to use the official calls for that purpose without success.

# Core bridge functionality

* The original userspace bridge utility has been removed. The HPB is now stable and has far better functionality.
* Bridge now has pool address translation enabled to facilitate trunking of a significantly larger number of networks together where most stations are clients rather than servers
* Bridge now implements a PiBridge-unique AUN type "INK" to signal when  an immediate query is unroutable over a trunk, or the local wire station has done the immediate equivalent of "Not Listening" (i.e. line idle on tx of a two-way immedaite). This signals to a distant bridge that it can drop its flag fill on its local wire (where the sender of the immedaite it) so that the network can do something else. This considerably speeds up the operation of, for example, `*STATIONS` and `!Machines`.
* Trunks whose DNS does not resolve now will not stop the bridge starting. The trunk will start but will send no traffic until DNS works. When the name of the far end of the trunk can be resolved, a debug message is output and the trunk will come into full operation.
* New facilities for setting default directory & file permissions in each FS. See `*FSDEFPERM`. Fileservers with an existing configuration file will adopt a default of WR/R for both directories and files for backward compatibility. Fileservers created for the first time will adopt `WR/R` for directories, and `WR/` for files (to match Acorn servers).
* New per-FS tuneable `NETCONF` `ACORNDIR` which turns on and off the masking of `WR/R` bits on directories so that displays mirror those from Acorn servers when turned on. This also affects the permissions bytes sent in non-human-readable FS operations such as GetObjectAttributes. This can be enabled and disabled 'live'. Note that if any permission other than `WR/R` is set (ignoring `L` and `P`/`H` bits), then the full permission will be reported to the client in both human and non-human-readable forms.
* econet-isnets added
* Pipe client utilities which uses the IsNets broadcast to identify which networks are known
