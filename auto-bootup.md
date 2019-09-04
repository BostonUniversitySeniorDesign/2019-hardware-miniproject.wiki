
## running unattended code

`cron` can be used to run code at bootup, or `/etc/rc.local`.

Example `crontab -e`:
Note: you need to include any PATH that you might need. At the top put

```sh
PATH=/usr/bin:/bin:/home/pi/.local/bin
```
and then at the bottom

```
@reboot python3 /home/pi/code/myprogram.py ~/data
```

To start a program and then disconnect while the code continues running, consider `screen`.