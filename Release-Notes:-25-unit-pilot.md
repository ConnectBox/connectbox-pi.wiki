Thank you for participating in the first pilot of the next generation ConnectBox platform.

# Aims of this Pilot

Functionally, the ConnectBox aims to be a reasonable replacement for the TP-Link 3040/LibraryBox project.
The primary focus of this pilot is to determine the suitability of the hardware, software and operating system to this end.  This project brings together various off-the-shelf components as well as custom parts that form the ConnectBox product.

# Hardware Components

For this test, we have combined the following hardware items:

* FriendlyARM NanoPi NEO (256M RAM Model) ([Vendor page](http://www.friendlyarm.com/index.php?route=product/product&product_id=132))
* External USB WiFi Adapter (Ralink RT5372 Chipset) with high-gain antenna ([Vendor page](https://www.alibaba.com/product-detail/Ralink-RT5372-Chipset-USB-Wireless-Adapter_60377343002.html))
* Custom built daughterboard for the NanoPi NEO (named the `NEO USB HAT`) for adding an additional USB port and a voltage stabalizer for powering the board through the GPIO pins instead of the through the standard microUSB port.

# Software Components

On the software side, this project has created several microSD card images which provide the operating system and software. The ConnectBox runs Armbian Linux, a distribution based on the Ubuntu Xenial Long-Term Release. These images are designed for use with the Ralink RT5372 WiFi Chipset. The various images are:

* `Mainline (Icon-Only)`: This image uses the latest version of the Linux kernel (mainline) and is configured to serve media using the ConnnectBox Icon-Only web interface.
* `Mainline (Static-Site)`: This image uses the latest version of the Linux kernel (mainline) and is configured to serve a static web-site.
* `Legacy (Icon-Only)`: This image contains an older but more stable version of the Linux kernel (legacy) and is configured to serve media using the ConnnectBox Icon-Only web interface. While more the legacy kernel is more stable than Mainline, the drivers are older and may be less performant.

# Getting a ConnectBox Image

You can burn your own image of one of those listed above by downloading the image from here:
https://connectbox.technology/ConnectBoxImages/

If you are on Windows, you can also download from that link the program `Etcher` which will burn a *.img file to a microSD card. _Warning: all data on the target microSD card will be erased!_  Use the progam `7Zip` (http://www.7-zip.org/) to uncompress the *.tar.gz file into it's *.img file.

# Putting Content on the Connectbox

Media content can be accessed by the device in two ways. 

1. *External USB storage*: Using an external USB stick connected to the NEO USB HAT, place your files at the root level of the stick.  If you are using the Icon-Only web interface, you can create subfolders under the root directory and they will be shown in the interface.  Example:

```
USB1:
|
+-Video
| +-HD-Video
| +-SD-Video
|
+-Books
| +-Fiction
| +-Cooking
| +-Particle Physics
…
```

2. *Internal MicroSD*: Connect to the device and place the content under the `/media/usb0` directory.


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