# Pi Econet "Bridge" **

This documentation pertains to **v2.2** and subsequent releases **only**. Please refer to the docs/ directory inside the repository for v2.1 and earlier. **NB:** This is very much a work in progress and may contain errors. Constructive feedback, and useful suggestions for the FAQ are welcome!

Some important thank-yous:

* @GazzaD on StarDot - thank you for the start your Arduino FS gave me in developing the PiFS
* @KenLowe - thank you for the faith you showed in this, and your ongoing commitment with the HATs
* @friesian7, @philpem, @markusher - thank you for your support in testing all this over a considerable period
* @philpem - likewise, but especially your help (and that of your AI!) with `module-fast`

## Introduction

The Pi Econet Bridge was originally conceived as a means of "bridging" AUN clients such as BeebEm to real Acorn machines connected on a wired Econet, such as BBC B and Master 128-series computers. Since its original conception its functionality has increased significantly. It now:

* Provides a bridge such as that described above
* Allows two or more Pi Econet Bridges to be 'trunked' together and exchange network information to provide a wide-area communication path.
* Provides file, print, IP gateway and teletext services to client machines, both local (Econet, AUN) and further afield over trunks
* Fileserver functionality optionally implements much (but not all) of the extended MDFS functionality, including virtual tape backups.
* Allows firewalling of undesirable traffic
* Allows control over the Bridge's functionality using the `*FAST` utility (part of the MDFS library suit) including:
  * Changing file server parameters such as filename length, `*INFO` functionality and others
  * Shutting down the bridge computer itself
