This page details the selection process for Atheros USB Wifi devices for the ConnectBox.

We will consider chipsets that meet the following criteria:

1. Drivers in the current linux kernel (including the staging tree). We want to avoid building and maintaining drivers
2. 802.11n support (not draft-n)
3. 2T2R (2x2:2) [MIMO](https://wikidevi.com/wiki/MIMO#802.11n)
4. USB form factor
5. Driver supporting AP (Master mode)
6. Currently available (and at a reasonable price)

**tldr; there are no atheros chipsets that currently meet these criteria**

# 1. Driver support in the current kernel

```
~/ExternalCode/linux-4.12-rc1 $ find drivers/net/wireless/ath -type d
drivers/net/wireless/ath
drivers/net/wireless/ath/ar5523
drivers/net/wireless/ath/ath10k
drivers/net/wireless/ath/ath5k
drivers/net/wireless/ath/ath6kl
drivers/net/wireless/ath/ath9k
drivers/net/wireless/ath/carl9170
drivers/net/wireless/ath/wcn36xx
drivers/net/wireless/ath/wil6210
```
# 2/3/4. 802.11n, 2T2R MIMO, USB form factor

## Kernel Drivers (Main Tree)

Mainly [WikiDevi Atheros](https://wikidevi.com/wiki/Atheros) (devices pre the 2011 merger with Quallcomm).  [WikiDevi Qualcomm Atheros](https://wikidevi.com/wiki/Qualcomm_Atheros) lists do not show any USB devices since the merger:

* ar5523: abg only. Exclude.
* ath10k: abgn. PCIe. Exclude.
* ath5k: [abg only](https://wikidevi.com/wiki/Ath5k). Exclude.
* ath6kl: abgn. inc 2x2:2 devices. SDIO. Exclude.
* ath9k: (a)bgn. 2x2:2. USB. *Candidate*
* carl9170: abgn ([draft-n](https://wireless.wiki.kernel.org/en/users/Drivers/carl9170). 2x2:2. USB. Exclude.
* wcn36xx: abgn. SoC. Exclude.
* wil6210: abgn. PCIe. Exclude.

# 5. Driver supporting AP (Master) Mode

## ath9k

[Supports AP mode](https://wireless.wiki.kernel.org/en/users/Drivers/ath9k)

# 6. Currently available (and at a reasonable price)

## ath9k

* ar7010 (a)bgn 2x2:2. [No devices post 2012](https://wikidevi.com/wiki/Special:Ask?title=Special%3AAsk&q=[[Chip1+model::~AR7010*]]+[[Chip2+model::~AR9287*]]&po=%3FInterface%0D%0A%3FForm+factor=FF%0D%0A%3FInterface+connector+type=USB+conn.%0D%0A%3FFCC+ID%0D%0A%3FManuf%0D%0A%3FManuf+product+model=Manuf.+mdl%0D%0A%3FVendor+ID%0D%0A%3FDevice+ID%0D%0A%3FChip1+model%0D%0A%3FChip2+model%0D%0A%3FSupported+802dot11+protocols=PHY+modes%0D%0A%3FMIMO+config%0D%0A%3FOUI%0D%0A%3FEstimated+year+of+release=Est.+year&eq=yes&p[format]=broadtable&order[0]=ASC&sort_num=&order_num=ASC&p[limit]=500&p[offset]=&p[link]=all&p[sort]=&p[headers]=show&p[mainlabel]=&p[intro]=&p[outro]=&p[searchlabel]=%E2%80%A6+further+results&p[default]=&p[class]=sortable+wikitable+smwtable), and it looks like big vendors like TP-Link have rebranded so I'm guessing these aren't available any longer. Also seems bundled with AR9280 but as [Wifi for TVs and other devices](https://wikidevi.com/wiki/Special:Ask?title=Special%3AAsk&q=[[Chip1+model::~AR7010*]]+[[Chip2+model::~AR9280*]]&po=%3FInterface%0D%0A%3FForm+factor=FF%0D%0A%3FInterface+connector+type=USB+conn.%0D%0A%3FFCC+ID%0D%0A%3FManuf%0D%0A%3FManuf+product+model=Manuf.+mdl%0D%0A%3FVendor+ID%0D%0A%3FDevice+ID%0D%0A%3FChip1+model%0D%0A%3FChip2+model%0D%0A%3FSupported+802dot11+protocols=PHY+modes%0D%0A%3FMIMO+config%0D%0A%3FOUI%0D%0A%3FEstimated+year+of+release=Est.+year&eq=yes&p[format]=broadtable&order[0]=ASC&sort_num=&order_num=ASC&p[limit]=500&p[offset]=&p[link]=all&p[sort]=&p[headers]=show&p[mainlabel]=&p[intro]=&p[outro]=&p[searchlabel]=%E2%80%A6+further+results&p[default]=&p[class]=sortable+wikitable+smwtable) (via USB)
* ar9374 abgn 2x2:2. [No devices seem to be available for purchase](https://wikidevi.com/wiki/Special:Ask?title=Special%3AAsk&q=[[Chip1+model::~AR9374*]]&po=%3FInterface%0D%0A%3FForm+factor=FF%0D%0A%3FInterface+connector+type=USB+conn.%0D%0A%3FFCC+ID%0D%0A%3FManuf%0D%0A%3FManuf+product+model=Manuf.+mdl%0D%0A%3FVendor+ID%0D%0A%3FDevice+ID%0D%0A%3FChip1+model%0D%0A%3FSupported+802dot11+protocols=PHY+modes%0D%0A%3FMIMO+config%0D%0A%3FOUI%0D%0A%3FEstimated+year+of+release=Est.+year&eq=yes&p[format]=broadtable&order[0]=ASC&sort_num=&order_num=ASC&p[limit]=500&p[offset]=&p[link]=all&p[sort]=&p[headers]=show&p[mainlabel]=&p[intro]=&p[outro]=&p[searchlabel]=%E2%80%A6+further+results&p[default]=&p[class]=sortable+wikitable+smwtable)