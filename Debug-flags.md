# Central debug setting

Debugging (indeed any output at all barring fatal errors) is controlled by the command line flag `-z`. You can supply up to `-zzzzz` for more and more debugging. The debut level can also be set in the JSON `general` section with the key `debug-level` and setting it to an integer from 0 to 5, for example:

`"debug-level":3`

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
`"debug-level":2,
"packet-dump":"iO",
"packet-dump-bytes":40, ...`

Secondly