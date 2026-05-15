Formatting of this page is a work in progress.

# Non-privileged commands

The following commands can be used by any user (logged in to the file server where appropriate).

## `*ACCESS <filespec> <attr>`
Change attributes on `<filespec>` which can be wildcard
`attr` must contain `LHWR` before the `/`, and only `WR` after (or some subset of each).
If no `/` provided, all `attr` letters presumed to relate to owner.
Letters after the `/` are for non-owner (public) access.

Abbreviatable to `*ACC.`

### Example
`*ACCESS myfile WR`
Sets permissions on `myfile` to be read/write for owner, but everyone else can see it, but not open it for reading or writing. (The same access permission on a directory will stop other users changing into that directory or otherwise accessing anything below it, regardless of access permission on the files it contains.)

`*ACCESS myfile WR/R`
Sets permissions on `myfile` so that the owner can read from and write to it, but other users can only read.

`*ACCESS myfile HR`
Sets `myfile` so that it is hidden from other users apart from the owner (and System users), and is read-only for the owner.

### Note

Users with system privileges are treated as owners of all files and directories.

## `*BYE`
Log out

Abbreviatable to `*BY.`

## `*CDIR <dirname>`

Create new directory called `<dirname>`.

Abbreviatable to `*CD.`

## `*CHOWN <filename> (<user>)`
Take ownership of `<filename>` if you own the directory it's in or are a system user
System users can, additionally, choose the username (`<user>`) that will own the file

## `*COPY <source> <destination>`
Source can be wildcard. If it resolves to more than one file, then `<destination>` *must* be a directory
This is done inside the server - does not use network time.

Abbreviatable to `*COP.`

## `*DELETE <filespec>`
Delete file specified. Note that wildcards can only be used if enabled with `*ENABLE`.
Cannot be used to delete locked files, or directories which are not empty.

Abbreviatable to `*DEL.`

## `*DIR <directory>`
Change current working directory

Abbreviatable to `*DI.`

## `*DISABLE <function>`

See system privileged documentation. This command achieves the same ends but for the current user only. No `<userid>` may be supplied by a non-privleged user.

Abbreviatable to `*DIS.`

## `*ENABLE <function>`

See system privileged documentation. This command achieves the same ends but for the current user only. No `<userid>` may be supplied by a non-privleged user.

Abbreviatable to `*EN.`

## `*I AM <username> (<password>)`
Log in, specifying password if required. 
NFS and ANFS will allow the use of `:` instead of a password, and will accept the password on (concealed) input before passing it to the server, but that is all done locally to the client station and not in the file server.

Synonym: `*IAM`

## `*INFO <filename>`
Show load, execute, length & system internal name for one file. Wildcards are not accepted. The output is more detailed if the FS option MDFSINFO is switched on.
Abbreviatable to *I.

## `*LIB <directory>`
Change library directory for this login session

## `*LOGIN`
See `* I AM`

Abbreviatable to `*LOGI.`

## `*OWNER <filename>`
Display owner name as an error.

Abbreviatable to `*OWN.`

## `*PASS <old password> <: or new password>`
Change password. The `:` functionality is handled locally within NFS/ANFS.

Abbreviatable to `*PA.`

## `*PRINTER <printer>`
Select one of several printers on the fileserver. Note, this command only works if your print server is also a fileserver, because the `*PRINTER` command operates only on printers which are configured on the same local server as the fileserver the user is logged into. This mirrors what I understand to be the SJ Research / MDFS functionality of the command.  

Prerequisite: MDFS functionality turned on (`*FSCONFIG SJFUNC`) - which is the default.

Abbreviatable to `*PRINTE.`

## `*PRINTOUT <file>`
Sends `<file>` to the currently selected printer.

Abbreviatable to `*PRINTO.` 

## `*RENAME <old filename> <new filename>`
Does what it says on the tin.

Can be abbreviated to *REN.

## `*SAVE <file> <start> <+bytes|end> (<load> (<exec>))`

Save a file from memory to the network. This is really implemented in most client stations. However, older software such as that on ATOMs requires the file server to parse the command.

Abbreviatable to `*SA.`

## `*SDISC <discname>`
Select different fileserver disc.

(The library utility *DISCS should show a list)

Abbreviatable to `*SDI.`

## `*SETLIB (<username>) <dir>`

Set your library directory permanently. Effective from next login.
Setting the directory to `%` removes the setting and gives you the system default library.
Only system users can specify a username.

