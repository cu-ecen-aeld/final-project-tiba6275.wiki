# Overview
The goal of this project is to develop a detection system capable of capturing images of and identifying wildlife. The motivation is twofold: I recently witnessed a black fox (fairly rare) in my driveway but wasn't able to capture an image of it before it fled in order to identify it manually (until later), and additionally would like to potentially track when each of my dogs have been let outside for bathroom breaks as one needs to be let out more frequently. I plan to get some experience using AI analytics to aid in the identification, as well as bluetooth for the communications. Considering this is an individual project, will focus first on object detection, then object identification, and finally communication as time permits.  

![Updated Block Diagram](https://github.com/cu-ecen-aeld/final-project-tiba6275/assets/143976644/6e88b538-c239-45f9-9088-d014c10d38d1)  

# Target Build System  
Buildroot  

# Hardware Platform  
The primary hardware for this project was a Raspberry Pi Zero 2 W, chosen for its size, sufficient processing power for image recognition tasks, onboard wifi, a camera that's relatively easy to integrate, and buildroot hardware support. An imx219 Camera Module was be used for capturing images or videos. Data was be uploaded via the onboard wifi module to my Ubuntu machine. The hardware was all be sourced myself.  

# Open Source Projects Used  
OpenCV  
GStreamer  
CMake  

# Previously Discussed Content
- Components of aesdsocket,
- modules,  
- scripts,  
- threads, and  
- file IO  

# New Content
- Aspects of computer vision (OpenCV) 
- Media network communication (GStreamer) 

# Shared Material
[This](https://lists.buildroot.org/pipermail/buildroot/2023-March/666012.html) got me through the biggest hurdle I encountered throughout this project.  

# Source Code Organization
Buildroot Repository hosted at [https://github.com/cu-ecen-aeld/final-project-tiba6275/](https://github.com/cu-ecen-aeld/final-project-tiba6275/)

Application code hosted in in a repository at [https://github.com/tiba6275/ecen5713-final-project/](https://github.com/tiba6275/ecen5713-final-project/)

# Schedule Page
[https://github.com/users/tiba6275/projects/2/views/1](https://github.com/users/tiba6275/projects/2/views/1)  

# Future Work  
I'm satisfied with where I ended up as I assumed I probably wouldn't make it to the AI portion of my original plan, but I would love to get to that eventually.  

# Student Video Demo
[https://github.com/cu-ecen-aeld/final-project-tiba6275/wiki/Tim's-Final-Project-Video](https://github.com/cu-ecen-aeld/final-project-tiba6275/wiki/Tim's-Final-Project-Video)