* Allow access to SSH, cleartext TCP and Serial connections using the `*FAST` utility, including viewdata mode (providing you have the *FASTV variant of the utility) to allow access from BBCs to remote Viewdata systems such as Phoenix, Telstar and the like.
* Responds to Econet `FINDSERVER` requests where appropriate
* Provides an "extended AUN" gateway which allows AUN clients with appropriate client software built in (presently just BeebEm's pre-release version) to (i) locate and (ii) use the bridge as a gateway to any unknown address, thus saving configuration
* Enables configuration of the provision of an Econet clock onto Econets where a suitable HAT is in use
* Provides fileserver / bridge status information over with *VIEW
* Interoperates with Acorn/SJ Research original bridges over Econet to exchange network information
* Provides network address translation over trunk interfaces in case of overlapping network numbers
* Provides 'Pool NAT' (many to one) network address translation whereby several networks on one end of a trunk can have all their stations dynamically hidden behind a far smaller number of net/station pairs in the bridge when they send traffic, thus saving on address space and permitting many users to have overlapping network numbers whilst still being able to communicate with each other. This includes static mappings where desired.
* Trunks can be UDP or TCP (SSL encrypted), and can have an undefined remote endpoint (at one end only!) to allow trunks to be established from bridges with dynamic addresses


## Pi hardware & OS compatibility

With current Econet HAT designs, **the Pi 5 is not compatible**. Please do not attempt to try, you will be disappointed. A new hardware variant is in design to alleviate this restriction, but it will be some time before it is available.

Version 1 Econet HATs should be used only on Pi 4-class machines for timing reasons.

Version 2 (and later) Econet HATs should work acceptably on Pi 3, Pi Zero 2 and Pi 4 class machines, though you may get the odd network issue on Zero 2 or 3 that you are unlikely to see on a 4. Theoretically they should also be fine on original Pi Zero (i.e. not Pi Zero _2_) machines, but they may well not and are for that reason unsupported in that environment.

The more RAM the better. That said I have a headless bridge running in a cloud virtual system which seems to run quite happily in 512Mb RAM.

If you are not using an Econet HAT, any mainstream machine on which you can compile the software should be fine - including x86/x64 type architectures as well as ARM, including Pi 5. (There are some "headless" bridges running in cloud-provider environments, for example.). Nobody has so far tried less common hardware such as SPARC(R) or z/Series(R) so far as I know.

As far as OS compatibility is concerned, anything Linux (whether 32- or 64-bit) should be fine. The development bridge still runs 5.10.103 deliberately to make sure the system works on old releases; other boxes at PiBridge-Towers run a mix of 32 and 64 bit (Linux 6.x kernel) on Pi3 and Pi4 architectures, just to make sure.

## Release notes
* [v2.2 - This version](https://github.com/cr12925/PiEconetBridge/wiki/Release-notes-%E2%80%90-v2.2)
* [v2.1 - Previous version](https://github.com/cr12925/PiEconetBridge/wiki/Release-notes-%E2%80%90-v2.1-(previous-version))

## Installation
* [Preparing the Raspberry Pi - Software](https://github.com/cr12925/PiEconetBridge/wiki/Preparing-the-Raspberry-Pi-%E2%80%90-Software)
* Building & installing the software
  * [HAT driver (if you want to use a HAT)](https://github.com/cr12925/PiEconetBridge/wiki/Building-and-installing-the-hardware-driver)
  * [User space utilities](https://github.com/cr12925/PiEconetBridge/wiki/Building-and-installing-the-user-space-utilities)
* [Installing the HAT, setting the clock and dealing with termination](https://github.com/cr12925/PiEconetBridge/wiki/Setting-the-Econet-clock;-Termination-issues)
* [Sample configurations](https://github.com/cr12925/PiEconetBridge/wiki/Sample-configurations)
* [Econet library utilities](https://github.com/cr12925/PiEconetBridge/wiki/Econet-Library-Utilities)
* [Migrating from v2.X configuration to v2.2 JSON](https://github.com/cr12925/PiEconetBridge/wiki/Migrating-from-v2.X-configuration-to-v2.2-JSON)

## Configuration
* [JSON configuration file format](https://github.com/cr12925/PiEconetBridge/wiki/JSON-file-format)
* [Global parameters - JSON `general` section](https://github.com/cr12925/PiEconetBridge/wiki/Global-parameters-%E2%80%90-JSON-general-section)
* [Econet devices - JSON `econets` section](https://github.com/cr12925/PiEconetBridge/wiki/Econet-devices-%E2%80%90-JSON-econets-section)
* [Virtual devices - JSON `virtuals` section](https://github.com/cr12925/PiEconetBridge/wiki/Virtual-networks)
* [Trunk connections - JSON `trunks` section](https://github.com/cr12925/PiEconetBridge/wiki/Trunk-connections-%E2%80%90-JSON-trunks-section)
  * [UDP transport](https://github.com/cr12925/PiEconetBridge/wiki/Trunk-connections-%E2%80%90-JSON-trunks-section#configuring-a-plain-text-udp-trunk)
  * [TCP transport - multitrunks](https://github.com/cr12925/PiEconetBridge/wiki/Trunk-connections-%E2%80%90-JSON-trunks-section#configuring-a-multitrunk---to-do)
  * [Network address translation](https://github.com/cr12925/PiEconetBridge/wiki/Trunk-connections-%E2%80%90-JSON-trunks-section#trunk-nat)
* [AUN clients and exposures](https://github.com/cr12925/PiEconetBridge/wiki/AUN-clients-and-exposures)
  * [Clients - JSON `aun` section](https://github.com/cr12925/PiEconetBridge/wiki/AUN-clients-and-exposures#defining-aun-stations)
  * [Exposing Econet/other devices to AUN clients - JSON `exposures` section](https://github.com/cr12925/PiEconetBridge/wiki/AUN-clients-and-exposures#configuring-aun-exposures)
  * [The AUN-extended gateway - JSON `aun-gateway` setting in `general`](https://github.com/cr12925/PiEconetBridge/wiki/The-AUN%E2%80%90extended-gateway)
* [Emulated servers - JSON `diverts` section within `econets` and `virtuals`](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals)
  * [File server](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals#configuring-a-fileserver)
    * [Configuration - JSON `fileserver-path` option within a `diverts` `station` section](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals#configuring-a-fileserver)
    * [Built-in commands](https://github.com/cr12925/PiEconetBridge/wiki/File-server-built-in-commands)
    * [File server operations for programmatical use](https://github.com/cr12925/PiEconetBridge/wiki/File-server-operations-for-programmatical-use)
  * [Print server - JSON `printers` section within a `diverts` `station` section](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals#configuring-a-print-server)
  * [IP Gateway - JSON `ipservers` section within a `diverts` `station` section](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals#configuring-an-ip-gateway-server)
  * [Teletext server - JSON `teletext-dir` option within a `diverts` `station` section](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals#configuring-a-teletext-server)
  * [Enabling `*FAST` functionality - JSON `fast-menu` option within a `diverts` `station` section](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals#enabling-a-fast-server-on-a-virtual-station)
* [Pipe connections - JSON `pipe-path` option within a `diverts` `station` section](https://github.com/cr12925/PiEconetBridge/wiki/Pipe-connections-%E2%80%90-JSON-pipe%E2%80%90path-option-within-a-diverts-station-section)
* [Pools - JSON `pools` section](https://github.com/cr12925/PiEconetBridge/wiki/Pools-%E2%80%90-JSON-pools-section)
* [Sample configuration files](https://github.com/cr12925/PiEconetBridge/wiki/Sample-configurations)
## [File server backups](https://github.com/cr12925/PiEconetBridge/wiki/Fileserver-backups)
## [Firewall chains & their application - JSON `firewall-chains` section](https://github.com/cr12925/PiEconetBridge/wiki/Firewall-chains-&-their-application-%E2%80%90-JSON-firewall%E2%80%90chains-section)
## [The *FAST server and its menu options - JSON `fast-menu` section](https://github.com/cr12925/PiEconetBridge/wiki/The-*FAST-server-and-its-menu-options-%E2%80%90-JSON-fast%E2%80%90menu-section)
## [Technical detail on how it works under the hood](https://github.com/cr12925/PiEconetBridge/wiki/How-it-works-under-the-hood)
## [Debug flags](https://github.com/cr12925/PiEconetBridge/wiki/Debug-flags)
## [System tunables](https://github.com/cr12925/PiEconetBridge/wiki/Global-parameters-%E2%80%90-JSON-general-section)
## [Frequently asked questions](https://github.com/cr12925/PiEconetBridge/wiki/Frequently-Asked-Questions)
## [Server module extensions](https://github.com/cr12925/PiEconetBridge/wiki/Extension-Modules)
## [Machine types](https://github.com/cr12925/PiEconetBridge/wiki/Machine-types)
## [Roadmap to v2.3](https://github.com/cr12925/PiEconetBridge/wiki/Roadmap-to-version-2.3)

** See [here](https://github.com/cr12925/PiEconetBridge/wiki/Frequently-Asked-Questions#why-did-you-put-quotation-marks-round-bridge-on-the-front-page-of-the-wiki).