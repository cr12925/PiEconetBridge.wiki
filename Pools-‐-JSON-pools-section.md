# Introduction

Pools are intended to solve an issue which arises when many Econets are trunked together where there are overlapping network numbers, as is commonly the case. Whilst trunks can have address translation applied, that operates only at the granularity of a whole network (i.e. 254 potential stations). As there are only 254 usable network numbers, translation at the level of network numbers would be rapidly exhausted, and become hard to manage. 

The aim of pools is to allocate publicly reachable network and station number pairs only to those stations which are active on a network, allocated either statically (for servers, so that the same address can always be used to reach a given host), or dynamically when a given station is sending or receiving traffic. 

Such an approach can allow potentially thousands of stations (on overlapping network numbers) to communicate with each other through one or more trunks.

The pool system can be applied to Econet interfaces on a bridge as well as trunks.

# Principles

Assuming the following definitions:

* "Client Network" means an Econet-like network at a site.
* "Client Station" means a station (real or otherwise) on a Client Network.
* "Trunk" means a trunk between two Pi Econet Bridges (see other documentation).
* "Pool" a set of networks defined by a Pool Definition.
* "Pool Definition" means a set of networks identified collectively by a Pool Name.
* "Pool Name" means the name associated with a Pool Definition.
* "Pool Assignment" means the assignment of a Pool to an Econet or Trunk interface.
* "Pool Allocation" means the allocation of a station address from a Pool to a given Client Station. Such allocations are either static or dynamic.

For the purposes of this page, let's assume we have three Client Networks - A, B and C. Each uses network number 1 (though that is not essential to the example, just for convenience). Each network has 3 Client Stations:

* Client Network A has live stations at addresses 1, 2, and 3
* Client Network B has live stations at addresses 100, 200 and 300
* Client Network C has live stations at addresses 1, 99 and 300

Thus it can be seen that the three Client Networks overlap both in network number, and in some cases station number. If they were simply trunked together they would not be able to communicate because none of the Client Stations would know to send traffic "off network" to the other Client Networks since they all have the same number. Even if they could, station 1.1 on Client Network A could never communicate with station 1.1 on Client Network C, and likewise 1.300 on Client Networks B & C.

This could be solved with trunk NAT (see the trunks page), but that would not scale well if there were many such networks, and hence pools.

Now let us assume we have defined a Pool called "MYPOOL" which includes network numbers 60, 61, 62 and 63, and that Client Networks A, B & C are all trunked together at a central point, we'll call Bridge D. (The central point is important: pools can only function, effectively, when applied to a trunk interface on a bridge which has a lot of networks connected. Pools can be implemented in series, trunk after trunk, but that would be unusual.)

Now assume that on Bridge D the pool "MYPOOL" is applied to the trunks through which Client Networks A, B & C connect to Bridge D, either for all networks or at the very least for network 1 in each case. Now, so far as anything those Client Networks communicate with in or beyond Bridge D, network 1 at any site A, B or C will no longer be "seen" as network 1. Instead, all Client Stations that communicate through Bridge D will have their source addresses changed to an address picked out of networks 60, 61, 62 or 63. (The allocation strategy is to pick the first available address from the lowest numbered network first, then the lowest from the next network, and so on. So Client Stations communicating from sites A, B or C through Bridge D will be allocated 60.1, then 61.1, then 62.1, then 63.1, then 60.2, and so on.)

A timeout exists whereby if no traffic passes through the pool for a given period, the pool will de-allocate the Pool Allocation from a Client Station. Subsequent communication from the same Client Station may or may not be given the address which was previously allocated.

By doing so, many Client Networks, with or without overlapping network numbers, can be trunked together and communicate successfully whilst using an efficient number of publicly available (network,station) tuples, with re-use after an appropriate idle period.

Finally, it is possible to create a Static Pool Allocation so that, for example, a Client Network containing a server can make that server accessible publicly, despite the pool, on a stable address which will not time out.

# Implementing pools

There are two phases to pool implementation. First the Pool must be created. Then, secondly, the Pool must be applied to a Trunk or Econet interface, either for all networks beyond that interface, or for selected network numbers.

## Creating a pool

Pools are created in the `pools` key at the top level of the JSON configuration, here:

```
{
  ... rest of configuration ...
  "pools": [
    {
      ... pool 1 configuration ...
    },
    {
      ... pool 2 configuration ...
    }
  ],
  ... rest of configuration ...
}
```

As can be seen the `pools` key is an array of pool objects. The keys available in a pool object are as follows:

| Key | Type | Description | Example |
| :-- | :--  | :--         | :--     |
| `name` | String | Unique text name for the pool | `"name":"MYPOOL"` |
| `nets` | Array of Integer | List of network numbers into which traffic will be pooled | `"nets":[ 60, 61, 62, 63 ]` |

By way of example, to create the pool referred to in the "Principles" section above, the following configuration fragment can be used:


```
{
  ... rest of configuration ...
  "pools": [
    {
      "name":"MYPOOL",
      "nets": [ 60, 61, 62, 63 ]
    }
  ],
  ... rest of configuration ...
}
```

## Applying a pool to an interface

