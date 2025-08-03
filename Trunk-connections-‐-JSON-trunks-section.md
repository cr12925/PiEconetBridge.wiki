# Introduction

This page describes how to link two or more Pi Econet Bridges together over the Internet using 'trunks'. At its core, a trunk is a logical connection between two bridges over which they can exchange Econet traffic, and announce to each other which network numbers they have in their routine tables. That exchange uses the same bridge protocol as is used by Acorn and SJ research bridges. Instead of being executed over Econet (or, for example X.25 or leased lines), it is executed over the Internet. Whilst the core protocol remains the same, there are some extensions to cope with network address translation and dynamic IP addresses.

# Background

To understand why the configuration is framed the way it is, it is perhaps helpful to explain the history of trunks on the Pi Econet Bridge. In chronological order, that is as follows:

* First, a system was devised to transmit extended AUN frames (i.e. with 4 addressing bytes appended to the start) between two machines using UDP datagrams. The end point addresses and ports were fixed, and the bridges used the sender's addressing and port information as a means of identifying which bridge traffic had originated from. Traffic was sent in clear text. Since UDP is connectionless, bridges using these cleartext trunks will send out bridge reset and update packets even if they have received nothing from the remote counterpart. When a bridge comes into service, it sends bridge resets on all Econet and trunk interfaces, thus triggering a round of network number synchronization across the whole network.
* Since users often used the same network number for their local Econet (typically 1!), Econet network address translation was introduced in order to allow sites with overlapping network numbers to communicate. Thus two sites with network 1 could configure their bridges so that an announcement of network 1 from the distant site would be translated to (say) 2, and communication with their corresponding opposing site would use the translated network number to avoid conflict with the local network.
* Since some users had ISPs which provided them with a single dynamic IP address, the trunk implementation was expanded to cope with a dynamic remote end point (obviously only at one end!). Since this prevented identification of the bridge sourcing the traffic, encryption using the OpenSSL library was introduced primarily as a means of identification. The receiving bridge attempts to decrypt traffic with all plausible known keys, and when it finds one that successfully decrypts the traffic it will match that source to the dynamic endpoint whose key decrypts traffic successfully. That also provides a form of protection for the traffic. Keys are shared, not public. Where the remote end of a UDP trunk is dynamic, the server will not attempt to initiate connections to it for obvious reasons, but will instead simply wait for inbound traffic before the trunk is considered live.
* Keepalive packets (using ctrl byte `&D0` in the port `&9C` bridge protocol) were introduced to keep the NAT mapping typically introduced by IPv4 internet routers alive.
* The final change was the introduction of "multitrunks". They key feature of a multitrunk is a TCP listener on the bridge, on a given port number. The port can receive more than one connection at once and thus connect to more than one remote bridge at once. To serialize traffic on the link (in order to ensure that only complete packets are processed), encrypted datagrams (as are used on UDP trunks) are converted to Base64 and enclosed between marker characters which cannot appear in a Base64-encoded stream, together with a packet length indication. The multitrunk protocol also includes the facility for administrative messages, such as conveying a multitrunk protocol version number. To use multitrunks, a UDP trunk must first be defined, and then it is attached to the multitrunk parent either as a `client` (connections are made outbound to a remote multitrunk server) or `server` (the multitrunk will only listen for inbound connections, and not make them outbound).

Separately, for further address conservation in larger networks, the 'pool' system has been introduced. This essentially allows large blocks of sparsely populated address space to be address-translated into a smaller range which has one address per active station. It also permits static mappings for servers. That facility is documented separately in this wiki - please see the index.

# The JSON configuration file

The top level of the JSON configuration file has a key `"trunks"` which is an array of objects, each one of which defines a UDP trunk. A separate key, `"multitrunks"` is used to define multitrunks. The following is a configuration fragment:

```
{
  ... early parts of configuration ...,
  "trunks": [
     {
        ... keys for first trunk ...
     },
     {
        ... keys for second trunk ...
     }
  ],
  "multitrunks": [
     {
        ... keys for first multitrunk ...
     },
     {
        ... keys for second multitrunk ...
     }
  ],
  ... rest of configuration ...
}
```