Abbreviatable to `*SETL.`

# Privileged commands

The following commands only work for those logged in with System privileges (e.g. `SYST`)

## `*BRIDGEUSER <+/-><USERNAME>`

Set (+) or clear (-) bridge privilege for a given username. This enables functionality such as being able to shut down the bridge machine (power off).

This cannot be used on the calling user's own username and is only 
available to those users who already have Bridge privileges.

Abbreviatable to `*BRIDGEU.`

## `*BRIDGEVER`

Display GitHub repo version (as an error)

Abbreviatable to `*BRIDGEV.`

## `*CREDIT <userid> <kilobytes>`
Add credit to user quota. Note, quotas are not enabled by default. See `*FSCONFIG +QUOTA` .

Note: this adds quota. It does not set the total quota, in distinction to the Acorn `*SETFREE` utility.

Abbreviatable to `*CRE.`

## `*DEBIT <userid> <kilobytes>`
Debit from user quota. Note, quotas are not enabled by default. See `*FSCONFIG +QUOTA` .

Note: this deducts a figure from the available quota rather than setting a new total free allowance.

Abbreviatable to `*DEB.`

## `*DISABLE (<userid>) <operator>`
See `*ENABLE`

Abbreviatable to `*DISA.`

## `*DISCMASK <USERNAME> <ALL | NONE | xxxx>`
Alternative: `*DISKMASK`

Hides disc availability on the server from a particular user.

The system will *never* hide the user's home disc, whatever you attempt to do with this command.

`ALL` will hide everything except the home disc
`NONE` will hide nothing
`xxxx` is 4 hex digits representing a 16-bit mask with one bit per disc. So bit 0 is disc 0, bit 1 is disc 1, bit 2 is disc 2, etc.

### Examples
To hide discs 4 and 9 only, set the mask to 0210 (which has bits 4 and 9 set). Remember the discs are numbered from 0. 

Abbreviatable to `*DISCM.`

## `*ENABLE (<userid>) <operator>`
	
Enable / Disable certain fileserver settings on a per-user basis. (`*DISABLE` with same parameters to undo `*ENABLE`.)

Only System users can include the `<userid>` parameter in order to set / disable a setting for another user. When used in that way, these commands only affect the user's privilege the next time they log in. (When a user uses the command, they  affect the relevant setting for the current session only, and only from the station from which the command was sent. Thus if a user uses `*ENABLE` ... from station 1.3 and is also logged in at station 25.9, the setting will only be changed for the session at 1.3 and only temporarily, because at next login the user will be given their default settings again.)

The settings which are altered by these commands only operate when the FS is in MDFS mode. Also, the commands themselves only exist in MDFS mode. However the settings they change persist when MDFS mode is temporarily off. E.g. if you set the `LIBRARY` option, and turn off MDFS mode, clients will no longer search `Library` on LOAD/OPEN, but if you turn MDFS mode back on again, whatever per-FS or per-user settings you had before will come back into operation, because they are not deleted when MDFS mode is turned off, or reset when it is turned back on.

A system user can set the equivalent flags for an FS globally with `*FSCONFIG <+/->` and the same operators.

System users can also add a username before the operator to set a permanent flag on the user.  E.g.:

`*ENABLE BLOGGS SAVES`

To unset the override:

`*DISABLE BLOGGS SAVES`

Note that the latter DOES NOT mean that the user has the setting permanently disabled, only that the permanent *enable* flag is cleared, so that the user will be subject to the FS-wide default.

There are three settings for `<operator>`:

### `LIBRARY`
Enables searching the user library on `LOAD/OPENIN`
### `SAVES`
Enables saving files < 16 bytes long if a System user has disabled that globally.
### `DELETE` 
This is the default if no operator is supplied at all.

Enables use of wildcards with `*DELETE`

Abbreviatable to `*EN.`

## `*FNLENGTH <length>`

Synonym of `*FSFNLENGTH`

_Now replaced by_ `*FSCONFIG FNLENGTH`

## `*FSCONFIG (<+/->)<function>`

Sets fileserver-wide parameters as follows. Requires System privileges.

There are several `<function>`s:

### `ACORNDIR`

Turns on the re-writing of permissions on directories so as to appear in the way an Acorn L3 fileserver would, at least when they are permissions an Acorn server would /have/ on a directory (namely, only `DW[L]R/R`). By default, the FS will show all permissions it actually has - e.g.

