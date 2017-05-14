This page is a work-in-progress summary of test results for various USB adapters.

In selecting future adapters, the most important two attributes for selection should be MIMO support and well supported drivers for the target kernel (ideally native drivers based on the mac80211 framework)

For 802.11n and 802.11ac, the best speeds are obtained with adapters having at least 2x2 [MIMO] (https://en.wikipedia.org/wiki/MIMO) support (this might also be notated as 2T2R). 3x3 or 4x4 is even better, but those tend to be significantly more expensive.

# Adapter compatibility matrix:

Since there is a lot of information to summarize in the main table, the following tables are the keys for the right-hand compatibility columns:

| Operating System | Kernel Version | Board Tested | Key |
| ---------------- | -------------- | ------------ | --- |
| Armbian "legacy" | 3.4.113 | NanoPi Neo | A1 |
| Armbian "mainline" | 4.11.0 | NanoPi Neo | A2 |
| Raspbian | 4.4 | RPi 3 | R1 |

| Support Level | Description |
| ------------- | ----------- |
| 0             | Not detected as a network device (e.g. no drivers) |
| 1             | Card is detected and functions as a WiFi client |
| 1.1           | Same as 1, but requires custom driver build |
| 2             | Master mode works (e.g. iwconfig [dev] mode master |
| 3             | Full hostapd support |
| 3.1           | Same as 3, but requires custom hostapd build |


| Adapter | Bands | Antenna | Chipset |         |    OS   |          |
| ------- | ----- | ------- | ------- | ------- | ------- | -------- | 
| Mfr. & Model | Ghz | Int/Ext |  | A1 | A2 | R1 |
| [TP-Link TL-WN725N](http://www.tp-link.com/us/products/details/TL-WN725N.html) v2 | 2.4 | I | RTL8188EUS | ? | ? | ? |
| [TP-Link TL-WDN4200](http://www.tp-link.com/en/products/details/TL-WDN4200.html) | 2.4 + 5 | I | RT3573 | ? | ? | ? |
| [TP-Link TL-WN821N](http://www.tp-link.com/en/products/details/TL-WN821N.html) v5 | 2.4 | I | RTL8192EU | ? | ? | ? |
| [ANEWKODI 600Mbps Wifi](http://anewkodi.com/?product=network-adapter-usb-wi-fi-dongle-adapter-600mbps) | 2.4 + 5 | E | RTL8821AU | ? | ? | ? |
| [Panda Wireless PAU03](http://www.pandawireless.com/pandaUltra.htm) | 2.4 | I | RT3070 | ? | ? | ? |
| [Premiertek PT-8811AU](http://www.premiertek.net/products/networking/PT-8811AU.html) | 2.4 + 5 | I | RTL8811AU | ? | ? | ? |
| [D-Link DWA-171](http://www.dlink.com/uk/en/products/dwa-171-wireless-ac-dual-band-usb-adapter) | 2.4 + 5 | I | RTL8811AU | ? | ? | ? |
| [Edimax EW-7811Un](http://us.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/us/wireless_adapters_n150/ew-7811un/) | 2.4 | I | RTL8188CUS | ? | ? | ? |
| [Canakit RPi WiFi](https://www.canakit.com/raspberry-pi-wifi.html) | 2.4 | I | RT5370 | ? | ? | ? |
| [Detroit DIY WiFi Dongle](http://detroit-electronics.com/Wifi_Adapter_Dongle_For_Raspberry_Pi/wifi-for-raspberry-pi-antenna) | 2.4 | E | RT5370 | ? | ? | ? |
| [EDUP EP-AC1617](http://www.szedup.com/product-item/802-11ac-ac-dual-band-wifi-usb-adapter-new-design/) | 2.4 + 5 | I | RTL8812 | ? | ? | ? |
| [EDUP EP-MS1559](http://www.szedup.com/product-item/300m-wifi-adapter-antenna/) | 2.4 | E | RTL8192U | ? | ? | ? |


