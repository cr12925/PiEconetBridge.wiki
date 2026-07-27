# Introduction

These settings are used to configure hardware Econet adapters attached to the bridge. At the time of writing, only one adapter can be attached - in the form of a hardware HAT. However, the configuration in JSON (and indeed in the old v2.1 configuration format) supports more than a single adapter for future expansion. Work is underway in that regard to create a set of boards which may support up to 8 adapters per host, and which should be capable of being used on platforms other than the Raspberry Pi. They are also intended to work on a Pi 5, which is presently not supported.

If you have other HP Bridges, or Acorn or SJ Research bridges on your Econet, the HP Bridge will automatically "talk" bridge protocol to them and exchange network routine information.

# Where to put these configuration items

These configuration items are clustered in one object `{ }` per hardware device (currently only one permitted) inside the `econets` array at the top level of the JSON configuration. For example:

```
{
  "general": { ... },
  "econets": [
    {
      "device":"/dev/econet-gpio",
      "net-clock":"5.0/1.0",
      "net":1
    }
  ],
  ...
}
```

# The settings

| Key name | Type | Description | Default | Example |
| :---     | :--- | :---        | :---    | :---    |
| `device` | String | Device name within `/dev` for the Econet device to which this object refers | (Unset) | `"device":"\/dev\/econet-gpio" |
| `diverts` | Array | Array of emulated stations within the network number of this interface. See the documentation on diverted stations. | (Unset) | `"diverts":[ { ... }, { ... } ]` |
| `fw-in` | String | Firewall chain name to apply on traffic arriving into the bridge off the Econet | (Unset) | `"fw-in":"ECONET_IN"` |
| `fw-out` | String | Firewall chain name to apply on traffic departing the bridge to the Econet | (Unset) | `"fw-out":"ECONET_OUT"` |
| `group-name` | String | Loop detection interface disabling group name. Reserved for future use. | (Unset) | `"group-name":"Net1"` |
| `group-priority` | Integer | Priority within an interface group. Reserved for future use. | (Unset) | `"group-priority":100` |
| `net-clock` | String | String formatted "p.nn/m.nn" for period and mark in microseconds and fractions thereof which represents the network clock pattern to configure on the interface. Not all hardware supports the production of a clock for the Econet, or if it does then it may be disabled by a hardware switch. Please consult the documentation for your hardware. The bridge supports granularity of 0.25, so (for example) 14.25 is valid, but 14.40 is not. When configured, the clock speed for an interface is available to System privileged users on local emulated fileservers by reading the special file `%CLOCK` | (Unset - No clock produced) | `"net-clock":"5.0/1.0"` |
| `pool-all` | String | Name of address pool to use for all traffic arriving into the bridge from this Econet - See documentation for pools. Note, there is no means by which the pool can be applied for traffic which does not come to the bridge - e.g. traffic which stays within the Econet itself, or arrives over (say) a local Acorn bridge and terminates on the local Econet. For the pool to be applied, the traffic must actually be processed by the Pi Econet Bridge. | `"pool-all":"MYPOOL"` |
| `pool-assignment` | Array | Array of objects containing a key `"pool-name"` and an array `"nets"` for networks to which that pool is to be applied, although only the first pool is actually activated at present. See documentation for pools. | See elsewhere |
| `resilience` | Boolean | Whether to enable resilience mode. This is not finished yet. Do not enable this setting | `false` | `"resilience":false` |
| `state-update` | Integer | Frequency in seconds between debug output with AUN state, chip state and current packet data pointer (experimental; for debugging module-fast) | 0 (disabled) | `"state-update":5` |
| `two-byte-mode` | Boolean | Whether to enable two byte transfers to/from the ADLC. This is very experimental, but may improve performance on slower hardware | `false` | `"two-byte-mode":true` |

# Firewalling

If you have configured a firewall chain (see elsewhere in the Wiki), you can apply a firewall to traffic coming from or going to the Econet interface as follows:

| Key name | Type | Description | Default | Example |
| :---     | :--- | :---        | :---    | :---    |
| `fw-in` | String | Firewall chain to apply to traffic arriving _from_ the Econet _into_ the bridge | (Unset) | `"fw-in":"ECONET_IN"`|
| `fw-out` | String | Firewall chain to apply to traffic goint _to_ the Econet _from_ the bridge | (Unset) | `"fw-out":"ECONET_OUT"`|