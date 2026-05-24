# Introduction

**NB:** The FAST server is still a bit experimental. It mostly works, but there are known issues - for example the SSH connectivity is notoriously lumpy and sometimes needs keypresses to push it along, which can be very awkward and undesirable. Work continues!

Virtual (diverted) stations within the bridge can be configured to respond to connections using the `*FAST` protocol, which was first implemented in SJ Research fileservers. SJ Research also provided the command line utility `*FAST` for making such connections, the purpose of which was to assist in the administration of their fileservers.

The Pi Econet Bridge implements the protocol with some extensions, notably one which implements a Viewdata terminal within the FAST programme. The source has been modified to implement that feature, and additions to the FAST protocol made to turn Viewdata mode on and off. Those changes are in a binary called `FASTV`. It is not presently clear whether the source can be released. The binary, though, is available from cloud server 63.2. Viewdata is the display format more commonly seen in the former UK broadcast Teletext system, and is (almost) identical to a BBC mcirocomputer "MODE 7" display. Viewdata systems are still available over TCP/IP on the wider internet, so that the extensions to the FAST protocol can be used to connect directly to them.

# How to implement a `*FAST` responder on a virtual / diverted station.

By default, virtual stations inside the bridge do not respond to `*FAST` at all. (This is different to v2.1, where there was a default, hard-coded server for fileserver administration purposes.) Version 2.2 implements a system of user-definable `*FAST` menus. Further, a menu function exists to call another menu - a "sub-menu" if you like. Each menu option can be secured by reference to user privilege, which requires that they are logged into a fileserver on the same virtual station.

Thus the process for implementing a `*FAST` responder on a virtual station is (i) first to create one or more menus, and then (ii) apply one of those menus as the starting menu on a virtual server.

# Defining a `*FAST` menu

The JSON configuration contains a `fast-menu` key at its top level. The key is an array of objects, each of which represents a menu. Each menu object contains keys to define the menu, including one which contains an array of menu item objects, which are displayed in order (but only if the user has the required permission).

Each menu object can contain the following keys.

| Key | Type | Description | Default | Example |
| :-- | :--  | :--         | :--     | :--     |
| `items` | Array | Array of menu item objects | (None) | See below |
| `name` | String | Name of the fast menu. Spaces are not permitted. Mandatory. | (None) | `"name":"MyFastMenu"` |
| `title` | String | Title line to display when the menu is displayed. Mandatory. | (None) | `"title":"My first *FAST menu"` |


Each menu item object can contain the following keys.

| Key | Type | Description | Default | Example |
| :-- | :--  | :--         | :--     | :--     |
| `description` | String | Text description for the menu option. Mandatory. | (None) | `"description":"Fileserver configuration"` |
| `key` | String | Single character, case-insensitive, key press to activate the menu item. Mandatory. Must not be duplicated with any other item in the same menu. | (None) | `"key":"P"` |
| `priv` | String | Privilege required of the user before the menu item will be displayed or can be used. The user must be logged into a fileserver _on the same virtual host_ for this to be confirmed. Must be either `SYST` or `BRIDGE`. **Note** if no privilege is given, then the menu option can be used by any user, even if it permits (for example) changing fileserver parameters! | (None) | `"priv":"BRIDGE"` |
| `timeout` | Integer | Timeout before the menu re-displays after no key is pressed. | (None) | `"timeout":60` |
| `type` | String | One of `SSH`, `DISCONNECT`, `SCRIPT`, `MODULESTOP`, `MODULESTART`, `FSTOGGLEOPTIONS`, `FSPRINTERS`, `LOCALLOGIN`, `TCP`, `SERIAL`, `MENU`, `HOME`, `START`, `BLANKLINE` (or `BLANK`), `HEADING` - as to all of which see below. Mandatory. | (None) | `"type":"TCP"` |

## Menu item types

The various menu item types are described below, with the set of keys which can be included for each.

### BLANKLINE or BLANK

Leaves a blank line in the menu. Useful for presentation purposes. No other keys required.

### DISCONNECT

Disconnects the user from the `*FAST` server. No other keys required.

### LOCALLOGIN

Not presently implemented. Try using SSH to localhost instead, assuming you have an SSH server enabled.

### FSDISCS (or FSDISKS)

