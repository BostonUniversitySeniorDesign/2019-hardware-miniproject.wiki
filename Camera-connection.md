To access the PiCamera via `/dev/video0` the `v4l2` kernel module must be loaded.
Then, the PiCamera will literally appear as a file `/dev/video0`

I usually do this by adding to file `/etc/modules`
```
bcm2835-v4l2
```
and then the PiCamera will be always available (after you reboot once)