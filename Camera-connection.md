


## /dev/video v4l2 file handle

Note: it's often easiest to use Python `picamera` than the lower-level programs that use `v4l2` directly.


To access the PiCamera via the Linux file handle `/dev/video0` the `v4l2` kernel module must be loaded.
Then, the PiCamera will literally appear as a file `/dev/video0`

I usually do this by adding to file `/etc/modules`
```
bcm2835-v4l2
```
and then the PiCamera will be always available as `/dev/video0` (after you reboot once)

