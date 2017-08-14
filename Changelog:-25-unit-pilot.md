# 20170815

This is a mainline-only release. Separate static-site and icon-only images are now unnecessary as the mode can be toggled via the admin interface. The image defaults to icon-only.

This release includes the re-written icon-only interface.

## Resolved

* Standard Operating System folders on USB storage are not hidden in Icon-only interface: [Issue #118](https://github.com/ConnectBox/connectbox-pi/issues/118)

## Known Issues

* Ethernet MAC address changes on each reboot (Mainline only): [Issue #124](https://github.com/ConnectBox/connectbox-pi/issues/124)
* Updating Wifi Channel or SSID via admin interface while on Wifi reports an error (though update is successful) [Issue #156](https://github.com/ConnectBox/connectbox-pi/issues/156)
* Android devices are not presented with a Captive Portal screen to guide them to content [Issue #89](https://github.com/ConnectBox/connectbox-pi/issues/89)
* Setting WiFi TX Power is disabled in the Admin interface [Issue #40](https://github.com/ConnectBox/connectbox-pi/issues/40)


# 20170809

This is a mainline-only release.
Separate static-site and icon-only images are now unnecessary as the mode can be toggled via the admin interface. The image defaults to icon-only.

## Resolved

* Wifi was not operating in 802.11n mode.
* Linux desktops could not connect to the web interface using the default ConnectBox hostname
* Toggling Icon-Only and Static-site mode requires shell access (this is now an option in the admin interface)

## Newly Found

* Updating Wifi Channel or SSID via admin interface while on Wifi reports an error (though update is successful) [Issue #156](https://github.com/ConnectBox/connectbox-pi/issues/156)

## Known Issues

* Ethernet MAC address changes on each reboot (Mainline only): [Issue #124](https://github.com/ConnectBox/connectbox-pi/issues/124)
* Standard Operating System folders on USB storage are not hidden in Icon-only interface: [Issue #118](https://github.com/ConnectBox/connectbox-pi/issues/118)
* Android devices are not presented with a Captive Portal screen to guide them to content [Issue #89](https://github.com/ConnectBox/connectbox-pi/issues/89)
* Setting WiFi TX Power is disabled in the Admin interface [Issue #40](https://github.com/ConnectBox/connectbox-pi/issues/40)

# 20170714

Initial release

## Known issues

* Toggling Icon-Only and Static-site requires shell access [Issue #127](https://github.com/ConnectBox/connectbox-pi/issues/127)
* Ethernet MAC address changes on each reboot (Mainline only): [Issue #124](https://github.com/ConnectBox/connectbox-pi/issues/124)
* Standard Operating System folders on USB storage are not hidden in Icon-only interface: [Issue #118](https://github.com/ConnectBox/connectbox-pi/issues/118)
* Android devices are not presented with a Captive Portal screen to guide them to content [Issue #89](https://github.com/ConnectBox/connectbox-pi/issues/89)
* Setting WiFi TX Power is disabled in the Admin interface [Issue #40](https://github.com/ConnectBox/connectbox-pi/issues/40)