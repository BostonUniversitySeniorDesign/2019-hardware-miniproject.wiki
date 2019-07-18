## Making SD card

We recommend extracting the .img file from the .zip file before burning to the SD card.
It should take up to about 15 minutes to write the SD card.


## Editing video

`ffmpeg` is a universal tool for editing and viewing video

* lossless video time cut: `ffmpeg -i raw.avi -ss 00:10 -c:v copy rawcut.avi`
* rotate video (lossy unless lossless codecs used): `ffmpeg -i raw.avi -vf "transpose=2" -c:v ffv1 rawrot.avi`

## sudo

In general with any operating system, one should not use Administrator or `sudo` unless they really need to.
The most typical case is `sudo apt install`.


## Headless X11

If you find yourself with an application that needs to have X11 running, even though you're not actually using a display with a device, virtual framebuffers can be a workaround:

1. install XVFB

   ```sh
   apt install xvfb
   ```
2. create a file ~/xvfb.sh:

   ```sh
   #!/bin/bash
   Xvfb :99 -screen 0 1024x768x16 &
   export DISPLAY=:99
   ```

Generating plots is expensive in CPU usage, so it's often something done "offline", after the data is captured to disk.