Each UDP trunk object goes in the `trunks` array; each multitrunk object goes in the `multitrunks` array.

# Configuring a plain text UDP trunk

This form of trunk will work, but is deprecated. It is documented here for completeness and because the keys which are used are largely in common with encrypted UDP trunks. The following are the keys which can be used to configure a plaintext UDP trunk.

| Key | Type | Description | Example |
| :-- | :-- | :-- | :-- |
| `fw-in` | String | Firewall chain to apply to traffic arriving from the remote site on the trunk | `"fw-in":"TRUNK_FW_IN"` |
| `fw-out` | String | Firewall chain to apply to traffic leaving for the remote site on the trunk | `"fw-out":"TRUNK_FW_OUT"` |
| `group-name` | String | Reserved for future use (loop detection) |  |
| `group-priority` | Integer | Reserved for future use (loop detection) |  |
| `local-port` | Integer | Local UDP port number upon which to receive traffic. This configuration key is *mandatory* in all cases, even those using multitrunks, because the bridge presently uses this integer to identify individual trunks. For example, it is used in debug output for that purpose. The port number must be unique among all trunks; it is not possible (even with encrypted UDP trunks) to have one endpoint receiving UDP trunk traffic from more than one coutnerpart bridge. Port numbers >= 1024 should be used. The maximum port number is 65534. | `"local-port":35000` |
| `key` | String | Symmetric encryption key for the trunk | (See below) |
| `name` | String | Textual name for the trunk. Achieves nothing at present, but will eventually be used as a unique identifier in place of `local-port` | `"name":"Trunk to Fred's bridge"` |
| `nat` | Array | Trunk NAT configuration - see below | (See below) |
| `multitrunk-parent` | String | Identifier of parent multitrunk | (See below) |
| `multitrunk-client` | Boolean | When `true`, this trunk is established outbound by its multitrunk parent. The default is that the multitrunk parent will listen, but not connect outbound | `"multitrunk-client":true` |
| `multitrunk-retry-interval` | Integer | Seconds between connection attempts where such attempts fail. Applies only to multitrunk child trunks, and only where they are configured as the client (see above) | `"multitrunk-retry-interval":10` |
| `pool-all` | String | Name of address pool to use for all traffic arriving on this trunk - See documentation for pools | `"pool-all":"MYPOOL"` |
| `pool-assignment` | Array | Array of objects containing a key `"pool-name"` and an array `"nets"` for networks to which that pool is to be applied, although only the first pool is actually activated at present. See documentation for pools. | See elsewhere |
| `remote-host` | String | IP address or DNS name of the remote trunk counterparty, including for multitrunk child trunks. This is mandatory unless the remote endpoint is dynamic. See explanation in `remote-port` below. For UDP trunks, only IPv4 is supported, so any IP address must be IPv4, and any hostname given must have an A record in the DNS. For multitrunk children, IPv6 is supported in addition. | `"remote-host":"econet-bridge.example.com"` |
| `remote-port` | Integer | Remote UDP port number to which traffic is sent. This is mandatory unless the remote endpoint is dynamic. When the trunk is a multitrunk child, this port defines the remote _TCP_ port that the multitrunk handler will attempt to connect to. If this parameter is absent, then (i) the remote endpoint is considered to be dynamic/unknown, and traffic will not be sent until it has been identified, and (ii) the configuration will be rejected unless there is also a trunk encryption key. | `"remote-port":12345` |

A simple, cleartext, trunk can be established between site A (1.1.1.1 port 1111) and site B (2.2.2.2 port 2222) as follows:

## Site A

```
{
  ... rest of configuration ...
  "trunks": [
    {
      "local-port":1111,
      "remote-port":2222,
      "remote-host":2.2.2.2
    }
  ],
  ... rest of configuration ...
}
```

## Site B

```
{
  ... rest of configuration ...
  "trunks": [
    {
      "local-port":2222,
      "remote-port":1111,
      "remote-host":1.1.1.1
    }
  ],
  ... rest of configuration ...
}
```

