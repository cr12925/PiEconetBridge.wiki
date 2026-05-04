# Global parameters

The bridge understands a number of global parameters which are set in a `general` object contained within the main, unnamed, JSON object in the configuration file. E.g.:

```
{
  "general": {
    "wire-max-tx":5,
    "leds-off":true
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
| `immediate-timeout` | Y | Integer (ms) | Maximum time the bridge will hold flag fill on an Econet after receiving an immediate query (2-way) from an Econet station without receiving a reply from a distant station. | 1000 | `"immediate-timeout":1000` |
| `wire-interval` | Y | Integer (ms) | Minimum time interval between Econet transmission attempts in milliseconds | 50 | `"wire-interval":50` |
| `wire-max-not-listening` | Y | Integer | Number of "not listening" results on transmission of an Econet frame (other than broadcast) which are ignored so that the bridge will re-transmit rather than abandoning the packet. This is for the same reasons as `aun-nak-tolerance` above. "Not listening" arises when the 68B54 ADLC detects line idle on conclusion of the transmission of the first frame in a sequence, meaning the receiver is either not present or is not expecting the traffic in question. | 5 | `"wire-max-not-listening":3` |
| `wire-max-tx`   | Y        | Integer         | Maximum number of times the bridge will attempt to transmit a packet on an Econet without success before it is dropped | 15 | `"wire-max-tx":10` |

## Dynamic AUN & the AUN gateway

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `aun-gateway` | | String | String comprising IP address and port number separated by a colon upon which the AUN gateway will be available. See [this](https://github.com/cr12925/PiEconetBridge/wiki/The-AUN%E2%80%90extended-gateway). | (Disabled) | `"aun-gateway":"192.168.1.1:16384"` |
| `dynamic` | | Integer | Econet network number to use for allocation of station numbers for unknown AUN clients that send traffic to the bridge's AUN exposures | (Unset) | `"dynamic":2` |
| `dynamic-autoack` | | Boolean | When true, automatically ACK the DATA packets coming from a dynamic AUN station without waiting for the remote endpoint to do so (or for it to be spoofed off an Econet on successful transmission). This helps emulators like BeebEm to avoid sending multiple retransmissions of a packet when the required ACK does not arrive very quickly, since they are effectively running (A)NFS which will retry transmission very quickly. | `false` | `"dynamic-autoack":true` |
| `dynamic-expiry` | Y | Integer | Number of minutes without traffic to/from a dynamic AUN host before the bridge treats it as having gone away and will mark the Econet address for re-use | 10 | `"dynamic-expiry":10` |
| `dynamic-fw-in` | | String | Firewall chain name of the firewall to apply to traffic arriving from a dynamic AUN device into the bridge | (Unset) | `"dynamic-fw-in":"AUN_IN"` |
| `dynamic-fw-out` | | String | Firewall chain name of the firewall to apply to traffic destined towards a dynamic AUN device from the bridge | (Unset) | `"dynamic-fw-out":"AUN_OUT"` |

## Bridge central firewall

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `fw` | | String | Name of firewall chain to enforce on all packets as they pass through the bridge. The corresponding firewall in v2.1 was bidirection, but this chain is not and must be re-crafted on upgrade from 2.1 to 2.2. | (Disabled) | `"fw":"BRIDGE_FW"` |

## Bridge protocol tuning

These settings relate to the operation of the Acorn bridge protocol over both trunks and Econets.

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `bridge-loop-detect` | Y | Boolean | Enable bridge loop detection. This is experimental and does not work. Please do not attempt to turn it on. | `false` | `"bridge-loop-detect":false |
| `bridge-query-interval` | Y | Integer (ms) | Minimum time between responses to bridge WhatNet queries | 2000 | `"bridge-query-interval":2000` |
| `no-keepalive-debug` | Y | Boolean | Disable packet logging for bridge keepalive packets, which can clog up the output | `false` | `"no-keepalive-debug":true` |
| `no-bridge-announce-debug` | Y | Boolean | Disable bridge announcements / reset debugging output, which can clog up the output | `false` | `"no-bridge-announce-debug":true` |
| `trunk-dead-interval` | Y | Integer (secs) | Interval in seconds without receiving keepalive packets after which the trunk will consider a trunk dead and send a bridge reset packet on all trunks and Econets | 75 | "`trunk-dead-interval":75` |
| `trunk-keepalive-interval` | Y | Integer (secs) | Minimum time between trunk keepalive packets (port `&9C`, ctrl `&D0`) which are used by the bridge to keep any UDP NAT mappings held by routers in place, and to signal that the trunk remains operational. | 30 | `"trunk-keepalive-interval":30` |
| `trunk-loopdetect-id` | | Integer | Large unique integer used to identify a particular bridge in the loop detection system. This does not work. Do not bother setting this. | (Random) | `"trunk-loopdetect-id":1234556789` |
| `trunk-loopdetect-disable` | | Boolean | Disables trunk loop detection. It isn't clear how this interacts with `brigde-loop-detect` because the work is not yet finished. | `true` | `"trunk-loopdetect-disable":false` |
| `trunk-loopdetect-interval` | | Integer | Reserved for future use | 30 |  |
| `trunk-update-qty` | Y | Integer | Number of (identical) bridge update packets to send on UDP trunks. Acorn bridges used to send several updates on an Econet. Sending more than one does little harm. | 2 | `"trunk-update-qty":2` |
| `trunk-reset-qty` | Y | Integer | Number of bridge reset packets to transmit on a trunk. Acorn bridges used to send 2 in case one got lost. The bridge sends only 1 since although UDP is not reliable, packets are unlikely to be lost. | 1 | `"trunk-reset-qty":3` |
| `wire-reset-qty` | Y | Integer | Number of bridge reset packets to transmit on an Econet. Acorn bridges used to send 2 in case one got lost. | 2 | `"wire-reset-qty":3` |
| `wire-update-qty` | Y | Integer | Number of (identical) bridge update packets to send on Econets. Acorn bridges used to send several updates on an Econet. Sending more than one does little harm. | 10 | `"wire-update-qty":10` |

## Pool interface tuning

These settings configure various timeouts used by the bridge in relation to Pool NAT.

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `pool-dead-interval` | Y | Integer (seconds) | Time without traffic after which the bridge will consider a pooled NAT entry stale and will reuse it | 1800 (30m) | `"pool-dead-interval":1800` |
| `pool-reset` | Y | Boolean | Enable/disable sending bridge reset packets on a trunk where all networks at the distant end of that trunk are subject to Pool NAT. (If that is the case, there is little point in sending resets as all it will do is disrupt the distant network.) | `false` | `"pool-reset":false` |

## Bridge hardware LED tuning

These settings relate to the way in which the activity LEDs on a hardware Econet HAT flash, if they are present. If they are not then these settings achieve nothing.

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `flashtime` | Y | Integer (ms) | Time in milliseconds of an LED flash | 100 (0.1s) | `"flashtime":100` |
| `led-blink-on` | Y | Boolean | LEDs blink on, rather than off, to show activity | `false` | `"led-blink-on":true` |
| `leds-off` | Y | Boolean | Disable activity LEDs | `false` | `"leds-off":true |

