# Introduction

With v2.2 comes a system by which modules can be added to the HPB to provide server functionality. In brief, a module:

* Is given a name, up to 8 characters, which is reported by the `FindServer` protocol handler
* Is initialized by the HPB on a given virtual server (divert) when a particular JSON key exists in the divert's JSON configuration
* Can be started automatically (or not), and can be started and stopped (e.g. by the `FAST` server - though at present the handler does not yet exist to do that: watch this space)
* Can register to receive traffic for one or more port numbers, and can inject traffic back into the bridge's packet queues
* Can register a call-back function which the bridge will call when a packet has been successfully transmitted, which is called with timing information on the packet transmission (e.g. how long it took to send the scout, receive the first ack, etc.)
* Can request, and use, private memory workspace, whose address is stored in the divert's device storage

**Note:** The main HPB modules (the `FS`, `PS`, `FindServer`, `Teletext`, `FAST` and `IPGW`) are not _yet_ converted to use this infrastructure, but that is intended to happen over time. In other words, don't try looking at the standard server infrastructure to see how all this works!

**Note:** This infrastructure is a new innovation and may change (e.g. function prototypes, requirements, etc.), though I will try to keep any changes to a minimum.

**Note:** Importantly, your module **must not** assume that it can read or modify data in the parent divert device's `struct __eb_device`. Some parameters are safe to read, but nothing will be safe for your module to write. A list of what you can try and read will be added here later.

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

There is a sample module called `HELLO` which implements a network "Hello, world!" function on port &C0. Any traffic sent to it will generate a data packet reply to the station containing the string `Hello, nnn.sss!` where `nnn` & `sss` are the network and station number from which the handler received the traffic. It is configured on a given divert station by including the key `hello-world` in the JSON configuration for the divert. There are no parameters, and so an empty object suffices. Its inclusion in `econet-hpbridge-modules.h` is by default commented out, however.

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
* * First, it creates a module registration structure of type `struct __eb_device_module` within the divert. That structure is defined as follows, each individual module having one of these structs in a linked list in the divert device's main storage:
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
* * The `module_name` and `module_ws` fields will be completed by the `eb_module_register` function. It will also initialize:
* * * `module_started` to 0
* * * `module_autostart` to 1 (so that when the divert device is initialized, it will start the module automatically, by calling its `...start()` function
* * * `module_mutex` (as an initialized mutex)
* * * `module_cond` (as an initialized condition)
* * The second function of the `eb_module_register()` function is to allocate private workspace of the size specified in its second parameter (which can be 0 if none is required). It will put the pointer to that workspace in the `module_ws` parameter.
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

  /* Register, and request 1k of private workspace */

  module = eb_module_register (device, "FOO", 1024);  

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


