g_altfs is a driver based on the [USB Gadget API for Linux](https://www.kernel.org/doc/htmldocs/gadget/index.html)
 
It aims to be an alternative to the gadgetfs driver but with better flexibility and control like
- easier device and/or endpoint reconfiguration
- forwarding USB events that are suppressed by gadgetfs
- communication through a single file descriptor

**Note: This project is under development and is not considered stable.**

**Todo:**
- Add asynchronous I/O operations
- More tests to increase stability

To compile the driver the following files need to be copied from the kernel tree:
- drivers/usb/gadget/gadget_chips.h
- drivers/usb/gadget/composite.c
- drivers/usb/gadget/config.c
- drivers/usb/gadget/epautoconf.c
- drivers/usb/gadget/usbstring.c