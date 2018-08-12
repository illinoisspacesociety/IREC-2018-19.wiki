## Overview
This is the page for a few of the different electronics and the softwares that we use too. If you click on the titles of things, it should usually bring you to a relevant website. If there are more than one, they will be listed below. 
## Hardware
### [Arduino](https://www.arduino.cc/)
Arduino is very very useful for a lot of smaller projects. I (this is Connor btw) personally don't think it has the capability to run controls for a rocket that is to be as large as the one for IREC. However, it could be a good little slave (look up slave/master control) to something like a Raspberry Pi. We will use them for now until we learn to offload processing to something like a full blown processor. 

Check out a bunch of the forums for it. It has a lot of ideas and answers to questions and issues you may encounter. It uses things called "breakout boards" for most cases and these are discussed more in the "Sparkfun" section. 

Also look at the [Common Arduino Problems](https://github.com/illinoisspacesociety/IREC-2018-19/wiki/Common-Arduino-Problems) page that we have set up on the wiki where we write about some common problems that we could have solved if we just looked at the forums or a youtube video. 
### [Sparkfun](https://www.sparkfun.com/)
Sparkfun is a really useful website with cheap breakout boards. These boards have a variety of sensors that are ready for use (as in you have to program for them, but once wired properly should work, no fiddling with other parts of an electronic circuit). 

Usually Sparkfun has the tutorials for the boards they are offering on the website, so make sure to look at those before giving up on getting something to work. They should also have documentation for the different sensors being used in case you want to make a custom PCB that integrates many sensors in one piece (like our own custom flight computer).
### [Adafruit](https://www.adafruit.com/)
Adafruit is literally the same thing as Sparkfun, just another supplier. Look here if Sparkfun is out of a certain part. 
### [Omega Engineering](https://www.omega.com/)
Omega has tons and tons of high quality sensors and data acquisition equipment but most of it is extremely expensive. Make these some of your final purchases if there's even enough money in the end to spend. Most of the time, this stuff isn't even worth it if you can't make other, cheap stuff work first, so make sure it WORKS before trying to use these parts. You don't need them yet. It's for lab work. Don't try yet. Please. 
### [National Instruments](http://www.ni.com/en-us.html)
National Instruments has a lot of data acquisition computer equipment. They also have a ton of tutorials covering the setup and operation of their equipment. Check out the [National Instruments How-To](https://github.com/illinoisspacesociety/IREC-Resources/blob/master/Electronics/Measurement_System_Build_Guide.pdf) for Data Acquisition Computers (DACs).
## Software
### [Arduino C](https://www.arduino.cc/reference/en/) and [C++](http://www.cplusplus.com/reference/)
Arduino C is not all too different from C++ so these two are included together. I will split this into two sections, one for resources for Arduino and one for C++. Remember, check online first, there is usually a library (bundle of software) out there already for something you want to do. Get used to just using other people's stuff. 
#### Arduino
* [Arduino Reference](https://www.arduino.cc/reference/en/)
* [Arduino IDE Download](https://www.arduino.cc/en/Main/Software)
* [Arduino Getting Started](https://www.arduino.cc/en/Guide/HomePage)
* [Arduino Tutorials Page](https://www.arduino.cc/en/Tutorial/HomePage)
* [Arduino Forum](https://forum.arduino.cc/)
#### C++
* [C++ Reference](http://www.cplusplus.com/reference/)
* [Pretty Good C++ Tutorial, there's tons of them if you dont like this one](https://www.tutorialspoint.com/cplusplus/index.htm)
* [Online C++ Programmer and Compiler, also has tutorials here](https://www.onlinegdb.com/online_c++_compiler)
### Bash Terminal and Git
Using the terminal (on Linux) or the command line (on Windows) is pretty important for working with a bunch of folders and files, makes it easier on you. Git is also how you interact with the Github. All of these are used by large companies, or variations on this process. So get used to them. 
#### Bash/Command Line Tutorials
* [Linux Bash Tutorial](https://ryanstutorials.net/linuxtutorial/)
* [Linux Bash Codeacademy](https://www.codecademy.com/learn/learn-the-command-line)
#### Git Tutorials
* [Git from Codeacademy](https://www.codecademy.com/learn/learn-git)
* [Simple Git Guide on Website](http://rogerdudler.github.io/git-guide/)
* [Git+Github Youtube Tutorial](https://www.youtube.com/watch?v=SWYqp7iY_Tc&t=3s)
### [Perfectflite](http://www.perfectflite.com/Download.html)
Perfectflite is a software for taking the data off the Stratologger altimeters.
### [Telemetrum](https://altusmetrum.org/TeleMetrum/)
Telemetrum and the AltOS software are the other brand of altimeters we use. It has GPS and a few other nicer features than just the stratologger altimeters. 
### [Atom](https://atom.io/)
Atom.io is a software editor with tons of supported environments. It also has github integration (though I have found it easier to not use it, just keep it separate). There are plenty of other things it can do than just that, explore it. 
### [Rocket Propulsion Analysis](http://propulsion-analysis.com/index.htm)
This is a super useful tool for getting all the basic parameters of a rocket engine. This includes stagnation temps and pressures, true flame temperatures, enthalpies, entropies, yada yada, just check it out for yourself. The demo version supplies plenty of information, and can even do dimensioning for you, so it isn't necessary to buy the full version as long as you know what you are doing. Also check out the theory [here](http://w.lpre.de/theory.htm).
### Simulink
### Labview
## General Resources

### [Previous Page](https://github.com/illinoisspacesociety/IREC-2018-19/wiki)