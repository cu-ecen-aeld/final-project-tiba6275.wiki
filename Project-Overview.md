# Overview
The goal of this project is to develop a detection system capable of capturing images of and identifying wildlife. The motivation is twofold: I recently witnessed a black fox (fairly rare) in my driveway but wasn't able to capture an image of it before it fled in order to identify it manually (until later), and additionally would like to potentially track when each of my dogs have been let outside for bathroom breaks as one needs to be let out more frequently. I plan to get some experience using AI analytics to aid in the identification, as well as bluetooth for the communications. Considering this is an individual project, will focus first on object detection, then object identification, and finally communication as time permits.

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-tiba6275/assets/143976644/114258f0-77e8-4039-84cf-ffd64a76d04d)

# Target Build System
Buildroot

# Hardware Platform
The primary hardware for this project will be a Raspberry Pi Zero W, chosen for its size, sufficient processing power for image recognition tasks, onboard bluetooth, a camera that's relatively easy to integrate, and buildroot hardware support. The Raspberry Pi Camera Module will be used for capturing images or videos. The Bluetooth module will facilitate wireless communication, which I will connect to via cell phone, or data will be uploaded via the onboard wifi module and accessed indirectly. The hardware will all be sourced myself.

# Open Source Projects Used
OpenCV  
MQTT (Tentative)  

# Previously Discussed Content
- Components of aesdsocket,
- locking,
- sleeping, 
- timers, and 
- file IO

# New Content
- Aspects of computer vision (OpenCV) 
- IoT Communication (MQTT) 

# Shared Material
May reference earlier projects related to motion detection and/or camera usage on rpi, including: 
https://github.com/KhyatiSatta/final-project-KhyatiSatta/wiki/Project-Overview  
https://github.com/cu-ecen-aeld/final-project-vido2373/wiki/Project-Overview  
https://github.com/cu-ecen-aeld/final-project-IMNG7/wiki/Project-Overview  

# Source Code Organization
Buildroot Repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-tiba6275/](https://github.com/cu-ecen-aeld/final-project-tiba6275/)

Application code will be hosted in in a repository at [https://github.com/tiba6275/ecen5713-final-project/](https://github.com/tiba6275/ecen5713-final-project/)

# Schedule Page
[https://github.com/cu-ecen-aeld/final-project-tiba6275/wiki/Schedule](https://github.com/cu-ecen-aeld/final-project-tiba6275/wiki/Schedule)