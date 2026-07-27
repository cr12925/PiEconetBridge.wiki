# Introduction

This page describes how to configure virtual servers within the HP Bridge which are accessible from anywhere on the network, including from Econet stations, over trunks, via pipes and AUN clients.

*In all the examples on this page, `...` just means "other JSON" and is itself not a JSON statement.*

# Where to put the configuration

The `econets` and `virtuals` keys within the top level of the JSON configuration for the bridge each have a permissible key `diverts`, in which virtual stations (emulated within the bridge) can be defined. These are called "diverts" because they exist within an Econet (or virtual) network whose traffic would normally be routed elsewhere, but which is "diverted" to the virtual/emulated station defined by the commands below. Thus, for example, where the bridge is connected to a real Econet and a diverted station is created with a station number on that Econet, the bridge will listen for traffic for the station so that stations on the Econet can communicate with it in just the same way as a real Acorn machine physically connected to that network.

So the configuration items below form keys within an object, where each object represents a given station number within its parent network (i.e. that of the Econet or Virtual network in whose configuration block the `diverts` key has been included). The `diverts` key is an array of such objects, so that more than one virtual server can be created on any given network. Each such virtual station object is identified by a `station` key which defines its station number, its network number having been defined by its parent Econet or Virtual network's `net` key.

For example, the following fragment shows the definition of stations `1.254` as a fileserver and `1.235` as a print server:

```
{
  "general": 
  {
    ...
  },
  "econets":
  [
    { 
       "net":1,
       ...
       "diverts": [
         {
           "station":254,
           "fileserver":
           {
              "directory":"\/home\/pi\/econetfs",
              ...
           },
         },
         {
           "station":235,
           "printers": [ ... ],
           ...
         }
      ]
    }
  ],
  "virtuals": [
     ...
  ],
  ...
}
```

# Configuration key required for all virtual stations

A virtual / diverted station cannot exist without at `station` key which defines its station number within its parent network. The key `station` is a simple integer from 1 to 254, as shown above.

# Configuring a fileserver

Once a station is defined, a `fileserver` key must be created which is itself an object. The following keys are valid within that object. If the `fileserver` key is not present, the bridge will not start a fileserver on the station in question.

| Key | Type | Description | Mandatory? | Default | Example |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `autostart` | Boolean | Whether the server automatically starts or must be manually started | | | `true` | `"autostart":false` |
| `default-quota` | Integer | Number of kilobytes of free space to allocate to a new user | | 0 | `"default-quota":10240` |
| `drivers` | Array | Array of storage driver objects to instantiate on this server | Y | | | `"drivers": [ { "driver-name":"SYS" } ]` |
| `directory` | String | Path in the host filesystem to the top level of the fileserver's storage space (i.e. the directory in which the virtual disc directories are created). | Y | (None) | `"directory":"\/home\/pi\/econetfs"` |
| `tape-handler` | String | Path in the host filesystem to the script to handle virtual tape operations. The operation of this script is not yet documented, but please see the default version which installs at `/etc/econet-gpio/tapes.sh`. | | `/etc/econet-gpio/tapes.sh` | `"tape-handler":"\/etc\/econet-gpio\/mytapes.sh"` |
| `tape-completion-handler` | String | Path in the host filesystem to the script to be called by the tape handler script after it completes an operation. This is also undocumented. It can be used, for example, to copy a freshly unmounted `tar` archive out of the `Tapes` directory to external storage. | | (Unset) | `"tape-completion-handler":"\/etc\/econet-gpio\/my_tape_completion_handler.sh"` |

The configuration of a fileserver requires not only the directory set by `fileserver-path` to exist and be writeable by the user running the HP Bridge, it is also necessary to create at least one virtual disc directory thereunder. Such directories have a specific naming convention which is a hexadecimal digit (with letters in upper case) followed by the disc name of up to 16 characters. E.g. `0HOME`. The install routine will create a top level directory in `~/econetfs` and an initial disc. Once a fileserver starts, it will create a configuration file (`Configuration`) and blank password file (`Passwords` - not in Acorn or MDFS format, but a layout unique to the HPB FS) as need be.

# Configuring a print server

The `printers` key within a diverted station object is an array of printers which are available on the virtual server being defined. Each entry in the array corresponds to a single printer.

The print server can be started and stopped with the service name `PS` using the `*SRVSTART` and `*SRVSTOP` commands from a local fileserver, but the user must have bridge privileges to do so, or from a configured menu item for the `*FAST` server. 

