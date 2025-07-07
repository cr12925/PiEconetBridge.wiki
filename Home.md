# Pi Econet Bridge

This documentation pertains to **v2.2** and subsequent releases **only**. Please refer to the docs/ directory inside the repository for v2.1 and earlier. **This is presently a placeholder whilst I learn about GitHub Wikis. Use the documentation in your repository's `docs/` directory for now.**

## Pi hardware & OS compatibility

With current Econet HAT designs, **the Pi 5 is not compatible**. Please do not attempt to try, you will be disappointed. A new hardware variant is in design to alleviate this restriction, but it will be some time before it is available.

Version 1 Econet HATs should be used only on Pi 4-class machines for timing reasons.

Version 2 (and later) Econet HATs should work acceptably on Pi 3, Pi Zero 2 and Pi 4 class machines. Theoretically they should also be fine on original Pi Zero (i.e. not Pi Zero _2_) machines, but they may well not and are for that reason unsupported in that environment.

If you are not using an Econet HAT, any mainstream machine on which you can compile the software should be fine - including x86/x64 type architectures as well as ARM, including Pi 5. (There are some "headless" bridges running in cloud-provider environments, for example.). Nobody has so far tried less common hardware such as SPARC(R) or z/Series(R) so far as I know.

As far as OS compatibility is concerned, anything Linux (whether 32- or 64-bit) should be fine. The development bridge still runs 5.10.103 deliberately to make sure the system works on old releases; other boxes at PiBridge-Towers run a mix of 32 and 64 bit (Linux 6.x kernel) on Pi3 and Pi4 architectures, just to make sure.

## Installation
* [Preparing the Raspberry Pi - Software](https://github.com/cr12925/PiEconetBridge/wiki/Preparing-the-Raspberry-Pi-%E2%80%90-Software)
* Building & installing the software
  * [HAT driver (if you want to use a HAT)](https://github.com/cr12925/PiEconetBridge/wiki/Building-and-installing-the-hardware-driver)
  * [User space utilities](https://github.com/cr12925/PiEconetBridge/wiki/Building-and-installing-the-user-space-utilities)
* [Installing the HAT, setting the clock and dealing with termination](https://github.com/cr12925/PiEconetBridge/wiki/Setting-the-Econet-clock;-Termination-issues)
* Sample configurations
* Testing
* [Econet library utilities](https://github.com/cr12925/PiEconetBridge/wiki/Econet-Library-Utilities)
* [Migrating from v2.X configuration to v2.2 JSON](https://github.com/cr12925/PiEconetBridge/wiki/Migrating-from-v2.1-(and-prior)-configuration-to-v2.2-JSON)

## Configuration
* JSON configuration file format
* Global parameters
* Econet devices
* Trunk connections
  * UDP transport
  * TCP transport
  * Network address translation
* AUN clients and exposures
  * Clients
  * Exposing Econet/other devices to AUN clients
  * The AUN-extended gateway
* Emulated servers
  * File server
    * Configuration
    * [Built-in commands](https://github.com/cr12925/PiEconetBridge/wiki/File-server-built-in-commands)
  * Print server
  * IP Gateway
  * Teletext server
  * Enabling *FAST functionality
* Pipe connections
* Pools
## Firewall chains & their application
## Debug flags
## System tunables
## [Frequently asked questions](https://github.com/cr12925/PiEconetBridge/wiki/Frequently-Asked-Questions)