`DIRNAME		DWR/R`
			
When this option is set, where the directory permissions are `WR/R` (optionally with `L`) the FS will report permissions as an L3 would, which is `D/`. Since on the HPB FS permissions can be set on directories (where L3 does not permit that) and the HPB will enforce the altered permissions, if directory permissions are /other than/ `WR/R` (optionally with `L`), the HPB FS will display what has actually been set in preference to `D/` or `DL/`. Thus if the permissions on a directory are in fact	(say) `R/R` rather than `WR/R`, the FS will produce
				
`DIRNAME		DR/R`

### `ACORNHOME`

If set, users will own files below and within their home directory and nowhere else. (In its default configuration, with `ACORNHOME` **off**, the FS will allow the setting of ownership on individual files and directories irrespective of their location.)

### `COLONMAP` (alias `INFCOLON`)

If set, will use `:` instead of `.` as the separator between a filename and the `inf` extension where `.inf` files are being used to store file attributes such as load, exec, ownership, home directory flags etc.. This enables the continued use of `inf` files	where filenames in the filestore contain a `.` in the Unix-environment, which is translated to `/` in Acorn. Without this set, the effect is that all the `.inf` files become visible to acorn clients as `xxx/inf`.

### `DELETE`

Overrides *ENABLE for all users end allows them	to use wildcards with `*DELETE`.

### `FNLENGTH <length>`
Set maximum filename length. This operates immediately including for all logged on users to the FS upon which it is used. No `+` or `-` is to be supplied on the command line.

e.g.	`*FSCONFIG FNLENGTH 30`
			
Note: if files are saved with length N and the maximum length is subsequently shortened, those files will cease to be visible. They will remain on the storage area, and will become visible again when the filename length is increased appropriately. This /does not/ delete extant files with names longer than the maximum length.

### `FSDEFPERM <access>`

Set default file/directory permissions. If `<access>` starts with "D" then default directory permissions are set. No `+`/`-` may be supplied. For example:
			
`*FSCONFIG FSDEFPERM WR/R`

`*FSCONFIG FSDEFPERM DR/R`

**Warning** Please Note! This all works fine on 8 bit clients. However, RISC OS's GUI and Task Window both use the FS "Set Object Info" call which, from the GUI, implies WR/R on all directories it seems. So this command will **NOT** do what is expected on RISC OS. This 	  cannot be helped, it seems!

### `INFCOLON`

See `COLONMAP`.
		
### `LIBRARY`

Overrides *ENABLE LIBRARY for all users and means that their library will be searched not just for `*RUN` (and equivalents) but also `LOAD`/`OPENIN`.

### `MDFS`