The server automatically starts by default.

## Printer objects

The following keys may be used in a print server object - that is, one of the objects contained in `{ }` within the array of objects that is the `printers` array.


| Key | Type | Description | Mandatory? | Default | Example |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `acorn-name` | String | Acorn printer name. Maximum 6 characters. Upper case. | Y | (None) | `"acorn-name":"MATRIX"` |
| `autostart` | Boolean | The last printer definition which includes this key determines whether the print server (as a whole, for all printers) automatically starts (the default being that it does). (If set to `false`, it can still be started later with the `*SRVSTART PS` fileserver command, or from the `*FAST` menu (if configured). See above.) | N | `true` | `"autostart":false` |
| `default` | Boolean | Set printer as default printer if a user does not select a printer | | (None) | `"default":true` |
| `handler` | String | Path in the host filesystem to the print handler script. If not defined, then the Print server will use the default, which is `/etc/econet-gpio/pserv.sh` | | (None) | `"handler":"\/etc\/econet-gpio\/myprinthandler.sh"` |
| `parallel` | Boolean | Sets the printer as a parallel printer and will indicate as much when the Print server is interrogated with MDFS print server queries. | | (None) | `"parallel":true` |
| `priority` | Integer | Printer priority when no printer is selected by a user. Doesn't do much of any consequence, but MDFS printer primitives like to have one | | (None) | `"priority":3` |
| `serial` | Boolean | Sets the printer as a serial printer and will indicate as much when the Print server is interrogated with MDFS print server queries. | | (None) | `"serial":true` |
| `users` | Array | Array of users entitled to use this printer. The array is an array of strings. | | (None) | `"users":[ "alice", "bob", "chris" ]` |
| `unix-name` | String | Unix printer name, usable with the `lp` command. | Y | (None) | `"unix-name":"mymatrix"` |


## Example print server configuration with two printers defined

```
{
  ...
  "virtuals":
  [
    "net":2,
    "diverts":
    {
     [
      {
        "station":1,
        "printers":
        [
          {
            "acorn-name":"MATRIX",
            "unix-name":"matrixprinter",
            "parallel":true,
            "default":true
          },
          {
            "acorn-name":"LASER",
            "unix-name":"laserprinter",
          }
        ]
      }
    ]
   }
  ],
  ...
}
```

# Configuring an IP Gateway server

This section explains how to configure an IP gateway on an Econet station which can be used to by a real BBC to access the Internet when it has Phil Blundell's IPROM installed.

## Configuring the host operating system

To access the Internet, the HP Bridge's IP servers open a socket to a Linux Tunnel interface in the host system, which must be created before the system can be used. Further, traffic for the IP addresses you assign to individual Econet terminals must be routed to your HP Bridge host machine's IP address otherwise the Econet machines will not receive traffic back from the wider Internet.

Note, though, that port numbers a user inputs on the command line to the IP ROM on a real BBC are limited to 255(!), and so some destination NAT may have to be configured if you wish to access other ports on devices on the Internet, or your local network.

The IP gateway server can be started and stopped with the service name `IPGW` using the `*SRVSTART` and `*SRVSTOP` commands from a local fileserver, but the user must have bridge privileges to do so, or from a configured menu item for the `*FAST` server. 

The server automatically starts by default.

### Planning your IP addressing

You will need to decide on an IP subnet which you will use on your Econet. If you have more than one network number, you might wish to choose what used to be called a "Class B" network, such as `172.16.0.0` with a mask of `255.255.0.0` (often abbreviated to `/16` for the number of bits that are 1 in sequence in the network mask). The third octet can then be used for the Econet network number, and the final octet for the host.

Alternatively, if you have only a single Econet network number, then you might use what would have been called a "Class C" network - for example `192.168.1.0` with network mask `255.255.255.0` (often abbreviated to `/24`).

What you shouldn't do is use the same IP network as your host system is attached to. It is cleaner to keep things separate.

From now on, we'll go with the first of those two options as an example - `172.16.n.s` where 'n' is the network number and 's' is the station number, and the netmask is `255.255.0.0`.

We'll assume the IP Gateway is on station 1.253, which must not exist on any other network the bridge communicates with.

### Setting up a tunnel interface in the host system

