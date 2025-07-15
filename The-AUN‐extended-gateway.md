# Introduction

The bridge provides an AUN gateway which accepts AUN extended packets (i.e. with source network and station, followed by destination network and station bytes on the front of a standard AUN packet). The purpose is to allow an AUN client (usually an emulator) to address traffic to any station on the network without further configuration. 

Note that this is not to be used to send traffic to other AUN destinations that the client is configured to reach by "true" AUN - the bridge will not "trombone" traffic.

# Configuration on the bridge

This functionality is configurable only via JSON. To enable it, one key needs to be added to the `general` section of the JSON configuration:

`aun-gateway` - string containing the local IP address and port number the gateway is to be provided on.

E.g.

`"aun-gateway":"192.168.1.1:16384"`

# Configuration on a client

There are two options, the choice of which depends on the emulator/client and whose documentation you should consult. Typically, though, either:
* Static configuration - the gateway address and port are configured manually in the client. This is normally required if the client is not on the same IP subnet as the bridge's gateway address.
* Dynamic configuration - the client finds the gateway automatically.

## Automatic configuration

The bridge will respond to a particular type of query packet sent by local subnet broadcast to UDP port 32768 by reply to the source of that broadcast (the client) with an acknowledgment packet. The acknowledgment will come from the IP address and port of the gateway, thus enabling the client to identify where the gateway is.

The format of the broadcast query packet is an AUN header with no payload having the following characteristics:
* UDP (as all AUN is)
* Destination port 32768
* Port number &9C
* Ctrl byte &90 (which, because AUN strips the top bit on transmission, will be &10 in the UDP packet)
* Packet type Broadcast

If there is an active gateway on the network, the bridge will reply from the gateway IP and port with a matching packet but with ctrl byte &91 (&11 in the UDP packet).

# Using the gateway

## Sending traffic to the gateway

Once a station has found the gateway, any traffic to the gateway must consist of extended AUN as described above. The four extra bytes, in order are:

0. Destination station
1. Destination network
2. Source station
3. Source network
4 onwards: Standard AUN packet

If the source of the traffic is known to the bridge as a defined AUN client, it will insert that station's defined source network and station address into all traffic, and will process it as normal.

If the source is unknown and the bridge has dynamic AUN enabled, it will allocate a station number to the source of the traffic just as it does with ordinary dynamic AUN.

If neither of the above is the case, the bridge will drop the traffic.

## Receiving traffic from the gateway

Once the gateway has "seen" traffic from a client, *all* traffic to that client will be sent via the gateway even if it comes from a station which has a configured exposure on the bridge. The data format is identical to that which the client has to send the gateway.

## Timeouts

The timeout for gateway use is the same as the AUN Dynamic timeout. If no traffic is received from a client after that timeout, the bridge will (i) deallocate the AUN dynamic host mapping, if the client is dynamic, and (ii) disable gateway use until more traffic is seen. Thus after the timeout expires, the bridge will start sending traffic from its normal exposures if the AUN client is statically configured.

The bridge will accept keepalive traffic from AUN clients to keep the mappings alive. This is the same format as the keepalives the bridge uses internally to keep trunks alive. It is a Bridge packet (port &9C) with ctrl byte &D0 (&50 in the UDP). The bridge does not forward these packets, but treats them as "traffic" for the purposes of timeouts.

# Broadcasts

The gateway raises interesting problems of how to handle broadcasts and how to avoid duplicate broadcasts in circumstances where some clients may be subnet local to the bridge and others may not be.

The adopted solution is this:

1. Both client & bridge will send all broadcasts by *both* (i) a conventional AUN subnet broadcast, and (ii) via the gateway to clients registered with it.

2. Clients and the bridge must *ignore* broadcasts received on the gateway which come from an IP address which is subnet local to the receiver.

3. Clients and the bridge must *ignore* broadcasts received on a network interface where the client is registered with the gateway.

One emulator tweaks this slightly in that it will process a subnet broadcast from a source which matches a configured AUN station in the emulator rather than one received from such a destination on the gateway. That doesn't matter so long as in any given case the emulator only processes one of the two broadcasts.

Taking the various scenarios in turn:

## Bridge and client are using interfaces on the same IP subnet and the gateway is not in use

Both systems will receive and process the LAN broadcast: the LAN broadcast will not be ignored because the gateway is not in use. Other AUN clients on the same subnet will also receive and process the broadcasts in the usual way.

## Bridge and client are using interfaces on the same IP subnet and the gateway IS in use

In those circumstances, both will receive and process broadcasts to/from the gateway because they have calculated they are on the same subnet.
Other AUN stations on the same subnet will be unaware of the gateway and will receive and process the LAN broadcasts instead.

## Bridge and client are on different subnets and the gateway is not in use

In this scenario, true AUN broadcasts will not travel between bridge and client because the intervening routers will not forward the global broadcast packets used by both ends. Other AUN stations local to either end will see the broadcasts sent by the bridge or client as the case may be, which is how true AUN works anyway.

## Bridge and client are on different subnets and the gateway IS in use

Here, broadcasts sent on the LAN will not reach the receiver (as in the scenario above). Other local AUN stations will receive them, however, as usual.

However, broadcasts will also be sent by the gateway as it is in use. Therefore:
1. The client will calculate that it is not on the same subnet as the gateway, and will not receive a LAN broadcast at all. The calculation means it can safely process the broadcast received on the gateway.

2. The bridge does exactly the same.

## Optimization

The bridge will in _future_, if it receives a AUN LAN broadcast from a known AUN client, flag the client as being subnet local (otherwise, how would such a broadcast arrive) and thus stop bothering to send it broadcasts via the gateway. (This optimization has been disabled at present a it caused problems just prior to the beta release.)

## Conclusion

The above is intended (and believed) to ensure that whilst two broadcasts are sent (one on the LAN and one via the gateway), each end can reliably determine which to ignore so that only one is every processed.
