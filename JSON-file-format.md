# Introduction

The purpose of this page is not to reinvent the wheel and provide a detailed specification for JSON format. It is to provide enough information to allow a user to understand the Pi Econet Bridge configuration file in vv2.2 onwards, which by default is stored in `/etc/econet-gpio/econet-hpbridge.json`.

# The basic format

The configuration file is a single large JSON "object". A JSON object is a collection of keys, each separated by a comma `,`, all of which is surrounded by curly braces `{}`.

A key can be one of several things:

| Type | Format |
| :---: | :--- |
| String | `"keyname":"value"` |
| Integer | `"keyname":123` |
| Boolean | `"keyname":true` or `"keyname":false` |
| Object | `"keyname": { (keys) }` |
| Array | `"keyname": [ ... ]` |

In an array, certainly for the bridge at least, all the types must be the same. For _most_ purposes in the bridge configuration, an array will be an array of _objects_, e.g.

`"econets": [ { "device":"\/dev\/econet-gpio", ... }, { ... } ]`

# Common pitfalls

Common pitfalls when manually editing JSON include

* Forgetting a comma between successive keys
* Putting a comma after the last key in an object or array
* Forgetting that an array of objects needs curly braces round each object
* Forgetting the closing curly brace on an object, or the closing square bracket on an array

If your JSON configuration file is not proper JSON, the bridge can't read it. The reading of the file is done by a standard library which doesn't tell the bridge much about where the problem is (though it might do in future). So care is required.

# A blank `econet-hpbridge.json` file

Such a file would look like this:

```json
{
  "general": {
  },
  "econets": [
    { ... },
  ],
  "virtuals": [
    { ... },
    { ... },
    { ... }
  ],
  "trunks": [ 
    { ... }
  ], 
  "multitrunks": [
    { ... }
  ],
  "pools": [
    { ... }
  ],
  "aun": [
    { ... },
  ],
  "exposures": [
    { ... }
  ],
  "firewall-chains": [
    { ... },
  ],
  "fast-menu": [
    { ... },
  ]
}
```

As you can see:
* The `general` section is a single object with a number of keys surrounded by `{}`, _but_
* All the other sections are _arrays_ (surrounded by `[]`) of objects (surrounded by `{}` within the `[]`).
* As above, it is worth noting that between each of these major sections there is a `,`, which is a necessary part of the file. But there is _no_ `,` after the last array.
* Likewise, in the `virtuals` section there are three objects in the array. There are commas `,` _between_ them but not after the _last one_.

So care is needed to get the format right.

For the details of the keys which can be used in each section, please have a look at the various pages (off the Wiki home page) which explain how to make use of the various features in the bridge.

It does not matter what order you put entries in this file, with the exception of the `firewall-chains` section, where ordering is important in any given chain because the bridge will check the entries _in order_ for a match. This is also one of the reasons for the move to JSON, because the old format configuration file could be ordering-sensitive and it was not always obvious why something did not work.

The `{ ... }` are not real JSON - they are to indicate that the array contains objects. If you put that series of characters in a real configuration file it won't work.

# Comments

JSON format does not include comments. However, the bridge will ignore keys it does not recognize. So if you wish to include a text comment, you can include an unrecognized key with a string value for your comment, e.g.:

`"comment":"I put this here to test it"`

Equally, if you have a key which you want to temporarily disable without deleting it, just put one or more underscores `_` on the front of the key name, e.g.:

`"__packet-dump":"iO"`

will leave your packet dump option there for you to restore, but when the bridge reads the configuration file it will not implement it because the key name will be unrecognized.

# Web interface

The real purpose of the JSON configuration file is to enable the development of a web configuration interface. This is underway, but has not yet been (anywhere near!) finished. So hopefully this will become simpler for the more feint-hearted in the fullness of time.
