* Possible implementation of a more threaded fileserver. v2.2 has one thread per server (in contrast to v2.1's one-thread-for-all-servers model), though this does not seem to be causing any particular performance issue.
* More work on trunk loop detection
* Remove as many memcpy()s from the kernel module as possible
* Implement the multiple-pools-per-trunk/econet facility, which has been provided for in the JSON configuration but not implemented (only the first pool is actually configured).
* Implement pipe firewalls

Beyond that, I've run out of ideas. Suggestions welcome.

Separately, work is underway on a SPI & Raspberry Pi Pico-based hardware HAT which should enable up to 8 Econet interfaces on a single bridge. That will likely appear in a separate repository as a hardware driver.