**Note**: Where a pool is applied to an Econet interface, it will only be applied to traffic which actually enters the bridge for processing. Thus, even if (say) network 1 is subject to a pool on a bridge attached to the Econet, traffic to and from networks which are either purely local to that network (i.e. they do not enter the bridge at all) or between that network and other networks accessible via a _different_ bridge (be it Pi Econet Bridge, or Acorn or SJ Research), which therefore also do not enter the bridge for processing, will _not_ be subject to the pool.

To apply a pool to an Econet or Trunk interface, use either the key `pool-assignment` or, if all networks on the interface are to be pooled, `pool-all`.

To apply a pool for all networks on the interface, add the `pool-all` key to the Econet or Trunk definition. For example, the configuration on Bridge D (in our example above) would be something like this:

```
{
  ... rest of configuration ...
  "trunks": [
    {
      ... rest of trunk configuration to Site A ...
      "pool-all":"MYPOOL"
    },
    {
      ... rest of trunk configuration to Site B ...
      "pool-all":"MYPOOL"
    },
    {
      ... rest of trunk configuration to Site C ...
      "pool-all":"MYPOOL"
    }
  ],
  "pools": [
    {
      "name":"MYPOOL",
      "nets": [ 60, 61, 62, 63 ]
    }
  ],
  ... rest of configuration ...
}
```

# Creating a static pool allocation

To ensure that a server (or any other station) has a permanently allocated address in the pool so that it can be accessed without keeping sufficient traffic flow to stop the allocation timing out, use the following `statics` key in the relevant pool definition. The `statics` key is an array of objects representing the static mappings. Each object must have the following keys:

| Key | Type | Description | Example |
| :-- | :--  | :--         | :--     |
| `interface-type` | String | "trunk" or "econet" (presently case senstive) | `"interface-type":"Trunk"` |
| `interface-ref` | Integer | Network number (for Econet interfaces), or local port number (for Trunk interfaces; i.e. the port number in the child trunk definition _not_ the multitrunk parent port number) | `"interface-ref":1` |
| `source-net` | Integer | Network number within the Client Network for the Client Station which is to be translated | `"source-net":1` |
| `source-stn` | Integer | Station number of the Client Station to be translated, within the Client Network | `"source-stn":100 |
| `static-net` | Integer | Network number within the pool to which the Client Station will be translated | `"static-net":60` |
| `static-stn` | Integer | Station number within `static-net` to which the Client Station will be translated | `"static-stn":254 |

So, for example, suppose station 1.200 on Client Network B is to be statically mapped to address 63.254 in MYPOOL, the relevant configuration on Bridge D would include the following (assuming that the trunk to B has local port number 35000 in its trunk definition):

```
{
  ... rest of configuration ...
  "trunks": [
    {
      ... rest of trunk configuration to Site A ...
      "pool-all":"MYPOOL"
    },
    {
      ... rest of trunk configuration to Site B ...
      "pool-all":"MYPOOL"
    },
    {
      ... rest of trunk configuration to Site C ...
      "pool-all":"MYPOOL"
    }
  ],
  "pools": [
    {
      "name":"MYPOOL",
      "nets": [ 60, 61, 62, 63 ],
      "statics": [
        {
          "source-net":1,
          "source-stn":200,
          "static-net":63,
          "static-stn":254,
          "interface-type":"trunk",
          "interface-ref":35000
        }
      ]
    }
  ],
  ... rest of configuration ...
}
```

# Impact on bridge announcements

Pool networks are announced on trunk and Econet interfaces (unless filtered) in the usual way. They are advertised on the trunks to Client Networks as well, in order to facilitate communications from one Client Network to another via the pool. Indeed, it is possible for a Client Station to communicate via a pool address which has been assigned to a different Client Station on the _same_ Client Network.

For example, if on Client Network A, station 1 has communicated via Bridge D and been allocated address 60.1, and station 2 on the same Client Network has a server which has also communicated via Bridge D, and been allocated address 61.1. Station 1.1 at Client Network A can communicate with 1.2 over the local network as normal (though on the Econet itself it will address traffic to 0.2 as usual). However, it can also communicate with station 1.2 by sending traffic (e.g. `*I AM ...`) to 61.1. The traffic will go up the trunk, be translated, and sent back down again, and station 1.2 will see the source address as 60.1, but the connection will still work.

Any networks which are announced from a Client Network which are subject to pooling are _ignored_ by Bridge D when it receives the announcement (and will be shown in bridge update debugging with a `P` suffix). That is because nothing connected to Bridge D except the Client Network's own trunk needs to know of any pooled networks at that site, so they are not put in the networks table at all. The internal structure of the Client Network, as far as the pooled networks are concerned, is entirely hidden "behind" the pool.

Bridge D will continue to announce all reachable (non-pooled) networks on the Client Network trunks as with any others, along with all the networks in its Pool Definitions. Even those networks can be filtered using bridge protocol filtering.

Unless all networks on a given Trunk or Econet are pooled, Bridge D will still process bridge reset packets arriving on the pooled interface, since such resets will indicate that Bridge D (and connected bridges) should now at the very least drop the non-pooled networks routed via that interface from their networks table.

Where _all_ networks from a given Client Network are pooled, Bridge D will ignore bridge reset packets arriving on the relevant trunk because they cannot make any difference to its network table, and would be propagated to all other trunks and Econets which could cause wholly unnecessary disruption. It will, though, _send_ bridge reset packets to a Client Network - it may be that the Pool has been reconfigured, or a bridge re-started, or something else, so those resets still need to be sent.