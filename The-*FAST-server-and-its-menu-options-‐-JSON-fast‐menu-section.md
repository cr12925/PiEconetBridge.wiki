# Introduction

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
| `type` | String | One of `SSH`, `DISCONNECT`, `SCRIPT`, `FSSTOPSTART`, `FSTOGGLEOPTIONS`, `FSPRINTERS`, `LOCALLOGIN`, `TCP`, `SERIAL`, `MENU`, `HOME`, `START`, `BLANKLINE` (or `BLANK`), `HEADING` - as to all of which see below. Mandatory. | (None) | `"type":"TCP"` |

## Menu item types

The various menu item types are described below, with the set of keys which can be included for each.

### BLANKLINE or BLANK

Leaves a blank line in the menu. Useful for presentation purposes. No other keys required.

### DISCONNECT

Disconnects the user from the `*FAST` server. No other keys required.

### LOCALLOGIN

Not presently implemented. Try using SSH to localhost instead, assuming you have an SSH server enabled.

### FSPRINTERS



### FSSTOPSTART

### FSTOGGLEOPTIONS

### HEADING

Display a menu heading within the menu, separate to the title. Use the key `heading-text` to set the text. E.g. 


```
{
  ... other configuration ...
  "fast-menu": [
    {
       "name":"My menu",
       "title":"My menu title", 
       "entries": [
         {
           "type":"HEADING",
           "heading-text":"File server operations"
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
       "entries": [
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

### SCRIPT

Run a local script using `/bin/bash` - though you must be very careful to ensure the security of the script's operation. Use the `script-path` key to define the full filename of the script. If your script name does not begin with `/` the bridge will reject the configuration.


```
{
  ... other configuration ...
  "fast-menu": [
    {
       "name":"My menu",
       "title":"My menu title", 
       "entries": [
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

Connect to a local serial device - for example one connected onwards to a modem, or the console of an old computer.

### SSH

Connect to an SSH server over IPv4 or IPv6.

### START

See `HOME`.

### TCP

Connect to a raw TCP socket.

## Example menu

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
