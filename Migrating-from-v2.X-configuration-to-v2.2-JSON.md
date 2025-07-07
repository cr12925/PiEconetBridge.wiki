Version 2.2 of the bridge uses JSON configuration in order to allow more rapid and flexible addition of functionality. It is therefore advisable (but not necessary) to migrate your previous 2.X configuration into JSON.

**Note:** Versions of the bridge prior to 2.0 (including the old non-HP bridge configuration) are not convertible with this procedure, though there should be very few of those around now. Direct conversion of those configurations in software is not possible. Start with one of the sample configurations and build it up to what you want using the configuration documentation.

The JSON configuration file is by default stored in `/etc/econet-gpio/econet-hpbridge.json` - though you can use a command-line switch `-j` to make the software read a different file if you wish.

This is optional, but advised. The bridge will still read the old 2.X configuration. Internally, it will convert it to JSON and then boot from that. However, if you convert to JSON then (i) the bridge will read whichever configuration file (_viz._ old 2.1 configuration at `/etc/econet-gpio/econet-hpbridge.cfg` on the one hand, or new JSON at `/etc/econet-gpio/econet-hpbridge.json`) has been most recently edited, and (ii) there will be far more you can configure in the bridge. When the web interface is released, that will _only_ operate on a JSON configuration file (one of the primary reasons for the move to JSON!).

JSON also removes any dependence on the ordering of commands in the `econet-hpbridge.cfg` file - which were sometimes perplexing and awkward.

So it is best to convert and leave your old configuration file to history.

To obtain the JSON version of your current 2.X configuration file, use the following command. This will start the bridge normally, but will also write a copy of the JSON version of your configuration to the name you specify:

`econet-hpbridge --json-config-write <pathname>`

For example, assuming your user has write access to /etc/econet-gpio you can run the following command to create a JSON config in the default location:

`econet-hpbridge --json-config-write /etc/econet-gpio/econet-hpbridge.json`

If you do not have write access, you could substitute `/tmp/econet-hpbridge.json` for the last parameter, and then manually copy the file into the right place using `sudo`.

This wiki is not the place to start explaining JSON formatting in detail - there are many good tutorials on the web. For those who do not wish to edit the JSON directly, a web interface is in development!

Once you have /etc/econet-gpio/econet-hpbridge.json in place, the bridge will use that if it was written to after your old 2.1 configuration (econet-hpbridge.cfg). It is therefore recommended that you rename the old 2.1 configuration so that the bridge doesn't accidentally pick it up if any timestamps change:

`sudo mv /etc/econet-gpio/econet-hpbridge.cfg /etc/econet-gpio/econet-hpbridge.cfg.old`

Thereafter, your bridge will boot from the JSON file you've just created.