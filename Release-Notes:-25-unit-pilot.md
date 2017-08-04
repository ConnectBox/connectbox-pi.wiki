Thank you for participating in the first pilot of the next generation ConnectBox platform.

# Aims of this Pilot

The ConnectBox aims to be a an improvement to the LibraryBox project running on the TP-Link 3040. The project has been driven primarily by the loss of the TP-Link hardware as a platform in response to changes in government regulations of wireless devices, and secondarily by the desire for a lower cost and more flexible platform.

The primary focus of this pilot is to determine the suitability of the hardware, software and operating system to this end.  This project brings together both off-the-shelf and custom components to form the ConnectBox product.

# Hardware Components

For this test, we have combined the following hardware items:

* FriendlyARM NanoPi NEO (256M RAM Model) ([Vendor page](http://www.friendlyarm.com/index.php?route=product/product&product_id=132))
* External USB WiFi Adapter (Ralink RT5372 Chipset) with high-gain antenna ([Vendor page](https://www.alibaba.com/product-detail/Ralink-RT5372-Chipset-USB-Wireless-Adapter_60377343002.html))
* Custom built daughterboard for the NanoPi NEO (named the `NEO USB HAT`) for adding an additional USB port and a voltage stabalizer for powering the board through the GPIO pins instead of the through the standard microUSB port. [NEO USB HAT GitHub Page](https://github.com/ConnectBox/neo-usb-hat)

# Software Components

The ConnectBox runs Armbian Linux, a distribution based on the Ubuntu Xenial Long-Term Release. During this pilot we are evaluating two versions of the Linux kernel for performance, stability, compatibility and battery life:

* The “mainline” kernel is a current (4.11) linux kernel, has battery life and performance improvements but has not been as heavily tested.
* The “legacy” kernel is an older (3.4) linux kernel, which is more stable but has older drivers and lacks some of the recent kernel improvements.

# Device Security

The images for this pilot are *not locked down*. The device ships with the following Unix user accounts:

```
Username: root
Password: box
```

```
Username: box
Password: box
```

These credentials should be changed if the device is being operated in a public area.

The Operating System was fully patched when images were created (14-18th July 17). Consider further updates (apply with standard Ubuntu tools) depending on your situation.

The intended listening services on this device are:

* ssh (ethernet and wifi interfaces)
* http (ethernet and wifi interfaces)

# Getting a ConnectBox Image

This project has created several microSD card images which provide the operating system and software. These images are designed for use with the Ralink RT5372 WiFi Chipset. The various images are:

* **Mainline (Icon-Only)**: This image uses the mainline kernel and is configured to serve media using the ConnnectBox Icon-Only web interface.
* **Mainline (Static-Site)**: This image uses the mainline kernel and is configured to serve a static web-site.
* **Legacy (Icon-Only)**: This image legacy kernel and is configured to serve media using the ConnnectBox Icon-Only web interface.

You can burn your own image of one of those listed above by downloading the image from here:
https://connectbox.technology/ConnectBoxImages/

If you are on Windows, you can also download from that link the program `Etcher` which will burn a `*.img` file to a microSD card. _Warning: all data on the target microSD card will be erased!_  Use the program [7Zip](http://www.7-zip.org/) to uncompress the `*.tar.gz` file into it's `*.img` file.

# Interface Modes

The ConnectBox can be configured to serve media using an Icon-only interface or to serve a static web-site. Both modes are available, and the administrator can switch modes at any time.

## Icon-only

The icon-only interface is a _Finder_/_Explorer_ file browser ([demo](https://demo.connectbox.org)) supporting UTF-8 directory and file names. The presentation of files and directories within the interface can be changed. See: [Administering content](https://github.com/ConnectBox/connectbox-pi/blob/master/docs/administration.md#content) . Presentation and playback of files is performed using built-in browser capabilities e.g. browser audio and video controls and PDF plugins.

## Static-site

In static-site mode, the ConnectBox serves a website using it's nginx web server. The nginx configuration is quite minimal - no dynamic server-side capability (php, cgi etc) is active. As this is a standard nginx v1.10 instance, it is possible to change the nginx configuration by directly editing the nginx configuration under `/etc/nginx`

## Switching between Icon-only and Static-site mode

1. Login to the ConnectBox over ssh.
2. Become root.
3. To activate icon-only mode, run: `ln -sf /etc/nginx/sites-available/connectbox_icon-only.conf /etc/nginx/sites-enabled/connectbox_interface.conf`
3. To activate static-site mode, run: `ln -sf /etc/nginx/sites-available/connectbox_static-site.conf /etc/nginx/sites-enabled/connectbox_interface.conf` 
4. Reload nginx: `systemctl reload nginx`

# Putting Content on the ConnectBox

Media content can be accessed by the device in two ways. 

1. **External USB storage**: When using external USB storage (connected to the NEO USB HAT), place your files at the root level of the storage. If you are using the Icon-Only web interface, you can create subfolders under the root directory and they will be shown in the interface. If you are running in static-site mode, place your `index.html` file in the root directory of the USB storage. Example:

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

or

```
USB1:
|
+ favicon.ico
+ index.html
+-assets
| +-header.png
| +-logo.png
| +-large_funny_cat_sitting_in_tiny_box.jpg
+-css
| +-site.css
+-js
| +-jquery.js
…
```

2. *Internal MicroSD*: Place the content under the `/media/usb0` directory, using an equivalent structure to the external storage described above e.g. in static-site mode, put your `index.html` at `/media/usb0/index.html`

# Administration

The ConnectBox has a separate administration interface. Once you have joined the wifi network, it can be accessed as http://&lt;connectbox-hostname&gt;/admin/

```
Username: admin
Password: connectbox
```

The admin interface can be used to change the WiFi SSID and channel, the system hostname and perform operations like system restart and ejection of external USB storage. [Reference Documentation]( https://github.com/ConnectBox/connectbox-pi/blob/master/docs/administration.md) is available.

# Known Issues

* Toggling Icon-Only and Static-site requires shell access [Issue #127](https://github.com/ConnectBox/connectbox-pi/issues/127)
* Ethernet MAC address changes on each reboot (Mainline only): [Issue #124](https://github.com/ConnectBox/connectbox-pi/issues/124)
* Standard Operating System folders on USB storage are not hidden in Icon-only interface: [Issue #118](https://github.com/ConnectBox/connectbox-pi/issues/118)
* Android devices are not presented with a Captive Portal screen to guide them to content [Issue #89](https://github.com/ConnectBox/connectbox-pi/issues/89)
* Setting WiFi TX Power is disabled in the Admin interface [Issue #40](https://github.com/ConnectBox/connectbox-pi/issues/40)

# Reporting Bugs & Submitting / Suggestions

Submit your bug reports, feedback, and suggestions to: http://feedback.connectbox.technology/