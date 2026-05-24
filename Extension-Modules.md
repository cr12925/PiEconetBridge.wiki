# Introduction

With v2.2 comes a system by which modules can be added to the HPB to provide server functionality. In brief, a module:

* Is given a name, up to 8 characters, which is reported by the `FindServer` protocol handler
* Is initialized by the HPB on a given virtual server (divert) when a particular JSON key exists in the divert's JSON configuration
* Can be started automatically (or not), and can be started and stopped (e.g. by the `FAST` server - though at present the handler does not yet exist to do that: watch this space)
* Can register to receive traffic for one or more port numbers, and can inject traffic back into the bridge's packet queues
* Can register a call-back function which the bridge will call when a packet has been successfully transmitted, which is called with timing information on the packet transmission (e.g. how long it took to send the scout, receive the first ack, etc.)
* Can request, and use, private memory workspace, whose address is stored in the divert's device storage

**NB:** The API below has been extended and is in a state of flux. This page will be re-written in due course. For the time being, please see `econet-hpbridge.h` and the `hellow.c` example code for how to develop a simple module that responds to traffic. Also see `econet-hpbridge-modules.h` in the `include` folder.

**NB:** The Fileserver (`FS`) is about to be turned into an extension module, but that has not yet happened. The Print server (`PS`), FindServer responder (`FINDSRVR`), Teletext server (`TELETEXT`), IP Gateway (`IPGW`) and a demonstration "Hello, world!" module (`HELLOW`) have already been modularized. There are no plans to turn the `*FAST` responder into a module which can be started & stopped.

**Note:** This infrastructure is a new innovation and may change (e.g. function prototypes, requirements, etc.), though I will try to keep any changes to a minimum.

**Note:** Importantly, your module **must not** assume that it can read or modify data in the parent divert device's `struct __eb_device`. Some parameters are safe to read, but nothing will be safe for your module to write. A list of what you can try and read will be added here later.

# Starting and stopping a module

Modules can be started and stopped with fileserver commands as follows, but they require bridge privileges for security reasons:

```
*SRVSTART [<station>] <service>
*SRVSTOP [<station>] <service>
```

A bridge privileged user can start and stop services on other locally emulated stations ('diverts') within the same bridge by specifying the optional `<station>` parameter before the service name. The service names are case insensitive.

Additionally, a service can be started or stopped using the `MODULESTART` and `MODULESTOP` `*FAST` menu item types.

# Summary

The essential steps to implementing a module are these:

