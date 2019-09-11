A micro-SD card is used for most Raspberry Pi's, including the Pi Zero W used for the miniproject.
At least 
[8 GB, Class 10 micro SD card](https://www.raspberrypi.org/documentation/installation/sd-cards.md)
is required--larger and faster SD cards are fine and help the Pi work better.

We don't have micro-USB hubs in the lab, and using the graphical desktop takes too many Pi CPU resources.
Thus we strongly recommend using [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/).

If you're not sure if the Pi is booting successfully, and it must fully boot for SSH etc. to work, consider using an HDMI monitor in the lab. You should see lots of text on the screen and a login prompt when it's done booting. If not, the operating system is probably not installed correctly. 

We generally advise **NOT to use "Noobs"** as it requires the graphical desktop.

## Making SD card

On MacOS and Linux, generally we use the `dd` program to 
[make the SD card](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).
On Windows, we generally use the balenaEtcher program to make the SD card.