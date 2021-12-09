## Demo video outline

###Overview

The page describes the contributions and touchpoints for the AESD project and its demo video.

### Outline :

1. Briefly describing the project and its motivation

2. Sensor and HW set up

3. Demo the project

4. While Demo is running, walkthrough block diagram and code

5. Show the scanned image on LCD once the demo completes. 

### Challenges:

1. Removing the dependency of WiringPi library

2. Build failure when linux-tools-gpio option was set in the Device drivers under kernel options of make menuconfig terminal. This took a ehile to realize and revert to fix the build error.

3.Sending direct integer values over ssh was not successful. The whole buffer had to be converted to a string to be transmitted over the socket.

### Lessons learned:

1. Buildroot custom image

2. Interfacing components with GPIO capabilities to generate the custom image

## Demo video link

[Link to demo video](https://drive.google.com/file/d/1sX2ox3o0TWFlJiuCQI57radafTuEK_u1/view?usp=sharing)