* Create a C source file in the utilities/modules directory. This will be compiled automatically on the next make. It contains your module source code.
* The module source must provide the following six functions as a minimum:
  * An `...init()` function which is called with the address of the parent divert's device struct and a JSON object pointing to the configuration object for the module. The function should register the module (which includes a request for 0 or more bytes of private storage), and storing the addresses of the start, stop and exit functions in the module's per-device configuration.
  * A `...start()` function which should request the ports the server needs, create a thread which is the module's main loop, and detach it. It should set the module's `started` flag to 1.
  * A `...stop()` function which should kill the module's thread and release any ports it might be using, release any memory allocation by the worker thread (under mutex please!), and set the `started` flag to 0.
  * An `...exit()` function which should release the module registration and do any other cleaning up.
  * The worker thread function
  * A traffic handling function to which the bridge will send traffic for the ports requested by the module. This function should _not_ do anything heavyweight as it is in the critical traffic handling path of the bridge. Instead it should put the traffic on a queue (probably managed within the private workspace, ideally using the bridge's existing packet queue structures but it is not compulsory), and wake the worker thread. The function should be capable of having more than one packet on the queue at once, and will need to manage that queue under a mutex.
* Include the 8-character name and `...init()` function name in the static structure within `include/econet-hpbridge-modules.h`

# Sample code

There is a sample module called `HELLOW` in `modules/hello_world.c` which implements a network "Hello, world!" function on port &C0. Any traffic sent to it will generate a data packet reply to the station containing a string defined in the `msg` parameter within the `hellow` key in the diverted station, concatenated with whatever the station sent it in the request packet. The example presently uses port `&DE`. The `econet-hello` pipe utility is an example client. 

# There are a number of macros in `econet-hpbridge.h` which facilitate simple modules for those who do not wish to write their own routines. The `hello_world.c` example uses them, except for `_init()`. More documentation to follow here in due course.

# The core module functions

You should ideally adopt a naming convention which is consistent with other bridge modules. The suggested convention is that all four core functions have the same prefix, for example `name_module_{init,start,etc.}()` where `name` is the name of the module - e.g. `hello`.

## `...init()` (e.g. `hello_module_init()`)

### Prototype

`uint8_t foo_module_init (void *device, struct json_object *config)`

### Parameters

For reasons passing understanding, the `device` parameter is passed as a `void *` when it in fact is a `struct __eb_device *`. You should first take a copy of this pointer and cast it to `struct __eb_device *`. 

The `device` parameter points to the `__eb_device` struct for the divert device this instance of the module is attached to, and will receive traffic through.

The `config` parameter points to a `json_object` (see documentation for `JSON-C`) which is the value of the JSON configuration key in the particular divert, with the name specified in `econet-hpbridge-modules.h`. The value of this parameter will _not_ be valid outside the _...init()_ function: please do not copy it and try to use it elsewhere.

### Functionality

This function is called once and only once, when the bridge is reading its configuration and creating devices at startup. It is called after the relevant divert device has been created, if (and only if) the relevant JSON key exists in that device's configuration.

This function is not intended to start the module; there is a separate `...start()` function to do that. This function is to perform "pre-start" administrative functions as follows:

* Calls the `eb_module_register()` function. This function does two things:
  * First, it creates a module registration structure of type `struct __eb_device_module` within the divert. That structure is defined as follows, each individual module having one of these structs in a linked list in the divert device's main storage:
```
struct __eb_device_module {
        unsigned char   module_name[9]; /* 8 characters, used in findserver */
        void            * module_ws; /* Pointer to module workspace */
        uint8_t         module_started; /* Bridge will set this to 1 or 0 depending on whether module_start() has been called and succeeded, or module_stop() has been successful. */
        uint8_t         module_autostart; /* init() must set this. 0 = do not auto start (e.g. wait to be started using a *FAST menu or some other way); > 0 = start automatically. */
        uint8_t (*module_init) (void *, struct json_object *); /* Function to be called to initialize the module - grab ports, workspace, etc. This will only ever be called once per device in the bridge execution flow, and it will be during the config_read phase. */
        uint8_t (*module_start) (void *, struct __eb_device_module *); /* Function to be called when the device is ready for the module to start working - starts a thread, etc. */
        uint8_t (*module_stop) (void *, struct __eb_device_module *); /* Function to be called when the device wants the module to stop, but not exit - ie. the module could be restarted later by calling start() again */
        uint8_t (*module_exit) (void *, struct __eb_device_module *); /* Function to be called when the device wants the module to exit and clean up - release workspace, etc. */
        pthread_t       module_thread; /* Since most modules will start a thread, this is helpful to have here */
        pthread_mutex_t module_mutex; /* Similarly, most modules will want to avoid having two threads in their critical section at once, so helpful to have this here */
        pthread_cond_t  module_cond; /* For the thread to use */
        struct __eb_device_module       *next; /* Next module in chain */
};
```
  * The `module_name` and `module_ws` fields will be completed by the `eb_module_register` function. It will also initialize:
    * `module_started` to 0
    * `module_autostart` to 1 (so that when the divert device is initialized, it will start the module automatically, by calling its `...start()` function
    * `module_mutex` (as an initialized mutex)
    * `module_cond` (as an initialized condition)
  * The second function of the `eb_module_register()` function is to allocate private workspace of the size specified in its second parameter (which can be 0 if none is required). It will put the pointer to that workspace in the `module_ws` parameter.
* The `...init()` function should then populate the `module_{init, start, stop, exit}` pointers. They must all exist.
* The `...init()` function _may_ alter the `module_autostart` parameter.

If the `eb_module_register()` function returns `NULL`, this is an error condition and the module must assume it has not initialized.

### Return value

The `...init()` function should return 1 for success, or 0 for failure. The bridge will exit on such an initialization failure, with a debug message.

### Example function

```
uint8_t foo_module_init(void *d, struct json_object *config)
{

  struct __eb_device *device = (struct __eb_device *) d;
  struct __eb_device_module *module = NULL;

  /* Tell the user we're initializing at debug level 1 */

  eb_debug (0, 1, "FOO", "Local    %3d.%3d FOO Server initializing", device->net, device->local.stn);

  /* Register, and request enough private workspace to store a pointer for our packet queue */

  module = eb_module_register (device, "FOO", sizeof (void *));  

  if (!module) /* Obviously don't do this if you ask for 0 bytes of memory... */
  {
    /* Report the error in debug */
    eb_debug (0, 1, "FOO", "Local    %3d.%3d FOO Server unable to register private workspace", device->net, device->local.stn);

    /* Failure return */
    return 0;
  }

  /* Store our four core functions */

  module->module_init = foo_module_init;
  module->module_start = foo_module_start;
  module->module_stop = foo_module_stop;
  module->module_exit = foo_module_exit;

  /* Return success */

  return 1;
}
```

## `...start()` (e.g. `hello_module_start()`)

### Prototype

As per the `module_start()` entry of the `eb_device_module` structure:

`uint8_t foo_module_start (void *device, struct __eb_device_module *module)`

As with the `...init()` function, the first parameter must be cast to a `struct __eb_device *`, and points to the parent divert device's structure in the bridge.

### Functionality

This function is called when the bridge needs to start your module running. It will be called during the divert device's startup routine if the `module_autostart` field is set to 1. Otherwise it will only be called when something causes it to be called. In the future, the only likely cause of that will be a menu item in the `FAST` server, though at present that function is not implemented, so leaving `module_autostart` set to 1 in the `...init()` function is the only way to get your module to start at present.

By the time this function is called, your module will be registered with the divert it's attached to, but will not be running in any meaningful way, or be capable of receiving traffic. The `...start()` function therefore needs to request the ports it wants, allocate any private storage space it needs, and start (and detach) its worker thread. It then needs to set the `module_started` field in its module struct to 1.

### Return value

0 for failure, 1 for success.

### Example function

```
uint8_t foo_module_start (void *d, struct __eb_device_module *module)
{
  struct __eb_device *device = (struct __eb_device *) d;

  int error;

  /* Check if module already started */

  if (module->module_started)
  {
    /* Output debug message */
    eb_debug (0, 1, "FOO", "Local    %3d.%3d Attempt to start FOO module when it was already started", device->net, device->local.stn);
    return 0; /* Error return */
  }

  /* Might be a good idea to re-initialize the mutex & conditions here */

  /* Use eb_malloc() to allocate any more private workspace you need here, beyond what you asked for with eb_module_register() in ...init() */

  if ((error = pthread_create(&(module->module_thread), NULL, foo_module_worker, d)))
  {
    /* Output a debug message */
    eb_debug (0, 1, "FOO", "Local    %3d.%3d Unable to start FOO server (error %d)", device->net, device->local.stn, error);

    return 0; /* Failure result */k
  }

  /* Detach the thread so it does not have to be pthread_join()ed */

  pthread_detach (module->module_thread);

  /* Allocate the port number(s) you want - e.g. here, &C0 - using the EB_PORT_SET macro */

  EB_PORT_SET (device, ports, 0xC0, foo_module_traffic_handler, device);

  /* Note: EB_PORT_SET macro parameters as follows:
     device - the parent divert device
     ports - do *not* use anything other than 'ports' here: it is the name of a struct within the device.
     0xC0 - the port number you want. Note, if your port is already in use, you'll overwrite its current setting - no checks are presently done
     foo_module_traffic_handler - name of your traffic handler function for this port (you can have more than one handler). See below as to the prototype
     device - the parent divert device (again - don't ask)
  */

  /* Flag the module as started */

  module->module_started = 1;

  /* Return success */

  return 1;
}
```

## `..._stop()` function (e.g. `foo_module_stop()`)

### Prototype

`uint8_t foo_module_stop (void *d, struct __eb_device_module *module)`

### Functionality

This function should stop your worker thread, de-allocate any further private workspace the module has allocated (beyond that pointed to by `module_ws` in the `module` struct), and release any ports the module has taken - and then set `module_started` to 0.

### Return value

0 for failure, 1 for success.

### Example function

```
uint8_t foo_module_stop (void *d, struct __eb_device_module *module)`
{
  struct __eb_device *device = (struct __eb_device *) d;

  int error;

  /* Refuse if we are not started */

  if (module->module_started == 0)
  {
    /* Flag the error to the user */
    eb_debug (0, 1, "FOO", "Local    %3d.%3d Request to stop FOO module which was not started", device->net, device->local.stn);

    /* Return failure */

    return 0;
  }

  /* Tell the user we're stopping */

  eb_debug (0, 1, "FOO", "Local    %3d.%3d Stopping FOO module", device->net, device->local.stn);

  /* Kill our worker thread */

  if (module->module_thread)
  {
    if ((error = pthread_cancel(module->module_thread)))
    {
      eb_debug (0, 1, "FOO", "Local    %3d.%3d Unable to kill FOO worker thread", device->net, device->local.stn);
      return 0;
    }
   
    module->module_thread = 0;
  }

  /* Release port(s) - here &C0 */

  EB_PORT_CLR (device, ports, 0xC0);

  /* Clean up any other workspace you may have allocated here */

  /* Flag module as stopped */

  module->module_started = 0;

  /* Return success */

  return 1;
}
```

## `...exit()` function (e.g. `foo_module_exit()`)

### Prototype

`uint8_t foo_module_exit(void *d, struct __eb_device_module *module)`

### Functionality

This function should release the private workspace allocated by the `...init()` function using the `eb_module_deregister()` function. This function should stop the module if (but only if) it is running.  

### Return value

0 for failure, 1 for success.

### Example function

```
uint8_t foo_module_exit (void *d, struct __eb_device_module *module)
{
 
  struct __eb_device_module * device = (struct __eb_device *) d;  

  /* Tell the user */

  eb_debug (0, 1, "FOO", "Local    %3d.%£d FOO Module exiting", device->net, device->local.stn);

  /* Stop it, if it's running */

  if (module->module_started)
    foo_module_stop (d, module);

  /* De-register */

  eb_module_deregister (d, module);

  /* Return success */

  return 0;

}
```

## Traffic handling function

### Prototype

`void foo_module_traffic_handler (struct __econet_packet_aun *p, uint16_t length, void *d)`

### Parameters

`p` is a pointer to a `struct __econet_packet_aun` - see definition in `econet-gpio-consumer.h`.
`length` is the number of valid data bytes in the `p->p.data` field + 12 for the header. Note: although the maximum size of this data field is 32768, the actual allocated memory may be a maximum of `length` so do not try to use apparently unused buffer space in this field for anything else.
`d` is a pointer to the device on which the traffic arrived. It must be cast to a `struct __eb_device *`.

### Functionality

Your traffic handler should do no more than put the traffic on a queue for the worker thread (under `module_mutex` provided in the `module` struct) and wake the worker thread on its condition, and then return. This function sits in the critical path of traffic handling on the divert device thread, so any delay will disrupt traffic flow.

### Return value

None.

### Example function 

```
void foo_module_traffic_handler (struct __econet_packet_aun *p, uint16_t length, void *d)
{
  struct __eb_device *device = (struct __eb_device *) d;
  struct __econet_packet_aun *packet; /* Our copy of the packet */
  struct __eb_packetqueue *q, *new_q; /* Pointers to the current packet queue, and a pointer for a new entry on that queue */

  /* Lock our worksapce */

  pthread_mutex_lock (&(module->module_mutex));

  /* Allocate space to copy the packet - the device will free p when this function returns, so we must copy it */

  packet = eb_malloc(__FILE__, __LINE__, "FOO", "Allocate memory for packet copy", length);  

  /* Copy the packet */

  memcpy (packet, p, length);

  /* Create a new queue entry */

  new_q = eb_malloc(__FILE__, __LINE__, "FOO", "Memory for new packet queue entry", sizeof (struct __eb_packetqueue));

  /* Initialize the queue entry */

  new_q->p = packet;
  new_q->length = length;
  new_q->n = NULL; /* n for 'next' in queue */

  /* Add the packet onto our queue */

  q = (struct __eb_packetqueue *) module->module_ws;

  /* Locate end of queue */

  while (q && q->n)
    q = q->n;

  if (!q) /* Queue was empty */
    q = new_q;
  else
    q->n = new_q; /* Update pointer on last queue entry */

  eh_debug (0, 4, "FOO", "Local    %3d.%3d FOO processing traffic at %p length %d", 
    device->net, device->local.stn,
    packet, length);

  /* Unlock */

  pthread_mutex_unlock(&(module->module_mutex));

  /* Wake the worker thread */

  pthread_cond_signal(&(module->module_cond));

  /* Exit */

  return;
}
```

## Worker thread example

```
void * foo_module_worker (void *d)
{
  struct __eb_device *device = (struct __eb_device *) d;
  struct __eb_device_module *module;
  struct __eb_packetqueue *q;
  struct __eb_econet_packet_aun *p, *reply;

  /* Get address of our module workspace */

  module = eb_device_get_data (d, "FOO");

  /* Check for failure - this should never fail! */

  if (!module)
  {
    eb_debug (0, 1, "FOO", "Local    %3d.%3d FOO module unable to get private worksapce address. Serious failure.", device->net, device->local.stn);
    return NULL;
  }

  /* Lock our mutex */

  pthread_mutex (&(module->module_mutex));

  /* Worker thread loop, sleeps on condition - use timedwait if you need to do periodic garbage collection or the like */

  while (pthread_cond_wait(&(module->module_cond), &(module->module_mutex)) == 0)
  {
    /* By here, pthreads will be re-acquired the mutex for you, so you can safely check the traffic queue */

    /* Process our traffic queue, whose head is in the module_ws pointer */
    
    q = (struct __eb_packetqueue *) module->module_ws;

    while (q)
    {
      struct __eb_packetqueue *q_tmp;

      /* Allocate a reply packet */

      reply = eb_malloc(__FILE__, __LINE__, "FOO", "Allocate reply packet", 33); /* Enough space for 12-byte header and 'Hello there, nnn.sss' and a carriage return */

      /* Set up the source, destination, traffic type, etc. */
      reply->p.srcnet = device->net; /* net num for our device */
      reply->p.srcstn = device->local.stn; /* Us */
      reply->p.dstnet = q->p.p.srcnet; /* Destination net is the source net of the incoming packet */
      reply->p.dststn = q->p.p.srcstn; /* Ditto station */
   
      reply->p.aun_ttype = ECONET_AUN_DATA; /* DATA packet type */
      reply->p.port = 0xC0; /* Reply on same port number */
      reply->p.ctrl = 0x80; /* Fixed ctrl byte value */

      /* Put the reply message in the data portion */
      
      snprintf(reply->p.data, 21, "Hello there, %d.%d%c", q->p.p.srcnet, q->p.p.srcstn, 0x0D);

      /* Send it off */

      eb_raw_send(device, reply, 21);

      /* Free up the incoming packet */

      eb_free (__FILE__, __LINE__, "FOO", "Free incoming traffic packet", q->p);

      /* Splice it off the queue */

      q_tmp = q;
 
      q = q->n;

      /* Free the packet queue entry */

      eb_free (__FILE__, __LINE__, "FOO", "Free incoming packetqueue entry", q_tmp);

    }

    /* Update the queue head */

    module->module_ws = q;

    /* End of loop, go back to sleep on the cond_wait above */

  }

  return NULL;
}
```
  
# Utility functions available within the bridge

(Work in progress)

## `eb_malloc` - Allocate memory

_Please_ do not just use `malloc()` or similar...

`void * eb_malloc (__FILE__, __LINE__, <module>, <description>, <size>)`

Never put anything but `__FILE__` and `__LINE__` as the first two parameters.
`<module>` is a string identifying the part of the bridge requesting memory; it needs to match what you use on `eb_free()` please.
`<description>` is text to describe what the allocation is for, for debug purposes. Note, no varargs apply here. E.g. "Storage for new packet".
`<size>` is the number of bytes requested.

Returns a pointer, or NULL if unsuccessful (though if unsuccessful, it is also possible it will exit the bridge because something must be pretty wrong.

The pointer will be to memory which has been `calloc()`ed, and thus zero'd.

## `eb_free` - Free allocated memory

_Please_ do not just use `free()`.

`void eb_free(__FILE__, __LINE__, <module>, <description>, <pointer>)`

Please _always_ use `__FILE__` and `__LINE__` as the first two parameters.
`<module>` and `<description>` correspond to the same parameters for `eb_malloc()` and are for debug purposes.
`<pointer>` is the memory to free. If you could, please, just stick to freeing memory that you allocated, instead of someone else, that would be helpful.

## `eb_module_register` - Register module on a device

Source code appears in `modules/econet-hpbridge-modules.c` for reference.

`struct __eb_device_module * eb_module_register (void * <device>, unsigned char * <module_name>, uint32_t <bytes>)`

Attach module named `<module_name>` (maximum 8 characters) to device `<device>` (which is a `struct __eb_device` but with a `void *` pointer, and allocate `<bytes>` private workspace (pointer stored in the `module_ws` field of the resulting `struct __eb_device_module`.

Returns NULL if the memory can't be allocated or something else goes wrong.

## `eb_module_deregister` - Deregister module from a device

Source code appears in `modules/econet-hpbridge-modules.c` for reference.

Removes the association created by `eb_module_register()` - but does not free the private workspace: that is something to be done in the module's `...exit()` function.

`void eb_module_deregister (void * <device>, struct __eb_device_module * <module>)`

`<device>` is a `struct __eb_device *` cast to `void *`.

Once completed, the `struct __eb_device_module` will no longer be valid, and the pointer to private workspace within it will be inaccessible.

## `eb_raw_send` - Send a packet into the bridge's routing system, and allocate a sequence number

`uint16_t eb_raw_send (struct __eb_device * <source_device>, struct __econet_packet_aun * <packet>, uint16_t <length>)`

Send the packet at `<packet>` from device `<source_device>`, having total packet length `<length>`. The return value is the number of bytes put on the input queue of the next hop device, but is conventionally ignored. `<device>` will be the device you are calling the function from. The bridge will work out the next available AUN sequence number for your packet and insert it. 

This is a wrapper round `eb_raw_send_with_callback()` which simply sets the callback parameters to NULL.

## `eb_raw_send_with_callback` - As `eb_raw_send` but registering a callback function for transmission statistics

`uint16_t eb_raw_send_with_callback (struct __eb_device * <device>, struct __econet_packet_aun * <packet>, uint16_t <length>, timing_callback_func <callback_function>, void * <callback_data>)`

Does the same as `eb_raw_send` but, when the packet has existed the bridge (e.g. onto an Econet or down a Trunk), the bridge will call `<callback_function>` (in the example below, `foo_module_callback`) with parameters as follows:

`void foo_module_callback (struct __econet_packet_aun * <packet>, struct __econet_packet_timings * <timings>, void * <device>, void * <callback_data>)`

`<packet>` is the packet transmitted - which can be identified, for example, by sequence number.
`<timings>` is described below.
`<device>` is the device that sourced the packet (but requires casting to `struct __eb_device *`).
`<callback_data>` is the pointer provided with that name to `eb_raw_send_with_callback`.

The `struct __econet_packet_timings` is defined in `econet-hpbridge.h` and contains nano-second timings for the phases of packet transmission on an Econet. If a particular field is 0 when you get the structure, that part of the transmission was inapplicable on the transmission device. Even on Trunks, etc., various fields get filled in even though the transmission is not on Econet, so that a "time from enqueue to leaving the bridge" can be calculated.

**Note:** Please _do not_ do anything which takes any appreciable time whilst in your callback function, because it is called in the critical path of device packet processing and will slow up traffic flow.

## `eb_module_get_data` - Obtain address of the module's private workspace on its parent device

Source code appears in `modules/econet-hpbridge-modules.c` for reference.

`struct __eb_device_module * eb_module_get_data (void * <device>, unsigned char * <module_name>)`

Looks up `<module_name>` in the list of modules registered with `<device>` and returns either the address of its corresponding `struct __eb_device_module` or NULL if not found.

# Safe-to-read parts of the `struct __eb_device`

The following fields in the `struct __eb_device` may safely be read. Anything else may well be volatile or is only readable under a lock that you shouldn't be taking!

| Field | Content |
|---|---|
| `config` | Configuration bits - but these will not have a useful meaning on a divert device |
| `net` | Network number of the device |
| `local.stn` | Station number of the divert device |
| `local.printers` | Static list of printers; NULL if none |
| `local.print_handler` | Filename of print handler |
| `local.fast_menu` | The *FAST menu definitions |
| `local.teletext_root` | Root directory of the teletext server's page storage, NULL if no teletext server |
| `local.teletext_hdr_broadcast` | 1 if the teletext server does header broadcasts |
| `type` | Will always be `EB_DEF_LOCAL` for a divert device |

But that really is about it.
  
  