Display a list of discs on the fileserver operating on the same virtual station as the FAST server. No additional keys needed. 

### FSPRINTERS

Displays a list of printers defined on the fileserver on the same virtual station as the FAST server. No additional keys needed. This should be privielege-restricted to at least SYST privilege.

### FSTOGGLEOPTIONS

Displays a (preconfigured) menu which allows toggling and changing various fileserver options on the fileserver implemented on the same virtual station as the FAST server. This should be privielege-restricted to at least SYST privilege.

The options are essentially those available under the `*FSCONFIG` command (see the fileserver documentation), and filename length.

### HEADING

Display a menu heading within the menu, separate to the title. Use the key `heading-text` to set the text. You still need a `description` key but it can be empty. E.g. 

```
{
  ... other configuration ...
  "fast-menu": [
    {
       "name":"My menu",
       "title":"My menu title", 
       "items": [
         {
           "type":"HEADING",
           "heading-text":"File server operations",
           "description":""
         }
       ]
    }
  ],
  ... other configuration ...
}
```

### HOME

Return to the menu specified with `fast-menu`. No other keys required.

### MENU

Change menu to that specified. For example:

```
{
  ... other configuration ...
  "fast-menu": [
    {
       "name":"My menu",
       "title":"My menu title", 
       "items": [
         {
           "key":"M",
           "type":"MENU",
           "description":"Switch to my sub menu",
           "menu":"MySubMenu"
         }
       ]
    }
  ],
  ... other configuration ...
}
```

### MODULESTOP, MODULESTART

These are used to start modules within the local virtual host. The default set of modules which comes with the bridge includes the fileserver (`FS`), the printserver (`PS`), the IP Gateway (`IPGW`), the Teletext server (`TELETEXT`), the FindServer responder (`FINDSRVR`) and a demonstration 'hello, world' responder (`HELLOW`).

The two menu types do what they say on the tin. It is *strongly* suggested that you restrict them to bridge-privileged users logged into the local fileserver for security reasons. 

The module to operate on is to be included in the `module` key within the menu item.

A menu item which refers to `MODULESTOP` will not display if the relevant module is already stopped, and vice versa for `MODULESTART`. It is permissible to have the same key to trigger both, since only one can be displayed at any given time.

Example: 

```
{
  ... other configuration ...
  "fast-menu": [
    {
       "name":"My menu",
       "title":"My menu title", 
       "items": [
         {
           "key":"T",
           "type":"MODULESTOP",
           "description":"Stop the teletext server",
           "module":"Teletext",
           "priv":"BRIDGE"
         },
         {
           "key":"T",
           "type":"MODULESTART",
           "description":"Start the teletext server",
           "module":"Teletext",
           "priv":"BRIDGE"
         }
       ]
    }
  ],
  ... other configuration ...
}
```

### SCRIPT

Run a local script using `/bin/bash` - though you must be very careful to ensure the security of the script's operation. Use the `script-path` key to define the full filename of the script. If your script name does not begin with `/` the bridge will reject the configuration.


```
{
  ... other configuration ...
  "fast-menu": [
    {
       "name":"My menu",
       "title":"My menu title", 
       "items": [
         {
           "key":"S",
           "type":"SCRIPT",
           "description":"Run my new script",
           "script-path":"\/home\/pi\/myscript.sh"
         }
       ]
    }
  ],
  ... other configuration ...
}
```

### SERIAL

Connect to a local serial device - for example one connected onwards to a modem, or the console of an old computer. The keys which can be used in the menu item object to define the connection are as below.

| Key | Type | Description | Default | Example |
| :-- | :--  | :--         | :--     | :--     |
| `device` | String | Path to device under `/dev` for the device to connect to. Mandatory. | (None) | `"device":"\/dev\/ttyUSB0"`
| `parity` | String | Select between `odd`, `even`, `none`. | "none" | `"parity":"even"` |
| `speed` | Integer | Baud rate. Must be one of ... ** CR TO COMPLETE **. The speed is always the same in both directions, there is no support for 1200/75 for example. Mandatory. | (None) | `"speed":9600` |
| `stopbits` | Integer | Number of stop bits. Must be 1 or 2. | 1 | `"stopbits":1` |
| `wordlength` | Integer | Number of bits. Must be 7 or 8. | 8 | `"wordlength":8` |
| `viewdata` | Boolean | Turn viewdata mode on the the duration of the connection. This requires a `*FAST` client which supports the bridge's extended protocol and which has the viewdata client built in. | `false` | `"viewdata":true` |

