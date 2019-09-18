Embedded systems typically start themselves up when they're powered on.
For example, you don't have to type commands into your refridgerator, you just plug it in and it runs.
Likewise with security cameras, etc.

Two of the ways useful for prototyping to have a program or service start automatically are by using `cron` or configuring a `systemd` service--consider one of the methods below.

## Systemd 

Systemd can start services at bootup.
Users can define their own [systemd services](https://www.raspberrypi.org/documentation/linux/usage/systemd.md).

## Cron

Another approach is to use `cron`.

Example `crontab -e`:

Note: you need to include any PATH that you might need. At the top I put

```
PATH=/usr/bin:/bin:/home/pi/.local/bin
```
and then at the bottom

```
@reboot python3 /home/pi/code/myprogram.py /home/pi/data
```
