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