First, you need a tunnel interface. The IP address you assign to the tunnel interface should match the IP address you assign to the IP Gateway within the HP Bridge configuration (as to which see below). Likewise the network mask must match. To create such an interface, use the following (example) commands. They could, for example, be included in a start up script such as `/etc/rc.local`.

```
ip tuntap add tun0 mode tun
ip address add 172.16.1.253/16 dev tun0
ip link set dev tun0 up
```

### Routing traffic to the host system

Assuming, for example, that your bridge's host system has IP address `192.168.1.1`, it will be necessary to route traffic for the Econet's IP address block to that address. You will either need to use the IP routing commands on each other system on the network, or perhaps you have a router which will do it for you. To add such a route on a Linux system on the local IP network, you would use a command such as

```
ip route add 172.16.0.0/16 via 192.168.1.1
```

That is to ensure that traffic destined _for_ IP addresses used by Econet stations reaches the bridge where it can be routed to the tunnel interface created above.

### Configuring the IP gateway on the HP Bridge

To configure an IP gateway in the HP Bridge, it is necessary to add the `ipservers` key to the divert station object where you wish to create the gateway. The `ipservers` key is an array, because it is possible to create more than one IP gateway on a given diverted station - though quite why you might want to do that is not clear. Here is a configuration fragment showing the `diverts` key on a network object:

```
      {
        "station":1,
        "ipservers":
        [
          {
            "interface":"tun0",
            "ip":"172.16.1.253/16"
          }
       ]
      }
```

The above creates an IP gateway using the `tun0` interface we created in the example, and sets its IP address accordingly.

The server automatically starts, but that can be disabled (so that it has to be manually started with, for example, `*SRVSTART IPGW` by a bridge privileged user on a local fileserver) by including a key `"autostart":false` in any of the interface objects.

## Configuring the client stations

To use the connection from a client station, the Phil Blundell's IP ROM must be installed in sideways _RAM_ in a _higher priority_ ROM socket to that containing NFS. It will then initialize on an `Ctrl-N-BREAK`. (It might not initialize without holding `N` down.)

Thereafter it is necessary to give the station an IP address and a default route. Using our example configuration:

```
*IPADDR 172.16.1.1
*ROUTE * 172.16.1.253
```

## Using the client station

