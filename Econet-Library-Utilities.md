This package does not ship with any Econet library utilities for any platform (e.g. NFS3, ANFS 4.x or RISC OS). That is because they are copyright someone else. However, a search of the Internet may well reveal where you can find a copy of them. Typically, they would be installed as follows

* BBC B-compatible utilities in `$.Library`
* Master 128/ET-compatible utilities in `$.Library1`
* RISC OS utilities in `$.ArthurLib`

On a Master 128, the default library will usually be `$.Library`. However, if you set 

`*OPT5,1 `

then ANFS will look for `$.Library1` at logon and set it as library if found. It does that by attempting to run a utility (which needs to be in `$.Library`) called `FindLib`.

## System users, ANFS and libraries

Users have found that a system user logging in from an ANFS machine (typically a M128-class system) end up with library utilities being run from `$.Library` (for a BBC B-class machine) instead of `$.Library1`. This is because ANFS searches _three_ locations for library utilities rather than just the two an NFS3 (usually BBC-B) system does.

When asked to execute a command, all NFS/ANFS software will present the command to the fileserver as if it were a built in command to the fileserver. Many such commands (e.g. `*BYE`) are. If the command is not built in, the fileserver will tell the station to run the command by loading it. When loading a command, NFS 3.x looks in two locations: First, the current working directory. Second, the selected library.

This works fine for all users including `SYST` on NFS 3.x. However, the position is different with ANFS. ANFS searches in a three locations, in this order:

* Current directory
* `<homedir>.Library`
* Currently selected library

The consequence of this is that when a user whose home directory is `$` logs on (which, typically, `SYST`'s home directory will be), ANFS will search the current directory, then `$.Library`, and then the currently selected library (e.g. `$.Library1` if `*OPT5,1` is set on a M128-class station).

It will immediately be seen that this extra search of the Library folder off the user's home directory causes `SYST` (and anyone else whose home directory is $) to find the wrong library on a M128-class station, because `$.Library` exists and is the BBC B-class library.

The only apparent solution is to change the home directory of such users so that it is not $. On the Pi File server that can be done with the `*SETHOME` command.

This is not a bug in the Pi FS - a M128 station talking to a real Level 3 file server will suffer the same issue.

