# Introduction

With v2.2, the bridge will vary the 2-byte machine type codes which are returned with MachinePeek calls as follows, instead of always returning `&EEEE`.

# Type codes returned

| Manufacturer | Machine type | Description |
| :--: | :--: | :-- |
| `&EE` | | Raspberry Pi |
| | `&E1` | Unknown |
| | `&EC` | Zero 2W |
| | `&ED` | 5 |
| | `&EE` | 4 |
| | `&EF` | 3 | 
| `&EC` | | Generic |
| | `&EB` | Non-ARM |
| | `&EC` | ARM |