**Note**: For UDP trunks, the bridge can be configured to bind to and listen on a specific IP address using the `generals` parameter `trunk-bind-host`.

## Trunk NAT

Trunk NAT enables a bride operator to translate a distant network number to a (different) local network number which does not conflict with their own infrastructure. For example, suppose sites A and B both use network number 1. Stations on those networks would not be able to communicate, and indeed the two bridges would drop announcements for network 1 coming from their opposing trunk member because network 1 already exists at their local site. (If you look at debug output from the bridge, you'll see such networks listed with an `I` after then, for "ignored".)

Each UDP trunk object has a key `nat` which is an array of network address translation objects that define the translation which is configured. When successful, a bridge receiving an update will translate the network number in the update announcement, and the debug will show the translation as D->L where D is the network number at the remote site, and L is the local (translated) network  number. All traffic going over the trunk in either direction then has its network numbers appropriately translated on transmission or reception as the case may be.

A trunk NAT object as the following keys, both of which are mandatory:

| Key | Type | Description |
| :-- | :-- | :-- |
| `local-net` | Integer | Local network number (1 .. 254) |
| `distant-net` | Integer | Distant network number (1 .. 254) |

### Example

Building on our cleartext example above, let's assume both Site A and Site B use network 1, but the machines on those networks need to communicate with each other. Using the nomenclature Site:Net(.Station) (e.g. A:1.254 for station 254 on network 1 at Site A), the following configuration will cause A:1 to be seen at Site B as network 2, and B:1 to be seen at Site A as network 2. Thus when A:1.1 wants to communicate with the fileserver B:1.254, it would instead need to send traffic to _2_.254, and vice versa for clients at Site B trying to communicate with site A.

This configuration is only needed at Site A. Site B will then only ever see announcements for network 2 from Site A, and announcements for network 1 arriving at Site A from Site B will be translated similarly.

```
{
  ... rest of configuration ...
  "trunks": [
    {
      "local-port":1111,
      "remote-port":2222,
      "remote-host":2.2.2.2,
      "nat": [
         {
           "local-net":1,
           "distant-net":2,
           "comment":"Announcements for our network 1 will go out as network 2 on this trunk"
         },
         {
           "local-net":2,
           "distant-net":1,
           "comment":"Announcements arriving on this trunk for network 1 will be translated to network 2 locally"
         }
      ]
    }
  ],
  ... rest of configuration ...
}
```

**Note**: If Site A also had (or could learn of) network 2 from somewhere else, then the announcements will be ignored and communications between networks 1 at each of Sites A & B will no longer work.

# Configuring an encrypted UDP trunk

An encrypted trunk is configured in the same way as a plaintext trunk, but _both ends_ must have an encryption key, which is a string of up to 30 characters, configured by adding the following key to the an (otherwise) plaintext trunk object:

`"key":"thisismyencryptionkey"`

The key is mandatory for multitrunk child trunks. The key is shared and must therefore be configured identically at both ends of any given trunk.

# Configuring an encrypted UDP trunk with a dynamic endpoint

After configuring a key (see above), which is mandatory for trunks with a dynamic endpoint, simply remove the `remote-port` and `remote-host` keys from the trunk, which will signal to the bridge that the remote endpoint is dynamic (unknown). Traffic will not be sent on the trunk until there is a live connection (with a valid key), but that connection can come from anywhere on the Internet.

Building on our earlier example, assuming Site B now has a dynamic address (e.g. a home router, or - as has been done from TNMoC LAN parties in the past - a cellular connection behind carrier-grade NAT!), Site A's configuration would be as follows:

```
{
  ... rest of configuration ...
  "trunks": [
    {
      "local-port":1111,
      "key":"OurSecretKey",
      "nat": [
         {
           "local-net":1,
           "distant-net":2,
           "comment":"Announcements for our network 1 will go out as network 2 on this trunk"
         },
         {
           "local-net":2,
           "distant-net":1,
           "comment":"Announcements arriving on this trunk for network 1 will be translated to network 2 locally"
         }
      ]
    }
  ],
  ... rest of configuration ...
}
```

And for Site B:

```
{
  ... rest of configuration ...
  "trunks": [
    {
      "local-port":2222,
      "remote-host":"1.1.1.1",
      "remote-port":1111,
      "key":"OurSecretKey"
    }
  ],
  ... rest of configuration ...
}
```

# Configuring a multitrunk

The configuration for each multitrunk is a JSON object within the `multitrunks` key in the top level of the JSON configuration file. It is thus possible to have more than one multitrunk port on a given bridge.

The JSON keys which can be used within a multitrunk object are as follows.

| Key | Type | Description | Default | Example |
| :-- | :-- | :-- | :-- | :-- |
| `family` | String | `ipv4` or `ipv6` - limit the listener on `host` to a particular address family | (Both) | `"family":"ipv4"` |
| `host` | String | Hostname or IP address on which to listen on the _local host_ - mandatory. If this resolves to more than one address, all of them will be listened on, subject to the `family` key below | (None) | `"host":"mybridge.example.com" |
| `name` | String | Name for this multitrunk. Used to identify it in debug, and in its underlying child trunk objects - mandatory | (None) | `"name":"MultiTrunk1" |
| `port` | Integer | TCP port number to listen on - mandatory | (None) | `"port":38000` |
| `timeout` | Integer | TCP timeout (ms). This is used to configure TCP to abandon a connection if data sent has not been acknowledged in the specified time. Lower figures may result in accidental disconnection; Higher figures will cause dead sockets to hang around for longer in the system | (System default) | `"timeout":5000` |

An example multitrunk configuration (without assigning any children at this stage would be as follows). This will establish listeners on port 38000 on all addresses to which `mybridge.example.com` resolves which are local to the host on which the bridge is running.

```
{
  ... rest of configuration ...
  "multitrunks": [
    {
      "name":"MultiTrunk1",
      "host":"mybridge.example.com",
      "port":38000
    }
  ],
  ... rest of configuration ...
}
```

See below for how to actually make use of the multitrunk so configured.

## Multitrunk example

In order for the multitrunk to be of any use, it must have child trunks attached to it. These are either attached as a server (they accept _incoming_ connections on the TCP port(s) of the multitrunk), or as a client (the bridge attempts _outbound_ connections). For obvious reasons, whilst a _server_ child can have an undefined remote end point, a _client_ must have a defined remote point to connect to.

Re-using our Site A & Site B example above, the following configuration fragments will change their existing encrypted UDP trunk, with network address translation, to use a TCP connection - with Site A being the server, and Site B being the client.

Note: for multitrunk clients (outbound connections), the source TCP port will be ephmeral, and will not necessarily be the `local-port` configured for the child trunk. (In fact it is very unlikely to be.)

### Site A configuration fragment

```
{
  ... rest of configuration ...
  "trunks": [
    {
      "local-port":1111,
      "multitrunk-parent":"MyMultiTrunk",
      "multitrunk-client":false,
      "key":"OurSecretKey",
      "nat": [
         {
           "local-net":1,
           "distant-net":2,
           "comment":"Announcements for our network 1 will go out as network 2 on this trunk"
         },
         {
           "local-net":2,
           "distant-net":1,
           "comment":"Announcements arriving on this trunk for network 1 will be translated to network 2 locally"
         }
      ]
    }
  ],
  "multitrunks": [
    {
      "name":"MyMultiTrunk",
      "port":38000,
      "host":"site-a.example.com"
    }
  ],
  ... rest of configuration ...
}
```

### Site B configuration fragment

```
{
  ... rest of configuration ...
  "trunks": [
    {
      "local-port":2222,
      "remote-host":"site-a.example.com",
      "remote-port":39000,
      "multitrunk-parent":"SiteBMultiTrunk",
      "multitrunk-client":true,
      "key":"OurSecretKey"
    }
  ],
  "multitrunks": [
    {
      "name":"SiteBMultiTrunk",
      "port":39000,
      "host":"site-b.example.com"
    }
  ],
  ... rest of configuration ...
}
```

Note: the `remote-port` key in Site B's configuration specifies the _TCP_ port of Site A's multitrunk.
