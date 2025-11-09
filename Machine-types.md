# Introduction

With v2.2, the bridge will vary the 2-byte machine type codes which are returned with MachinePeek calls as follows, instead of always returning `&EEEE`.

# Type codes returned

| Manufacturer | Machine type | Description |
| :--: | :--: | :-- |
| `&EE` | | Raspberry Pi |
| | `&E2` | Pi Zero 2W |
| | `&E3` | Unknown Pi |
| | `&ED` | Pi 5 |
| | `&EE` | Pi 4 |
| | `&EF` | Pi 3 | 
| `&EC` | | Generic |
| | `&EB` | Non-ARM |
| | `&EC` | ARM |