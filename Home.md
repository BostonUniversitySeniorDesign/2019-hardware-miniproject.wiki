This miniproject uses a Raspberry Pi Zero W with a PiCamera module to measure relative rate of cars passing by on a street or highway.

[![car detection](https://img.youtube.com/vi/GdZNIYrxxik/0.jpg)](https://www.youtube.com/watch?v=GdZNIYrxxik)

Click the image above to show the 
[motion vector signal](https://picamera.readthedocs.io/en/latest/recipes2.html#recording-motion-vector-data) 
from the PiCamera library.
The circle indicating the moving car(s) location and number of cars in the image are overlaid in post-processing onboard the Pi, using OpenCV and connected components algorithm.

However, this level of processing is not necessary for relative activity counts.
The motion data is a high SNR signal for stable camera platforms.
Cars normally travel in lanes -- a
[parallel 1-D](https://github.com/BostonUniversitySeniorDesign/2019-miniproject/wiki/Non-CV-ML-approaches)
problem!

Computer Vision and Machine Learning algorithms can be burdensome on a CPU like the Pi Zero W
Consider low-dimensional techniques exploiting the observational geometry--this is a first step to almost any remote sensing problem.
OpenCV or ML libraries are actually not needed for this problem.
The combination of facts below can be
[exploited](https://github.com/BostonUniversitySeniorDesign/2019-miniproject/wiki/Example-Data)
with the h.264 motion compression data output for example by the
[PiCamera library](https://picamera.readthedocs.io/en/release-1.13/api_array.html?highlight=motion#pimotionarray).

![FFT-based lane automobile detection](https://raw.githubusercontent.com/BostonUniversitySeniorDesign/2019-miniproject/master/examples/out.gif)


## Automobile characteristics

A couple things distinctive about traveling automobiles are that they are

* large -- the biggest things moving except perhaps for trains in most cases
* fast -- a lot faster than bicycles and pedestrians except in highly congested areas

## Spatial constraints

Let's assume the automobiles are restricted to a single lane within our field of view.
Assuming we're near at a highway interchange or intersection, automobiles tend to stay in their lane.
This fact can be exploited to reduce a 2-D spatial problem to a 1-D spatial problem per lane.

## Temporal constraints

Assume most of the time the automobiles are moving at a constant rate in the field of view (at least for a given block of time).
Perhaps we could eliminate the need to track individual cars if we make our sampling time (frames/second) slow enough so that most of the time, a particular automobile has passed out of the field of view before the next sample (image) is taken?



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
