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
| `wire-interval` | Y | Integer (ms) | Minimum time interval between Econet transmission attempts in milliseconds | 50 | `"wire-interval":50` |
| `wire-max-tx`   | Y        | Integer         | Maximum number of times the bridge will attempt to transmit a packet on an Econet without success before it is dropped | 10 | `"wire-max-tx":10` |