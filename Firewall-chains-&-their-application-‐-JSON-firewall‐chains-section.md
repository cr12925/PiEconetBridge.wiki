# Introduction

The Pi Econet Bridge has a firewall facility conceptually similar to, but far simpler than, the Linux `iptables` system. It allows for the creation of a firewall "chain" which is set of rules, evaluated in order, which can be configured to either _accept_ or _reject_ matching traffic, or to transfer evaluation to a "sub chain". Where a sub-chain results in a match for the packet, the firewall returns that result. Where the sub-chain does not match traffic, evaluation passes to the next rule after the reference to the sub chain and continues. Each chain can have a default result (accept or reject) which applies if evaluation reaches the end of a chain without a match.

A firewall chain can be applied more than once - for example to more than one virtual station. There is also a bridge-wide firewall, applied as traffic traverses the core of the bridge. This used to be bidirectional in v2.1, but is no longer.

There are two stages to implementing a firewall on a particular device or interface: first a firewall chain must be defined; second the chain must be applied to the desired device or interface. As firewall chains are unidirectional, where firewall chains can be applied there will be two options: one `fw-in`, which is applied to traffic arriving at the bridge from the device or interface in question, and, correspondingly, `fw-out` for traffic leaving the bridge (e.g. down a trunk, onto an Econet, into a virtual server).

# Defining a firewall chain

Each firewall chain has (i) a name, (ii) optionally a default outcome (accept or reject) and (iii) a set of ordered rules. Firewall chains are defined under the `firewall-chains` key at the top level of the JSON configuration:

```
{
  ... rest of configuration ...
  "firewall-chians": [
    {
      "name":"MyFirstChain",
      "accept":true,
      "entries": [
        {
           ... first entry ...
        },
        {
           ... second entry ...
        },
        ... rest of entries ...
      ]
  ],
  ... rest of configuration ...
}
```

As can be seen, the `firewall-chains` key is an array of objects, each of which represents a chain. Within each such chain object, there are some parameters such as a name, and the default outcome (`accept` key) - which itself defaults to `true` (for acceptance of traffic), and a list of rules under the `entries` key. The `entries` key is an array of firewall rules, the ordering of which is significant: they are compared with traffic in the order specified.

The keys which can be specified for each chain object are as follows:

| Key | Type | Description | Default | Example |
| :-- | :--  | :--         | :--     | :--     |
| `name` | String | Name of the firewall chain. Spaces are not permitted. Mandatory. | (None) | `"name":"AUN_IN"` |
| `accept` | Boolean | Default outcome of the chain - `true` means accept, `false` means reject | `true` | `"acecept":false` |
| `entries` | Array | Array of firewall rule entry objects | (None) | See below |

The firewall rule entry objects each match on a set of parameters which are defined by keys within each such object, and will accept or reject traffic based on the `accept` key within those rule objects. Where a key is not specified in the firewall rule entry object, the bridge does not match on it - in other words the rule will match on any value for the given key. 

Where network numbers are specified, they are ** before - CR to check ** translation on trunks, or pooling on trunks or Econet, except for the bridge-wide firewall, which is ** after ** such translation/pooling.

The keys are as follows:

| Key | Type | Description | Default | Example |
| :-- | :--  | :--         | :--     | :--     |
| `accept` | Boolean | Whether to accept or reject the traffic | `true` | `"accept":false` |
| `source-net` | Integer | Source network number of the traffic. | Any | `"source-net":3` |
| `source-stn` | Integer | Source station number of the traffic. | Any | `"source-stn":5` |
| `destination-net` | Integer | Destination network number of the traffic. | Any | `"destination-net":6` |
| `destination-stn` | Integer | Destination station number of the traffic. | Any | `"destination-stn":254` |
| `immediate` | String | Match particular immediate operation (but only if the port number in the traffic is &00). String must be one of `PEEK`, `POKE`, `JSR`, `USERPROC`, `OSPROC`, `HALT`, `CONTINUE`, `MACHINEPEEK`, or `GETREGISTERS` | Does not match | `"immediate":"JSR"` |
| `log` | Boolean | If `true`, will log matches in the debug log | `false` | `"log":true` |
| `port` | Integer | Destination port number of Econet traffic. **Note**: this must be specified in _decimal_ even though Econet port numbers are commonly specified in hexadecimal. For example, to specify the firewall port (`&99`), use 153. | Any | `"port":153` |
| `osproc` | String | Match on a particular OS Procedure call. Must be one of `NOTIFY`, `REMOTE`, `VIEW`, `FATAL`, `REMOTECHAR` | Does not match | `"osproc":"REMOTE"` |
| `server-type` | String | Match a particular server type in a FindServer request to port `&B0`. Only matches on port `&B0` traffic. | Does not match | `"server-type":"TELETEXT"` |
| `subchain` | String | Name of subchain to evaluate when traffic matches this rule entry. | (None) | `"subchain":"MySubChain"` |

## Example of a firewall chain

The configuration fragment below defines a firewall chain which prevents stations on network 3 from accessing a fileserver at 1.254, except for station 3.2.

# Applying a firewall chain to a device
