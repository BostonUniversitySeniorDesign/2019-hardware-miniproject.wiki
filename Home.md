The 2019 miniproject involves taking readings from a sensor on an IoT device, processing the data onboard the IoT device and sending data to a cloud service for plotting/viewing.
This miniproject uses a Raspberry Pi Zero W with a PiCamera module to count cars passing by on a street or highway.
We show examples of uploading data to Azure IoT.
Feel free to use another cloud service if you prefer.

[![car detection](https://img.youtube.com/vi/GdZNIYrxxik/0.jpg)](https://www.youtube.com/watch?v=GdZNIYrxxik)

Click the image above to show a video of the motion signal from the PiCamera library.
The circle indicating the moving car(s) location and number of cars in the image are overlaid in post-processing onboard the Pi, using OpenCV and connected components algorithm.
However, even this level of processing isn't necessary for relative activity counts.
The motion data is a high SNR signal for stable camera platforms.
Cars normally travel in lanes -- a
[parallel 1-D](https://github.com/BostonUniversitySeniorDesign/2019-miniproject/wiki/Non-CV-ML-approaches)
problem!

## Motivation

Many cites and localities are interested in improving public health by encouraging larger proportions of bicycles, scooters, walking and mass transportation vs. automobiles.
According to
[WHO 2016](http://maps.who.int/airpollution/),
92% of the world's population lives in areas with air pollution exceeding WHO limits.
One way to understand sources/trends driving local air pollution is by monitoring vehicle traffic vs. time.

Having an inexpensive sensor that could be stuck almost anywhere is useful.
It's also useful to have a low cost sensor.
An IMX219 camera module is offered for about $8 on Alibaba, and the Raspberry Pi Zero W is widely available for $5.
A small 1200 mW solar panel and 5000 mAh battery is available for about $10, so for about $25 in quantity, one might have a widely deployed traffic activity monitor based on the Raspberry Pi Zero W.

This project aims to count automobiles (trucks, cars) over time on city streets near the University.
This project assumes the student will know how to use essential terminal-based programs including `ssh`.

## Assumptions

Due to the limited time for this project, we make simplifying assumptions:

* The system can work only during daylight hours or alternatively night as the algorithms may differ from day to night
* System need only work in one location with a good street/highway view
* a good weather day (no rain, fog etc.)
