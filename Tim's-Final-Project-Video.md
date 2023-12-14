# Overview

This page provide's an overview of Tim's contribution to the AESD Final Project Wildlife Detection/Identification

# Video Outline
See [Shorter Video Here (~6min)](https://drive.google.com/file/d/1x_zFgjcIZlug9Ix2e3BBBPyZOvIkB3wS/view?usp=sharing) (Sorry, went over time, tried going quick but had a lot to cover)  
Also welcome to check out a [Longer Video Here (~14min)](https://drive.google.com/file/d/1dWWuOb9hjwDe3lyV5xRzS7zj_FPd6wqK/view?usp=sharing) 

The video demonstrates:
* Setup of rpi w/ camera
* Starting the gstreamer server
* Capture images w/ camera
* Calculate difference between images
* Send difference image to server

## Challenges
My most difficult challenge when implementing this project were:
* Getting the imx219 to work on the buildroot build.
* Determining the optimal settings for pulling an object from the background
* Multitude of configuration issues
* Learning new tools/libraries

## Lessons Learned
The most important topics I learned from this project were:
* Way more familiar with buildroot
* Deeper understanding of linux systems
* There is way more to object detection than I initially thought

