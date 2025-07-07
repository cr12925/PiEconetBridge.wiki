# Introduction

As with all Econet file servers, the bridge's FS listens on port &99 for requests from users. It implements the full set of Acorn primitives up to Level 3, together with _some_ Level 4 operations, and attempts to implement the 32-bit variants of Load/Save/Getbytes/Putbytes/etc. found in Advanced Level 4, though these are untested.

It now reports itself as a Level 4 server as a result.

# Core Acorn FS Operations

These are well documented elsewhere on the net.

# MDFS extensions

These are documented in the MDFS manual, which can be found by searching the net. Only a limited number of these remain unimplemented, for example those to do with encryption keys and certain password file oeprations.

# Pi FS's own extension

The bridge's FS implements a number of file server operations which are unique to itself, typically to provide functionality not available elsewhere, and to control the bridge itself. A sample tool, `PIFSTOOL` is installed in `$.SYSTEM` on fresh installations. `PIFSTOOL` implements some of these calls for demonstration purposes.

## How to use the Pi FS's extensions

The FS extensions are mostly under FS Op &60 (but see below as to an extention to FS Op &12), which is called in the usual way with a transmit block containing request &60, then a reply port number, 3 handles (URD, CWD, LIB) followed by an argument number referred to as `ARG` below. Thereafter data is transmitted which consists of the parameters for the operation.

The reply from the server will be a conventional 2-byte reply block, followed by data if appropriate.

`ARG` values 0..15 require bridge privileges (see elsewhere); 16..31 require system privileges, and 32..64 can be used by anyone (though none of those ARGs are defined at present).

## Operations requiring bridge privilege

### ARG=0 - Return Pi Bridge build information

No additional data in the request. Returns a string terminated &0D containing the github branch and version string.

### ARG=1 - Shut down the Pi

No additional data in the request. Will perform a `shutdown -h` if it the bridge has setuid privilegs. (The bridge drops any such privilege at startup, and only re-acquires it when needed.) 

Handy if you aren't nearby the Pi.

## Operations requiring system privilege

### ARG=16 - Return user ID & 2 privilege bytes for the text username contained in the request data (and terminated &0D)

Input parameters: Username, terminated by &0D

Returns:
* Bytes 0-1: Pi FS User ID (LSB first)
* Byte 2: Main privilege byte (see fs.h)
* Byte 3: Secondary privilege byte (PRIV2 in fs.h)

### ARG=17 - Return fileserver configuration

Input parameters: None

Returns:
* Byte 0: Bitfield as follows:
  * Bit 0 - 1 if ACORNHOME is set
  * Bit 1 - 1 if MDFS functionality is enabled (SJFUNC)
  * Bit 2 - No longer used (was BIGCHUNKS)
  * Bit 3 - 1 if INFCOLON is set
  * Bit 4 - No longer used (was MANYHANDLE)
  * Bit 5 - 1 if MDFSINFO set
  * Bit 6 - Reserved
  * Bit 7 - 1 if ACORNDIR is set
* Byte 1 - default file persmissions in Pi FS format (which is different to Acorn!)
* Byte 2 - default directory permissions in Pi FS format (ditto)
* Byte 3 - Reserved
* Byte 4 - Filename length

### ARG=18 - Write fileserver configuration information

Input parameters - as per the return value on ARG=17

Returns: nothing other than the usual success/error 2-byte block.

### ARG=19 - Shut down file server

Input parameters: None

Will presently crash the bridge. Do not use.

### ARG=20 - Log user off

Input parameters: byte 6 is secondary parameter (see below), with parameter data at byte 7 onwards (ditto)
* SecARG=0 - Log user off by username. Parameter is the username terminated by &0D. This will log the user off at all stations at which they are logged on on this server.
* SecARG=1 - Log user off by UID. Parameter is a two-byte user ID, LSB first. Otherwise does the same as SecARG=0.
* SecARG=2 - Log user off who is logged on at a particular station. Parameter is two bytes, net then station. Does not log the same user off anywhere else.

Returns: Two byte integer (LSB first) indicating how many stations were logged off as a result of the call.

### Pi FS Extension to FS Op &12 (Get Object Info)

Calling this function with ARG=&60 will produce the full pathname of the file supplied in the standard argument block, together with its metadata:

* Bytes 0-3: Load address
* Bytes 4-7: Execute address
* Bytes 8-10: Length (this is not 32-bit friendly... yet)
* Byte 11: Access byte
* Bytes 12-13: File date/time
* Byte 14: Ownership byte
* Bytes 15 onwards: fully canonicalised filename, terminated with &0D





