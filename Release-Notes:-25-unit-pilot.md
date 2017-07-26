Thank you for participating in the first pilot of the next generation ConnectBox platform.

# Aims of this Pilot

The primary focus of this pilot is to determine the suitability of the hardware and operating system to meeting the goals of creating a device that is functionally a reasonable replacement to the TP-Link 3040/LibraryBox project.  This project brings together various off-the-shelf components as well as custom parts that form the ConnectBox product.

# Hardware Components

For this test, we have combined the following hardware items:

* FriendlyARM NanoPi NEO (256M RAM Model) [Vendor page](http://www.friendlyarm.com/index.php?route=product/product&product_id=132)
* External USB WiFi Adapter (Ralink RT5372 Chipset) with high-gain antenna [Vendor page](https://www.alibaba.com/product-detail/Ralink-RT5372-Chipset-USB-Wireless-Adapter_60377343002.html)
* Custom created NEO daughterboard (named the `NEO USB HAT`) for adding an additional USB port and a voltage stabalizer for powering the board through the GPIO pins instead of the through the standard microUSB port.

# Software Components

On the software side, this project has created several microSD card images which provide the operating system and software. The system runs Armbian Linux, a distribution based on the Ubuntu Xenial Long-Term Release. These images are designed for use with the Ralink RT5372 WiFi Chipset. The various images are:

* `Mainline (Icon-Only)`: This image contains the latest version of the Linux kernel (mainline) as well as being configured to use the ConnnectBox Icon-Only web interface.
* `Mainline (Static-Site)`: This image contains the latest version of the Linux kernel (mainline) as well as being configured to use whatever index.html file that is at the root of the web server.
* `Legacy (Icon-Only)`: This image contains an older but more stable version of the Linux kernel (legacy) as well as being configured to use the ConnnectBox Icon-Only web interface. While more stable than Mainline, the drivers are older.

# Getting a ConnectBox Image

You can burn your own image of one of those listed above by downloading the image from here:
https://connectbox.technology/ConnectBoxImages/

If you are on Windows, you can also download from that link the program `Etcher` which will burn a *.img file to a microSD card. _Warning: all data on the target microSD card will be erased!_  Use the progam `7Zip` (http://www.7-zip.org/) to uncompress the *.tar.gz file into it's *.img file.

# Putting Content on the Connectbox

Media content can be accessed by the device in two ways. 

1 `External USB storage`: Using an external USB stick connected to the NEO USB HAT, place your files at the root level of the stick.  If you are using the Icon-Only web interface, you can create subfolders under the root directory and they will be shown in the interface.  Example:

USB1:
|
+-Video
| +-HD-Video
| +-SD-Video
|
+-Books
| +-Fiction
| +-Cooking
...

2 Internal MicroSD (put content under /media/usb0)

* External USB storage
* Internal MicroSD (put content under `/media/usb0`)

# Interface Modes

* Icon-only
* Static-site

Switching between the two

# Administration



tbc.
Reference https://github.com/ConnectBox/connectbox-pi/blob/master/docs/administration.md


# Known Issues

tbc

# Reporting Issues

tbc

# Feature Requests

tbc