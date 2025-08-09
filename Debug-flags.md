# Central debug setting

Debugging (indeed any output at all barring fatal errors) is controlled by the command line flag `-z`. You can supply up to `-zzzzz` for more and more debugging. The debut level can also be set in the JSON `general` section with the key `debug-level` and setting it to an integer from 0 to 5, for example:

`"debug-level":3`

# What the developers will want if you think you have a problem

A good start is to provide:

(i) The debug output from the bridge with the following command line flags (or the equivalent in your JSON): `-zz -piO -n40`
(ii) Any part of your dmesg log which pertains to `econet-gpio` that happened at the same time
(iii) A description of what you were doing and what appeared to go wrong.

# Packet dumps

There are two parameters to consider here, though neither is of any use without debugging turned on to some level (see above):

* First, `-p` (or `packet-dump` in the `general` section of the JSON configuration), which sets the packet phases you want to see (though not all apply to all devices):
  * `I` network-translated input to device
  * `i` untranslated input to device
  * `o` untranslated output to device
  * `O` network-translated output to device
* Second, `-n` (or `packet-dump-bytes` in the `general` section of the JSON configuration), which sets the number of data bytes from the packet to dump.

For example, a common packet dump setting might be to see input and output with 40 databytes:

`econet-hpbridge -zz -piO -n40`

or, in JSON configuration:
`"debug-level":2,`

`"packet-dump":"iO",`

`"packet-dump-bytes":40, ...`

# Tuning firewall debug output

The firewall implementation can generate a lot of output. You can turn it off as follows:

* Command line option: `--disable-fw-debug`
* JSON (key in `general`): `"disable-fw-debug":true`

# Runing bridge announcement debug output

Similarly, bridge announcements (resets, updates, keepalives) can generate a lot of output which is unnecessary if all is working well in those regards.

There are two command line parameters and identically named JSON keys, but for the `--`, (in the `general` section) as follows:

* `no-bridge-announce-debug` - turns off bridge reset / update packet debugging
* `no-keepalive-debug` - turns off bridge keepalive packet debugging

# Disabling BeebEm address ping logging

BeebEm's current dev version uses AUN packet type `&FF` to tell other BeebEms about local Econet addressing. These are caught by the bridge and logged as such. To disable the logging if it is not required, include `"disable-beebem-probe-log":true` in the `general` section of your JSON configuration. There is no command line equivalent.