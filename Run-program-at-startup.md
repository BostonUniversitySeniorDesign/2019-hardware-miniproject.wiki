Systemd can start services at bootup.
Users can define their own [systemd services](https://www.raspberrypi.org/documentation/linux/usage/systemd.md).

Another approach is to use `cron` can be used to run code at bootup.


Example `crontab -e`:

Note: you need to include any PATH that you might need. At the top I put

```
PATH=/usr/bin:/bin:/home/pi/.local/bin
```
and then at the bottom

```
@reboot python3 /home/pi/code/myprogram.py /home/pi/data
```
