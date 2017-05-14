This page is a work-in-progress summary of test results for various USB adapters.

For 802.11n and 802.11ac, the best speeds are obtained with adapters having at least 2x2 [MIMO] (https://en.wikipedia.org/wiki/MIMO) support (this might also be notated as 2T2R). 3x3 is even better, but those tend to be significantly more expensive.

Since there is a lot of information to summarize here, the following table summarizes the test results for each adapters. The "support level" is cumulative; e.g. level 3 implies 1 and 1.

| Support Level | Description |
| ------------- | ----------- |
| 0             | Not detected as a network device (e.g. no drivers) |
| 1             | Card is detected and functions as a WiFi client |
| 1.1           | Same as 1, but requires custom driver build |
| 2             | Master mode works (e.g. iwconfig [dev] mode master |
| 3             | Full hostapd support |
| 3.1           | Same as 3, but requires custom hostapd build |


| Adapter | 2.4Ghz | 5Ghz | External Antenna |
| ------------ | ----- | ------ | ---- | ---------------- |
| TP-Link [TL-WN725N](#tp-link-tl-wn725n) | Y | N | N |
| TP-Link [TL-WDN4200](#tp-link-tl-wdn4200) | Y | Y | N |
| TP-Link [TL-WN821N](http://www.tp-link.com/en/products/details/TL-WN821N.html) | Y | N | N |
| ANEWKODI [600Mbps Wifi](http://anewkodi.com/?product=network-adapter-usb-wi-fi-dongle-adapter-600mbps) | Y | Y | Y |
| Panda Wireless [PAU03](http://www.pandawireless.com/pandaUltra.htm) | Y | N | N |
| Premiertek [PT-8811AU](http://www.premiertek.net/products/networking/PT-8811AU.html) | Y | Y | N |
| D-Link [DWA-171](http://www.dlink.com/uk/en/products/dwa-171-wireless-ac-dual-band-usb-adapter) | Y | Y | N |
| Edimax [EW-7811Un](http://us.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/us/wireless_adapters_n150/ew-7811un/) | Y | N | N |
| Canakit [RPi WiFi](https://www.canakit.com/raspberry-pi-wifi.html) | Y | N | N | RT5370 |
| Detroit DIY [WiFi Dongle](http://detroit-electronics.com/Wifi_Adapter_Dongle_For_Raspberry_Pi/wifi-for-raspberry-pi-antenna) | Y | N | Y |
| EDUP [EP-AC1617](http://www.szedup.com/product-item/802-11ac-ac-dual-band-wifi-usb-adapter-new-design/) | Y | Y | N |
| EDUP [EP-MS1559](http://www.szedup.com/product-item/300m-wifi-adapter-antenna/) | Y | N | Y |


