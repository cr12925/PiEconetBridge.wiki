# Introduction

Virtual networks have no physical existence, unlike - say - an Econet with real BBC stations. Their function is to create an Econet network number which accessible and announced to the wider network so that virtual servers (including pipe connections) can be created within it.

# JSON syntax

The `virtuals` key in the top level object of the JSON configuration file is an array of network objects, each of which represents a virtual network number.

For example, to create virtual networks 2, 3 and 4, the following configuration fragment could be used:

```
{
 ...,
 "virtuals": [
    {
      "net":2,
      "diverts": [ 
         ...
      ]
    },
    {
      "net":3,
      "diverts": [ 
         ...
      ]
    },
    {
      "net":4,
      "diverts": [ 
         ...
      ]
    }
  ],
  ...
}
```

Virtual networks do nothing of utility without creating virtual servers within them, which can be done by populating the `diverts` key, as documented [here](https://github.com/cr12925/PiEconetBridge/wiki/Emulated-servers-%E2%80%90-JSON-diverts-section-within-econets-and-virtuals).

# Firewalling

It is not possible to apply firewalls to a whole virtual network. They must be applied to individual station objects.