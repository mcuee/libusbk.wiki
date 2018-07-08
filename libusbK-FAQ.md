Welcome to the libusbk FAQ page!

libusbk document: http://libusbk.sourceforge.net/UsbK3/index.html

= Frequently Asked Questions =

== libusb-win32, libusbK and libusb project ==

Unlike libusb which is a cross-platform project, libusb-win32 and libusbK project are both Windows only project.

libusb-win32 project includes libusb0.sys (Windows WDM kernel driver in device driver mode or filter driver mode) and libusb0.dll (libusb-win32 API, library). libusb-win32 API is a superset of the libusb-0.1 API supported by libusb-compat. libusb0.dll supports device using libusb0.sys and libusbK.sys.

libusbK projects includes libusbk.sys (Windows KMDF kernel driver) and libusbK.dll (libusbK API, library). libusbK API is Windows only and libusbk.dll supports device using libusbK.sys, libusb0.sys and WinUSB.

libusb Windows backend can support device using libusbK.sys (and libusb0.sys driver -- not recommended due to issues) through libusbk.dll provided by libusbK project. If libusbk.dll is present, it will use libusbK.dll as the intermediate library to support device using WinUSB driver. If libusbK.dll is not present, then it will directly talk to device using WinUSB using WinUSB API. libusb Windows also supports device using generic HID driver or usbdk driver.

== Getting help ==

=== How can I get help? What is the best practice to describe my issues? ===

All libusbK related questions and issues may be posted to the libusb-win32-devel mailing list.

Subscribing to the list:
Before posting, you must subscribe to receive e-mails from the mailing list. 

Subscribe: 
https://lists.sourceforge.net/lists/listinfo/libusb-win32-devel

Posting to the list:
Once subscribed, send your message to the mailing list e-mail address. 
Email: libusb-win32-devel@lists.sourceforge.net

Note:
When you send an e-mail to the list, it must come from the e-mail address you subsribed with.

== Running libusbk ==

=== Does libusbk support USB 3.0? ===
Yes (as long as the underlying OS supports USB 3.0 too). Windows XP, Vista and Windows 7 need vendor driver to support USB 3.0. Windows 8/10 and later have native USB 3.0 support.


----
<center>[[CC_BY-SA.png|link=http://creativecommons.org/licenses/by-sa/3.0/]]</center>
