# Introduction

This page describes how to configure virtual servers within the HP Bridge which are accessible from anywhere on the network, including from Econet stations, over trunks, via pipes and AUN clients.

# Where to put the configuration

The `econets` and `virtuals` keys within the top level of the JSON configuration for the bridge each have a permissible key `diverts`, in which virtual stations (emulated within the bridge) can be defined. These are called "diverts" because they exist within an Econet (or virtual) network whose traffic would normally be routed elsewhere, but which is "diverted" to the virtual/emulated station defined by the commands below. Thus, for example, where the bridge is connected to a real Econet and a diverted station is created with a station number on that Econet, the bridge will listen for traffic for the station so that stations on the Econet can communicate with it in just the same way as a real Acorn machine physically connected to that network.

So the configuration items below form keys within an object, where each object represents a given station number within its parent network (i.e. that of the Econet or Virtual network in whose configuration block the `diverts` key has been included). The `diverts` key is an array of such objects, so that more than one virtual server can be created on any given network. Each such virtual station object is identified by a `station` key which defines its station number, its network number having been defined by its parent Econet or Virtual network's `net` key.

For example:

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