Turns on MDFS functionality - such as extra FS Operations and commands, and the availability of a read-only MDFS-format password file at `%PASSWORDS`. (The HPB FS's own password file is at `%PIPASSWD`.)

### `MDFSINFO`

Turns on MDFS extra data provided in response to `*INFO`.

### `PIFSPERMS`

Reserved for future use. The PiFS presently has its own interpretation of the access byte which differs from L3/L4. There are macros to	help the code work out whether to do it's usual interpretation or do what L3/L4 do. However, they have not yet been fully tested, nor deployed everywhere they are needed in the FS. Use this at your peril - the results will be unpredictable.	

### `QUOTAS`

Enable or disable user quotas. System users are never subject to a quota (contrary to L3 behaviour where `*SETFREE` is still required even for `SYST`). Note, once you enable quotas, it may be that many of your users have no quota and thus cannot write any files. `*CREDIT` and `*SETFREE` (an Acorn utility) will work before quotas are enabled. You are advised to set quotas on all appropriate users *before* using this option to turn quota enforcement on.

### `SAVE`

Overrides `*ENABLE` for all users and means that they cannot save files less than 16 bytes long.

## `*FSDEFPERM <access>`

Now replaced by `*FSCONFIG FSDEFPERM`

## `*FSFNLENGTH <length>`

Now replaced by `*FSCONFIG FNLENGTH`

## `*FSSHUTDOWN`

Shut down the local fileserver. There is no `*FSSTARTUP` equivalent for obvious reasons, but you _can_ use `*SRVSTART <station> FS` on another fileserver on the same bridge.

Abbreviatable to `*FSSHUT.`

## `*LINK <source> <destination>`

Create symlink in the filesystem. <destination> will be the identical file to source from the perspective of Acorn systems.

**Note** that the system will automatically set the L attribute on the original file to remind you not to delete it, but it will show on all          the linked copies too. Take care - if you remove the underlying file, you will likely get a Seg fault when accessing any of the links.

_This is all rather experimental._

Also, the file interlocks (which are implemented!) will not notice one user opening the original file for writing and another opening a linked copy for writing.

See also `*UNLINK`

## `*LOGOFF <station>`

Forcibly logs off the user active on `<station>`.

## `*MKLINK <source> <destination>`

Synonym of `*LINK`

## `*NETCONFIG <+/-OPTION>`

Alias: `*NETCONF`

Now deprecated in favour of the `*FSCONFIG` equivalents.
	
Will accordingly be removed in a future version.

Turns FS options on/off. These persist across restarts.

The list is: `+`/`-` `ACORNHOME`, `MDFS`, `COLONMAP`, `MDFSINFO`, `ACORNDIR`. See `*FSCONFIG` in relation to each.
	
## `*NEWUSER <username>`

Create new user.

This now DOES create a home directory `$.Username` on the first disc and will set its ownership up correctly.

Note that you can change a user's home directory with `*SETHOME` but that will NOT change ownership - a user can thereby have a home directory they do not own.

**NOTE**: If you turn on the `ACORNHOME` option (`*FSCONFIG +ACORNHOME`) then Acorn Home directory ownership semantics will apply, and the user will be treated as owning everything below their home directory, whether the FS thinks they really own it or not.

To delete a user, see `*PRIV` and `*REMUSER`.

Abbreviatable to: `*NEWU.`

## `*PRIV <user> <priv>`

Set user privilege. 

`<priv>` is a letter. Those marked `+` can be prefixed `+` or `-` to turn on/off

Values for `<priv>` are:

| `+` ? | `<priv>` | Meaning |
| :---: | :---: | :--- |
| | `D` | Deleted - user cannot log in, password entry will be reused |
| `+` | `L` | Locked user - cannot log in (`-` variant returns to U) |
| | `N` | Unlocked (normal) user, but cannot change password |
| `+` | `S` | System user (`-` variant returns to `U`) |
| | `U` | Unlocked (normal) user |
| | | Setting user functionality |
| `+` | `C` | "Chroot" - user's home directory will appear to them as `$`. If using this, any library or other directories the user needs to access will need to be copied or linked (see `*LINK`) into their home directory or they will not be accessible. This will only apply on their home disc.  To hide all discs except home, so that the user sees their home directory as the only thing available on the fileserver, see `*DISCMASK` above |
| | `R` | Undoes `C` - user will see disc root directory as `$` | 
| `+` | `H` | Hide other users in user list (`*USERS`) Can have the effect (especially with `C` above and `*DISCMASK`) of making the user appear always to be the only one using the server, with the only available space being that area with their files in it. |
| | `V` | Reveal other users in user list (`*USERS`) - the opposite of `H` |
| `+` | `A` | Turn on ANFS name bodge. This causes the FS to spot filenames beginning `[0-9].` and insert a `:` on the start of the name. ANFS appears to strip colons in those circumstances - probably deliberately but it breaks some games designed to work on DFS or ADFS. The priv also causes the normalizer to recognize a digit after the colon as a disc number instead of a name. **CAUTION**: risks opening unintended files if not used with Very Great Care. |
| | `B` | Turn off ANFS name bodge. |
| `+` | `O` | Prevent user from changing boot option |
		
## `*REMUSER <username>`

Removes the user specified. What this actually does is emulate `*PRIV <username> D`. It does NOT remove the home directory, since they can be shared.

Abbreviatable to: `*REMU.`

## `*RENUSER <old username> <new username>`

Renames the user named 'old username' to 'new username'. Will not allow renaming of the logged-in user.

Abbreviatable to: `*RENU.`

## `*SETHOME (<username>) <directory>`

Permanently set replacement home directory (effective next login). If <username> omitted, works for the calling user. Otherwise operates on the named user if they exist. `<directory>` can include a `:DISC` prefix

## `*SETOPT <username> <option>`

Set specific user's boot option. `<option>` is a digit. This will change the option immediately, but will only take effect at next user logon. Further, since logged on stations cache the option they were given at login, catalogue headers from a user who is logged in when this command is used will *not* change the visible "Option xx (Off/Exec/etc.)" text. However, the option will have changed. (The reason the option changes  when the user does *OPT4,X is that the local machine updates its cache. It has no means of doing so when `*SETOPT` is used, because the station is not notified that the option has changed.)

Abbreviatable to `*SETOP.`

## `*SETOWNER <filename> (<user>)`

Set the owner of `<filename>` to `<user>` (or current user if no second parameter is given).

Abbreviatable to `*SETOW.`

## `*SETPASS <username> <password>`

Set password for another user.

Abbreviatable to `*SETP.`

## `*SRVSTART [<station>] <service>`

Start the module named `service` on the fileserver station (or on `station` if it is another locally emulated server. Requires bridge privileges as this is not controlling fileserver functions.

Abbreviatable to `*SRVSTA.`

## `*SRVSTOP [<station>] <service>`

Stop the module named `service` on the fileserver station (or on `station` if it is another locally emulated server. Requires bridge privileges as this is not controlling fileserver functions. If you want to stop the local fileserver, use `*FSSHUTDOWN`.

Abbreviatable to `*SRVSTO.`


## `*UNLINK <link>`

Removes a symlink created with `*LINK` or `*MKLINK`.

Abbreviatable to `*UNLI.`

# Built in Tape backup management commands

These operate only if MDFS functionality is turned on (`*FSCONFIG +SJFUNC`). The tapes are virtual (stored as `.tar` archives in the `Tapes` subdirectory beneath your fileserver storage directory.

## `*TAPEBACKUP <discname> <partition> [<drive no.>]`

Back up FS disc `<discname>` onto specified partition `nn` of the tape in either the currently selected, or specified, drive.

Abbreviatable to `*TAPEB.`

## `*TAPEDISMOUNT [<drive no.>]`

Dismount tape in currently selected (or optionally specified) tape drive

Abbreviatable to `*TAPED.`

## `*TAPEFORMAT <tapename>`

Formats `<tapename>` so as to be empty. Will create the tape if it does not exist.

Abbreviatable to `*TAPEF.`

## `*TAPEINFO` 

This is not actually a built in command, and is included here only for reference. See MDFS manual. Operates on currently selected virtual tape drive.

## `*TAPEMOUNT <tapename> [<drive no.>]`

Mount `<tapename>` in currently selected (or optionally specified) tape drive. Tape drives are visible (but read only) to all users, though the access permissions on the files within them are still applied - so that a user who did not have access to file `X` in the fileserver's usual storage will not have access to it on a tape that is mounted either.

Tape drives appear in the following special directories:

`%TAPE`		Currently selected drive (see `*TAPESELECT`)
`%TAPEn`	Directly select Tape drive `n`

Any attempt to write to a tape directory will result in an interlock failure and the "Already open" error, which really means "Read only" in this context.

Each tape has up to 14 "partitions". These appear as sub-directories of `%TAPEn`, named `nnDISCNAME` - where `nn` is the partition number (0-13) and `DISCNAME` is the name of the last disc backed up to that partition.

Abbreviatable to `*TAPEM.`

## `*TAPEREPEAT <interval> <time-type>`

Where a backup has been set with MDFS `SETBACKUP`, it will normally run once and then not run again.

This command makes it a regular backup instead.

`<interval>` is numeric.

`<time-type>` is one of M or Months, D or Days, H or Hours

E.g. `*TAPEREPEAT 24 Hours` will cause the backup to start again 24 hours later. 

It is the operator's responsibility to make sure the right `tapename` is mounted in a tape drive somewhere, because the backup system will still unmount the tape after each backup (and, if one is set, call the tape completion handler.)

To stop the repeat, use `*TAPEREPEAT 0`

Note that since the backup scheduler re-schedules the backup when the repeat is *set*, setting it to 0 will not stop the *next* backup. You need to use the `SETBACKUP` utility to stop that. What this command does is stop it repeating **after the next one**.

Any attempt to use `<interval>` = 0 with a `time-type`, or a non-zero `<interval>` without a time-type will generate an error.

Abbreviatable to `*TAPER.`

## `*TAPESELECT <drive no.>`

Selects the drive to use if none specified, either on cmd line or when using MDFS calls.

Abbreviatable to `*TAPES.`

## `*UNLOADTAPE`

Synonym for `*TAPEDISMOUNT`, but does not take a drive number. Operates on currently selected tape drive only.

Abbreviatable to `*UNLOA.`