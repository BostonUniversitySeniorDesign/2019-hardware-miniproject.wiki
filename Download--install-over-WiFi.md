You may need to install packages on the Pi, like Picamera, Numpy, and pip.
This can be done by at least briefly having the Pi connected to the Internet.
The Pi Zero W has only 2.4 GHz Wifi, so keep that in mind when configuring your phone or laptop hotspot.

use `sudo raspi-config`, select Network, and enter the Wifi network SSID and password. Keep in mind others could see this if they read your SD card contents.

## Create Wifi hotspot

This can be done on your phone or laptop.
Generally it's better on your laptop so you don't use too much phone mobile 4G data.

* Windows: under "mobile hotspot"
* MacOS: under "internet sharing"


## 802.1x WiFi

You can connect the Pi to Internet via a phone hotspot, USB-Ethernet adapter, or WiFi.
BU's 802.1x WiFi can be configured by editing `/etc/wpa_supplicant/wpa_supplicant.conf`.
However, using 802.1x with a Raspberry Pi is not recommended due to risks of others getting your BU login info, with which they could do anything.

```ini
network={
ssid="BU (802.1x)"

key_mgmt=WPA-EAP
pairwise=CCMP TKIP
eap=TTLS PEAP MSCHAPV2
identity="Your BU login"
password="your Kerberos Password: be aware others can read this file!"
phase2="auth=MSCHAPV2"
}
```

Note that anyone who finds your SD card would be able to read your BU Kerberos password, so I avoid using BU 802.1x WiFi with devices like the Raspberry Pi.

The BU Guest WiFi can be used by emailing `ithelp@bu.edu` with:

1. WiFi MAC address of Pi
2. that it's for ECE Senior Design