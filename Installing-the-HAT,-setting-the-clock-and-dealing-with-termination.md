# Installing the Econet HAT

If you are using an Econet HAT, then you should connect it to the Pi's 40-way header as shown in the documentation which comes with it. **Only** do so when the Pi is fully powered off to avoid damaging the Pi or the HAT.

# Econet Clock

If you are using the Econet HAT and wish to use it to provide an Econet clock to your attached stations, then you must configure the desired clock speed in the bridge configuration.

Note, only fairly recent Econet HATs support the generation of an Econet clock. Please check that your hardware has the necessary support before attempting to set up a clock by the method shown here. If your hardware does not have the clock capability, self-evidently it won't generate a clock for you and you will need an external clock box.

If, to the contrary, you wish to use an external clock then you must ensure that your Econet clock circuitry on the HAT is **disabled**. To do that, please consult the documentation which came with your HAT. **Only** disable the clock whilst the hardware is powered down please.

## Configuring the clock speed within the bridge

To cause the bridge to tell the kernel module to set up an Econet clock on your hardware, use the `net-clock` parameter within the device configuration in the JSON configuration file. For example to set a clock with period 5us and mark 1us (i.e. (5-1)=4us of 'off' and 1us of 'on' for a total period of 5us), use:

`"net-clock":"5.0/1.0"`

# Termination

Termination is geared towards ensuring that signals do not echo on the data bus wiring. There are a variety of different termination strategies for Econet networks. Depending on the sort of clock you have, you will need different sorts of termination. This topic is largely outside the scope of documentation for the bridge.

_However_, if all you are doing is attaching a couple of stations to the built-in ports on the Econet HAT, you will probably find you do not need to worry about termination unless you are using particularly long Econet cables.