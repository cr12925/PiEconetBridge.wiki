# Introduction

The Pi Econet Bridge supports connections to the Econet network (including to distant sites connected via trunks) from application code running on the bridge host using named pipes. Unix-like operating systems have had a facility for pipes, including named pipes, for some time. For more information on Unix pipes, see (for example) `man 2 pipe`. A "named pipe" is a pipe which exists in the filesystem.

The bridge allows a pair of named pipes to be created (and removed when the bridge exits) which provide communication paths to and from the bridge respectively. To configure a pipe connection to the bridge, it is necessary to create a diverted station on an existing Econet or Virtual network (see elsewhere), and include the `"pipe-path"` key in the diverted station configuration. 

**The pipe must be the only use of the particular diverted station: since all traffic addressed to the diverted station in question is sent to the pipe, it is not possible to have both a pipe and (for example) a fileserver on the same diverted station.**

This is very much a placeholder at the present because there is little in the way of widespread use of the pipes so far as the author knows. If more detail is required here, please let me know and I'll add it later.

# Configuring a pipe connector

To configure a pipe connector you will need to identify, effectively, a filename in the filesystem. That filename will be used as a base for two named pipes, one named `XXX.frombridge` and the other named `XXX.tobridge`. They do not need to be, and ideally _should_ not be, in the storage space used for any fileserver within the bridge. Typically they would be created in the host system's `/tmp` directory. It may be useful to include in the filename the network and station number that the pipe is used for.

In the example below, a diverted station `5.100` is created in a virtual network `5`, and the pipe path chosen is `/tmp/econet-5.100`. Thus two directory entries will be created when the bridge starts up: `/tmp/econet-5.100.frombridge` and `/tmp/econet-5.100.tobridge`.

Each of those named pipes (the directory entries) is unidirectional. One can be opened for writing by application code to send traffic to the bridge (`.tobridge`) and the other is opened read only (`.frombridge`).

Here is the example configuration:

```
{
  ... other configuration ...
  "virtuals":
  [
    {
      "net":5,
      "diverts": [
        {
          "station":100,
          "pipe-path":"\/tmp\/econet-5.100"
        }
      ]
    }
  ],
  ... other configuration ...
}
```

# Using a pipe connection

It is probably best to look at the example programmes (see below) to see how to use a pipe connection. In brief, the following should be noted:

* The bridge will not send traffic to a pipe until it detects that an application programme has opened the `.tobridge` pipe. It will then open the `.frombridge` pipe.
* Once the `.tobridge` pipe has been opened, it is necessary to send some traffic to the bridge to "wake it up". Typically, that would be a bridge WhatNet query.
* When you are finished with the pipe, close both pipes in your application.
* Packets arrive as bridge-extended AUN with length specification, so they are AUN packets with 2 length bytes and 4 addressing bytes on the front, in this order:
  * Total packet length (LSB)
  * Total packet length (MSB)
  * Destination station
  * Destination address
  * Source station
  * Source address
* When you read a packet, read two bytes to ascertain the length, and then read the corresponding number of bytes to get the AUN packet with its address header. Correspondingly, to write a packet send two bytes of length data first.
* Your code is responsible for _all_ network operations for the station it represents, including responding to (for example) MachinePeek immediate requests. However, see below as to ACK and NAK.
* By default the bridge will send an ACK back into the network when it has delivered an AUN data packet to the pipe, which is designed to save coding effort for a pipe client. However, if for some reason you want to handle such matters (e.g. you want to be able to send a NAK for an Econet port you are not in fact listening on), include the `"pipe-direct":true` key in your diverted station. The bridge will then not spoof ACKs, but in turn you will be responsible for sending an ACK or NAK for _every_ data packet. If you do not, then you may find you get unwanted retransmitted data from distant stations, or (for example if accessing a fileserver) some transactions will stall.

# Example programmes

The `econet-trace.c` and `pipe-eg.c` programmes in the `utilities` directory serve as example code. It is unnecessary to write applications for the pipe system in C - indeed, there is an embryonic python programme in the repository (`pycoclient`, with its corresponding AUN library) which can use pipes. If you _are_ writing in C, the econet-gpio-consumer.h header contains various useful structures.

# Pipe firewalling

There are hooks for future use in this regard but they are not presently coded. When they are, it will be possible to apply firewall chains inbound and outbound on a pipe connection. The key `"pipe-fw-in"` will be able to be set to the name of a firewall chain to apply to traffic arriving at the bridge from the pipe, and `"pipe-fw-out"` for outbound traffic.