The IP ROM provides two commands: `*TELNET` and `*TELAPI`. Each takes an IP address and port number. The first initiates a connection using the `telnet` protocol (so, for example you could install telnetd on your host system, and then use `*TELNET 172.16.1.253` and log into it). The second creates a raw connection (i.e. without telnet control codes) and bridges that connection into the serial buffer. Thus if there is a system accessible by TCP/IP on address a.b.c.d and suitable port number (30 in the example below), and the PRESTEL ROM is installed (Commstar doesn't like the IP ROM!) then you can connect to a viewdata system with

```
*TELAPI a.b.c.d 30
*PRESTEL
```

As most services use port numbers greater than 255, it may be necessary to implement some suitable destination NAT within your host system, for example with a command as follows (the explanation for which is beyond the scope of this documentation):

```
iptables -t nat -A PREROUTING -i tun0 -d 192.168.254.30 -p tcp --dport 24 -j DNAT --to-destination 192.168.254.30:6502
```

# Configuring a teletext server

These keys establish a teletext server on a diverted station device. An Acorn teletext server would broadcast a header packet for each page which it received on an attached teletext adapter. Stations were able to request pages; those requests would be queued (and the client told where it was in the queue), and then when the page was broadcast by the television channel, it would be captured and transmitted to the requesting Econet station. This an Econet station could view live teletext broadcasts just like a domestic television could back in the day.

Note that the implementation of the server in the HP Bridge does _not_ include sub-page / sub-frame functionality.

## Page numbering

Teletext pages were numbered from `100` to `999` on each channel. Back in the day there were never more than 5 channels, though the teletext server in the HP Bridge copes with `1` through to `9`.

## Where to store the pages

A directory is used to hold the teletext pages for service by one or more teletext servers in the HP Bridge. (If you want two sets of pages, you need two separate directories; if you direct two teletext servers to the same directory, they will both serve the same set of pages.)

The directory must contain sub-directories `1`, `2`, `3`, ... etc. for the channel numbers. Within each channel directory are stored files numbered `100`, `101`, etc., containing the pages, each no more than 1k long to be made available.

The top level directory can - and might sensibly be - within a fileserver storage area, accessible by Econet clients, since that will enable them to edit and save teletext pages for "broadcast". The pages can also be edited or saved there by utilities or filesystem shares in the host system.

For example, if your fileserver's top level directory is `/home/pi/econetfs` and disc 0 is in `/home/pi/econetfs/0FILES`, then there is no reason you cannot create a directory `/home/pi/econet/0FILES/Teletext` (or `:FILES.$.Teletext` from an Econet machine), and then create directories `1`, `2`, etc. within that `Teletext` directory, and then create your teletext frame files (1k each) inside each channel directory.

For the purposes of the configuration in the JSON file, the host filesystem path to the `Teletext` directory is the one you want - e.g. `/home/pi/econet/0FILES/Teletext`.

The server can be started & stopped using either (i) the `*SRVSTART TELETEXT` or `*SRVSTOP TELETEXT` fileserver commands (both of which require bridge privileges), or (ii) using a `*FAST` menu.

## Configuring the server in the JSON configuration file

Within the station object of the station the teletext server is to run on, including the `teletext` key which is an object containing a `directory` key with the pathname of your top level teletext directory. E.g.:

```
      {
        "station":1,
        "teletext": {
          "autostart":false,
          "directory":"\/home\/pi\/econetfs\/0FILES\/Teletext"
        },
        ...
      }
```
Including the `autostart` key will allow you to prevent the teletext server on this station starting automatically, as shown in the example above. The `autostart` key is optional. If not present, the default is that the server will start automatically.

# Teletext header broadcasts

The original Acorn teletext server would broadcast a header line whenever a new page/frame was broadcast "on air" - so that a client station can replicate the rolling page numbers on the top row of the display in a similar manner to the way teletext on a real television wouldh ave done.

The HP Bridge's teletext server does just that. Those headers are broadcast on port `&B5`. However, they generate an annoying amount of network traffic, since they are globally broadcast. The HP Bridge's server therefore has a command to turn them off. Disabling those broadcasts doesn't impact a client's ability to request a page - all it does is stop the rolling page number display.

To disable the header broadcasts, including the following key in the JSON configuration in the same place as the `directory` key:

```
      {
        "station":1,
        "teletext": {
          "directory":"\/home\/pi\/econetfs\/0FILES\/Teletext",
          "header-broadcast":true
        },
        ...
      }
```

# Controlling access to the teletext server

It may be that you wish to either retain the header broadcasts, but stop them going outside your own network area, or to stop users outside specific Econet networks from using your server. This is all possible with the firewall functionality. For example, including the following rule objects in the inbound ruleset for the virtual station running the teletext server will do as indicated in each of the comments:

```
  {
   "port":179,
   "src-net":1,
   "accept":true,
   "comment":"Allow teletext commands from my network"
  },
  {
   "port":179,
   "accept":false,
   "comment":"Drop teletext commands from any where else"
  },
  ...
```

And these on the outbound ruleset:

```
  {
    "dst-net":1,
    "server-type":"TELETEXT",
    "accept":true,
    "comment":"Allow replies to TELETEXT servertype queries from my network (1 in this example)"
  },
  {
    "server-type":"TELETEXT",
    "accept":false
    "comment":"Drop all other replies to TELETEXT servertype queries - which will stop a client finding the server by broadcast"
  },
  {
   "port":181,
   "dst-net":1,
   "accept":true,
   "comment":"Allow header broadcasts to my network (1), port 181 being &B5 in hex"
  },
  {
   "port":181,
   "accept":false,
   "comment":"Drop header broadcasts to other networks"
  },
  ...
```

# Enabling a `*FAST` server on a virtual station

All that is required is to create a *FAST menu (see elsewhere in the Wiki), and then assign that menu to a station object within a `diverts` array. The relevant key is `fast-menu`. E.g.

```
  ...
  "fast-menu":"MYMENU",
  ...
```

# Firewalling

Individual station objects can have their own firewall rules applied. The relevant keys are:

| Key name | Type | Description | Default | Example |
| :---     | :--- | :---        | :---    | :---    |
| `fw-in` | String | Firewall chain to apply to traffic arriving _from_ the virtual station _into_ the bridge | (Unset) | `"fw-in":"FW1.254_IN"`|
| `fw-out` | String | Firewall chain to apply to traffic goint _to_ the virtual station _from_ the bridge | (Unset) | `"fw-out":"FW1.254_OUT"`|