## Debugging parameters

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `debug-level` | | Integer | Enable debug output (to `stderr` by default) at level 0 .. 5. The command line equivalent of this is `-z` (for level 1) up to `-zzzzz` for level 5. | 0 | `"debug-level":2 |
| `disable-beebem-probe-log` | | Boolean | Disable logging of BeebEm address probe packets if packet logging is on | `false` | `"disable-beebem-probe-log":true` |
| `disable-fw-debug` | Y | Boolean | Turn off all firewall accept/reject output in debug | `false` | `"disable-fw-debug":true` |
| `kernel-extralogs` | | Boolean | Turn on extra kernel debugging to dmesg | `false` | `"kernel-extralogs":true` |
| `malloc-debug` | Y | Boolean | Turn on extra debugging output at level 2 for calls to `malloc()` and `free()` | `false` | `"malloc-debug":true"` |
| `normalize-debug` | Y | Boolean | Turn on (very significant) debug output which details the operation of the "normalizer" which turns Acorn filenames (including wildcards) into lists of files including the underlying filesystem filenames | `false` | `"normalize-debug":false` |
| `packet-dump` | | String | Sets which phases of packet transmission cause a packet dump to debug: `I` first input phase on receipt from a device, `i` second input phase (e.g. after NAT), `o` first output phase (e.g. before NAT) and `O` second output phase (e.g. after NAT). The command line equivalent is, for example `-p iO` | (empty) | `"packet-dump":"iO"` |
| `packet-dump-bytes` | | Integer | Number of data bytes to dump when packets passing through the bridge are output to debug - see `packet-dump` | 0 | `"packet-dump-bytes":40` |

## Miscellaneous tuning parameters

| Parameter key | Cmd line | Paramneter type | Description        | Default | Example |
| :---          | :---:    | :---            | :---               | ---:    | :---    |
| `disable-7bitbodge` | Y | Boolean | Turn off the 7-bit date bodge in all fileservers within the bridge. This disables the ability to use extra bits to hold year information so as to handle a greater number of years | `"disable-7bitbodge":true` |
| `disable-econet` | Y | Boolean | Disable hardware Econet interfaces | `"disable-econet":true` |
| `enable-syst-fast` | Y | Boolean | Tells all fileservers to enable the "bridge" privilege on user 0, typically SYST. Only required once. | `false` | `"enable-syst-fast":true` |
| `fs-stats-port` | Y | Integer | TCP Port number for fileserver statistics output, which - on connection - lists all local fileservers inside the bridge, open files, logged in users and their CWD, URD and LIB directories. The default port number is the model number of an IBM mainframe at the author's old University; it was called Phoenix, after which the author's viewdata system is named. | 6084 | `"fs-stats-port":6084` |
| `max-sockets` | Y | Integer | Maximum number of sockets capable of being opened by the bridge process. The default is set by the host operating system. Where many trunks or exposures are required, this may need to be increased. | Determined by local OS | `"max-sockets":8192` |
| `stats-port` | Y | Integer | TCP Port number for bridge statistics output, which - on connection - lists known networks, virtual hosts and trunks, together with traffic statistics. The default port is named after the CPU in the author's first computer, a Dragon 32 | 6809 | `"stats-port":6809` |