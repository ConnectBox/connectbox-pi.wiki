This page is a work-in-progress summary of test results for various USB adapters.

In selecting future adapters, the most important two attributes for selection should be MIMO support and well supported drivers for the target kernel (ideally native drivers based on the mac80211 framework)

For 802.11n and 802.11ac, the best speeds are obtained with adapters having at least 2x2 [MIMO] (https://en.wikipedia.org/wiki/MIMO) support (this might also be notated as 2T2R). 3x3 or 4x4 is even better, but those tend to be significantly more expensive.

# Adapter compatibility matrix:

Since there is a lot of information to summarize in the main table, the following tables are the keys for the right-hand compatibility columns:

| Support Level | Description |
| ------------- | ----------- |
| 0             | Not detected as a network device (e.g. no drivers) |
| 1             | Card is detected and functions as a WiFi client (a requires custom driver)|
| 2             | Master mode works (e.g. iwconfig [dev] mode master  (b requires custom driver)|
| 3             | Full hostapd support  (c requires hostapd mods)|
| ex: 3abc      | Card works fully, but requires custom drivers for any functionality as well as a modified hostapd |

| Operating System | Kernel Version | Board Tested | Key |
| ---------------- | -------------- | ------------ | --- |
| Armbian "legacy" | 3.4.113 | NanoPi Neo | **A1** |
| Armbian "mainline" | 4.11.0 | NanoPi Neo | **A2** |
| Raspbian | 4.4 | RPi 3 | **R1** |

## Tested adapters:

| Adapter | Bands | Ant. | MIMO | Chipset |         |    OS   |          |
| ------- | ----- | ---- | ---- | ------- | ------- | ------- | -------- | 
| Mfr. & Model | Ghz | Int/Ext | nTnR |  | A1 | A2 | R1 |
| [ANEWKODI 600Mbps Wifi](http://anewkodi.com/?product=network-adapter-usb-wi-fi-dongle-adapter-600mbps) | 2.4 + 5 | E | ? | RTL8821AU | 0 | 0 | 0 |
| [Canakit RPi WiFi](https://www.canakit.com/raspberry-pi-wifi.html) | 2.4 | I | ? |  [RT5370](https://www.mediatek.com/products/broadbandWifi/rt5370) | 1 | 1 | 3 |
| [Detroit DIY WiFi Dongle](http://detroit-electronics.com/Wifi_Adapter_Dongle_For_Raspberry_Pi/wifi-for-raspberry-pi-antenna) | 2.4 | E | ? |  [RT5370](https://www.mediatek.com/products/broadbandWifi/rt5370) | 1 | 1 | 3 |
| [D-Link DWA-171](http://www.dlink.com/uk/en/products/dwa-171-wireless-ac-dual-band-usb-adapter) | 2.4 + 5 | I | ? |  [RTL8811AU](http://www.realtek.com/products/productsView.aspx?Langid=1&PNid=21&PFid=57&Level=5&Conn=4&ProdID=400) | 0 | 0 | 0 |
| [EDUP EP-MS1559](http://www.szedup.com/product-item/300m-wifi-adapter-antenna/) | 2.4 | E | ? |  RTL8192U | 1 | 1 | 3 |
| [Panda Wireless PAU03](http://www.pandawireless.com/pandaUltra.htm) | 2.4 | I | ? |  [RT3070](https://www.mediatek.com/products/broadbandWifi/rt3070) | 1 | 1 | 3 |
| [Premiertek PT-8811AU](http://www.premiertek.net/products/networking/PT-8811AU.html) | 2.4 + 5 | I | ? |  [RTL8811AU](http://www.realtek.com/products/productsView.aspx?Langid=1&PNid=21&PFid=57&Level=5&Conn=4&ProdID=400) | 0 | 0 | 0 |
| [TP-Link TL-WDN4200](http://www.tp-link.com/en/products/details/TL-WDN4200.html) | 2.4 + 5 | I | ? |  [RT3573](https://www.mediatek.com/products/broadbandWifi/rt3573) | 1 | 0 | 3 |
| [TP-Link TL-WN725N](http://www.tp-link.com/us/products/details/TL-WN725N.html) v2 | 2.4 | I | ? |  RTL8188EUS | 2 | 3 | 2 |
| [TP-Link TL-WN821N](http://www.tp-link.com/en/products/details/TL-WN821N.html) v5 | 2.4 | I | ? |  [RTL8192EU](http://www.realtek.com/products/productsView.aspx?Langid=1&PNid=21&PFid=48&Level=5&Conn=4&ProdID=369) | 0 | 0 | 0 |

## MIMO notes:

MIMO configuration is not always detailed by the manufacturer, but if the card supports 802.11n, it can be probably be assumed as follows:

| Advertised Speed @2.4Ghz | Probable MIMO configuration |
| ------------------------ | --------------------------- | 
| 150Mbit/s                | 1T1R                        |
| 300Mbit/s                | 2T2R                        |
| 450Mbit/s                | 3T3R                        |
| 600Mbit/s                | 4T4R                        |

Of course, marketing documents reflect ideal conditions - in practice, achievable TCP/IP data rates are about 25-30% of what is advertised. This appears to be a combination of poor driver support for wide channels and short guard intervals, as well as interference on 2.4Ghz in general.

A much more useful and detailed chart about data rates can be found on Wikipedia (see "Modulation and coding schemes" here: https://en.wikipedia.org/wiki/IEEE_802.11n-2009)

## Driver notes:

The Raspberry Pi was tested with gnab's [RTL8812AU](https://github.com/gnab/rtl8812au) driver installed, which seems to pick up quite a few chipsets that might otherwise not work with mainline kernels. Also, igor's [hostapd](https://github.com/igorpecovnik/lib/blob/next/bin/hostapd24.tgz) was installed over the default hostapd (see [this comment](https://github.com/gnab/rtl8812au/issues/6#issuecomment-71313850), and [this one](https://github.com/gnab/rtl8812au/issues/6#issuecomment-71318947) for details), without which hostapd didn't work with the RTL8812AU driver.
