# Global parameters

The bridge understands a number of global parameters which are set in a `general` object contained within the main, unnamed, JSON object in the configuration file.

```
{
  "general": {
    "key":value,
    ...
  },
  "ecoents": [ 
  ...
  ] (etc.)
}
```

Note that whilst most, probably _all_ other keys in the top level JSON configuration (e.g. `econets`, `virtuals`, etc.) are _arrays_ (`[ ... ]`) the `general` section is (i) a singular key (`general` *not* `generals`), and (ii) is an object (`{ ... }`) and *not* an array (`[ ... ]`).

# The parameters

Below is a table which sets out the parameters, the type of each, and an example. Where indicated with `*` the parameter is also available as a long command line option (`--xxx <parameter>`). Where specified both on the command line _and_ in the JSON configuration file, the command line will take precedence.

The parameters are grouped here by functionality, but there is no particular ordering on either the command line or in the JSON file.

## Packet transmission intervals, maximum transmission attempts etc.

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `aun-interval`  | Y        | Integer (ms)    | Minimum time interval between AUN transmission attempts in milliseconds | 1000 (1s) | `"aun-interval":1000` |
| `aun-max-tx`    | Y        | Integer         | Maximum number of AUN packet transmissions without a reply (except for Broadcasts) before it is dropped | 5 | `"aun-max-tx":5` |
| `aun-nak-tolerance` | Y | Integer | Maximum number of NAKs received in response to an AUN DATA packet before the bridge accepts NAK as the real answer. This exists because there are some AUN implementations which do not open receive blocks prior to making a request and thus a first or second reply DATA packet sent to such systems sometimes results in NAK when it should not. This allows the bridge to ignore some number of NAKs and retransmit anyway | 2 | `"aun-nak-toleranve":2` |
| `wire-interval` | Y | Integer (ms) | Minimum time interval between Econet transmission attempts in milliseconds | 50 | `"wire-interval":50` |
| `wire-max-tx`   | Y        | Integer         | Maximum number of times the bridge will attempt to transmit a packet on an Econet without success before it is dropped | 10 | `"wire-max-tx":10` |

## Dynamic AUN

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `dynamic-expiry` | Y | Integer | Number of minutes without traffic to/from a dynamic AUN host before the bridge treats it as having gone away and will mark the Econet address for re-use | 10 | `"dynamic-expiry":10` |

## Bridge protocol tuning

These settings relate to the operation of the Acorn bridge protocol over both trunks and Econets.

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `trunk-dead-interval` | Y | Integer (secs) | Interval in seconds without receiving keepalive packets after which the trunk will consider a trunk dead and send a bridge reset packet on all trunks and Econets | 75 | "`trunk-dead-interval":75` |
| `trunk-keepalive-interval` | Y | Integer (secs) | Minimum time between trunk keepalive packets (port `&9C`, ctrl `&D0`) which are used by the bridge to keep any UDP NAT mappings held by routers in place, and to signal that the trunk remains operational. | 30 | `"trunk-keepalive-interval":30` |

## Bridge hardware LED tuning

These settings relate to the way in which the activity LEDs on a hardware Econet HAT flash, if they are present. If they are not then these settings achieve nothing.

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `flashtime` | Y | Integer (ms) | Time in milliseconds of an LED flash | 100 (0.1s) | `"flashtime":100` |
| `led-blink-on` | Y | Boolean | LEDs blink on, rather than off, to show activity | `false` | `"led-blink-on":true` |
| `leds-off` | Y | Boolean | Disable activity LEDs | `false` | `"leds-off":true |


## Miscellaneous tuning parameters

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `disable-7bitbodge` | Y | Boolean | Turn off the 7-bit date bodge in all fileservers within the bridge. This disables the ability to use extra bits to hold year information so as to handle a greater number of years | `"disable-7bitbodge":true` |
| `malloc-debug` | Y | Boolean | Turn on extra debugging output at level 2 for calls to `malloc()` and `free()` | `false` | `"malloc-debug":true"` |
| `max-sockets` | Y | Integer | Maximum number of sockets capable of being opened by the bridge process. The default is set by the host operating system. Where many trunks or exposures are required, this may need to be increased. | Determined by local OS | `"max-sockets":8192` |
| `normalize-debug` | Y | Boolean | Turn on (very significant) debug output which details the operation of the "normalizer" which turns Acorn filenames (including wildcards) into lists of files including the underlying filesystem filenames | `false` | `"normalize-debug":false` |
| `stats-port` | Y | Integer | TCP Port number for bridge statistics output, which - on connection - lists known networks, virtual hosts and trunks, together with traffic statistics. The default port is named after the CPU in the author's first computer, a Dragon 32 | 6809 | `"stats-port":6809` |