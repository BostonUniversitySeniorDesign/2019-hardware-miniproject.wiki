Although the video data is ultimately processed on the Pi, to retrieve the video data files for your report and work with prototype code, it's useful to be able to access the video data files you may save as part of your code debugging.

SCP uses SSH to copy files between computers.
MacOS, Windows and Linux laptops have SCP built into the factory operating system.

The SCP syntax is like:

**recursively copy all files from a remote directory to my laptop**

```sh
scp -r host:directory .
```

## copy files from the Pi to laptop

Assuming the data was stored on the Pi under ~/data

```sh
scp -r pi@raspberrypi.local:~/data .
```

## copy files from laptop to Pi

Assuming the filename is foo.zip

```sh
scp foo.zip pi@raspberrypi.local:
```