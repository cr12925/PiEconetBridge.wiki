* Possible implementation of a more threaded fileserver. v2.2 has one thread per server (in contrast to v2.1's one-thread-for-all-servers model), though this does not seem to be causing any particular performance issue.
* More work on trunk loop detection
* Implement (switchable) 2-byte transfer mode for the 68B54 ADLC for the present generation of HATs
* Remove as many memcpy()s from the kernel module as possible

Beyond that, I've run out of ideas for userspace. Suggestions welcome.

Separately, work is underway on a SPI & Raspberry Pi Pico-based hardware HAT which should enable up to 8 Econet interfaces on a single bridge.