### SSH

Connect to an SSH server over IPv4 or IPv6. The additional keys which are used to define the connection in the menu item object are as below.

| Key | Type | Description | Default | Example |
| :-- | :--  | :--         | :--     | :--     |
| `host` | String | Hostname to connect to. Mandatory. | (None) | `"host":"mysshserver.example.com"` |
| `password` | String | Password to pass to the SSH server | (None - the bridge will prompt) | `"password":"veryinsecure"` |
| `port` | Integer | Port number to connect to | 22 | `"port":2222` |
| `privkey` | String | File in the bridge host OS containing the private key to use | (None) | `"privkey":"\/etc\/econet-gpio\/privkey"` |
| `pubkey` | String | File in the bridge host OS containing the public key to use | (None) | `"pubkey":"\/etc\/econet-gpio\/pubkey"` |
| `user` | String | Username to pass to the SSH server | (None - the bridge will prompt) | `"user":"pi"` |

### START

See `HOME`.

### TCP

Connect to a raw TCP socket, optionally putting the client into Viewdata mode for the duration of the connection. Note that this is _not_ the same as a `telnet` connection: the bridge does not respond to the telnet protocol. The following keys are used to define the connection within the menu item object. 

| Key | Type | Description | Default | Example |
| :-- | :--  | :--         | :--     | :--     |
| `host` | String | Hostname to connect to. Mandatory. | (None) | `"host":"myserver.example.com"` |
| `port` | Integer | Port number to connect to on the host. Mandatory. | (None) | `"port":12345` |
| `family` | String | `ipv4` or `ipv6` - restricts connection to one address family or the other | Both | `"family":"ipv4"` |
| `viewdata` | Boolean | Turn viewdata mode on the the duration of the connection. This requires a `*FAST` client which supports the bridge's extended protocol and which has the viewdata client built in. | `false` | `"viewdata":true` |

## Example menu

```
{
  ... other configuration ...
  "fast-menu": [
    {
      "name":"ExampleMenu",
      "title":"My example menu",
      "items": [
        {
          "type":"HEADING",
          "heading-text":"Fileserver operations"
        },
        {
          "type":"FSPRINTERS",
          "key":"P",
          "description":"List Printers"
        },
        {
          "type":"FSDISCS",
          "key":"D",
          "description":"List Fileserver discs"
        },
        {
          "type":"FSTOGGLEOPTIONS",
          "priv":"SYST",
          "key":"O",
          "description":"Toggle fileserver options"
        },
        {
          "type":"BLANKLINE",
        },
        {
          "type":"HEADING",
          "heading-text":"Connections"
        },
        {
          "type":"SERIAL",
          "device":"\/dev\/ttyUSB0",
          "speed":9600,
          "parity":"none",
          "wordlength":8,
          "stopbits":1,
          "key":"M",
          "description":"Connect to modem"
        },
        {
          "type":"SSH",
          "key":"L",
          "description":"Connect to local host",
          "user":"pi",
          "host":"localhost"
        },
        {
          "type":"TCP",
          "viewdata":true,
          "key":"V",
          "description":"Connect to Phoenix viewdasta",
          "host":"phoenix.royle.org",
          "port":6502
        },
        {
          "type":"BLANKLINE"
        },
        {
          "type":"DISCONNECT",
          "key":"Q",
          "description":"Quit"
        }
      ]
    }
  ],
  ... other configuration ...
}
```

# Applying a menu to a virtual server

To enable the `*FAST` listener on a given virtual server, use the `fast-menu` key in the divert object. Expanding on the example used for configuring a fileserver elsewhere in this Wiki:


```
{
  "general": 
  {
    ...
  },
  "econets":
  [
    { 
       "net":1,
       ...
       "diverts": [
         {
           "station":254,
           "fileserver-path":"\/home\/pi\/econetfs",
           "fast-menu":"FastMenu1",
           ...
         },
         {
           "station":235,
           "printers": [ ... ],
           ...
         }
      ]
    }
  ],
  "virtuals": [
     ...
  ],
  ...
}
```
