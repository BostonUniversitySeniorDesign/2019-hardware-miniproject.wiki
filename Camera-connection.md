The Python3 [picamera](https://picamera.readthedocs.io/)
 module is an easy way to get data into Python for further processing and storage.
I strongly recommend recording a snippet of video (say, 15 to 30 or 60 seconds or so) and then processing that on the Pi *after the camera recording stops*.
The Pi Zero CPU may drop video frames if you try to process data while simultaneously recording, as the Pi Zero has a single-core CPU.
An example of recording video that has worked for us is in [CaptureVideo.py:capture()](https://github.com/BostonUniversitySeniorDesign/2019-hardware-miniproject/blob/master/CaptureMotion.py).


## /dev/video v4l2 file handle

Note: it's often easiest to use Python `picamera` than the lower-level programs that use `v4l2` directly.


To access the PiCamera via the Linux file handle `/dev/video0` the `v4l2` kernel module must be loaded.
Then, the PiCamera will literally appear as a file `/dev/video0`

I usually do this by adding to file `/etc/modules`
```
bcm2835-v4l2
```
and then the PiCamera will be always available as `/dev/video0` (after you reboot once)

