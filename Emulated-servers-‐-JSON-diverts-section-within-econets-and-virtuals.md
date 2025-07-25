# Introduction

This page describes how to configure virtual servers within the HP Bridge which are accessible from anywhere on the network, including from Econet stations, over trunks, via pipes and AUN clients.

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
           "fileserver-path":"\/home\/pi\/econetfs",
           ...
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

Once a station is defined, additional keys can be added in the same object which set the parameters for a fileserver. They are as follows:

| Key | Type | Description | Mandatory? | Default | Example |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `fileserver-path` | String | Path in the host filesystem to the top level of the fileserver's storage space (i.e. the directory in which the virtual disc directories are created). | Y | (None) | `"fileserver-path":"\/home\/pi\/econetfs" |
| `fileserver-new-user-quota` | Integer | Number of kilobytes of free space to allocate to a new user | | 0 | `"fileserver-new-user-quota":10240` |
| `fileserver-tapehandler` | String | Path in the host filesystem to the script to handle virtual tape operations. The operation of this script is not yet documented, but please see the default version which installs at `/etc/econet-gpio/tapes.sh`. | | `/etc/econet-gpio/tapes.sh` | `"fileserver-tapehandler":"\/etc\/econet-gpio\/mytapes.sh"` |
| `fileserver-tape-completion-handler` | String | Path in the host filesystem to the script to be called by the tape handler script after it completes an operation. This is also undocumented. It can be used, for example, to copy a freshly unmounted `tar` archive out of the `Tapes` directory to external storage. | | (Unset) | `"fileserver-tape-completion-handler":"\/etc\/econet-gpio\/my_tape_completion_handler.sh"` |

The configuration of a fileserver requires not only the directory set by `fileserver-path` to exist and be writeable by the user running the HP Bridge, it is also necessary to create at least one virtual disc directory thereunder. Such directories have a specific naming convention which is a hexadecimal digit (with letters in upper case) followed by the disc name of up to 16 characters. E.g. `0HOME`. The install routine will create a top level directory in `~/econetfs` and an initial disc. Once a fileserver starts, it will create a configuration file (`Configuration`) and blank password file (`Passwords` - not in Acorn or MDFS format, but a layout unique to the HPB FS) as need be.

# Configuring a print server

The `printers` key within a diverted station object is an array of printers which are available on the virtual server being defined. Each entry in the array corresponds to a single printer.

## Printer objects

The following keys may be used in a print server object - that is, one of the objects contained in `{ }` within the array of objects that is the `printers` array.


| Key | Type | Description | Mandatory? | Default | Example |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `acorn-name` | String | Acorn printer name. Maximum 6 characters. Upper case. | Y | (None) | `"acorn-name":"MATRIX"` |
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