# Welcome to the vbit2 wiki!
## Introduction
VBIT2 generates a raw teletext packet stream from a collection of teletext [[page files]]. It can be used in combination with [raspi-teletext](https://github.com/ali1234/raspi-teletext) to provide a teletext signal to a television using only a Raspberry Pi.

VBIT2 can also be used with Vbit hardware inserters via the [vbit-py](https://github.com/peterkvt80/vbit-py) driver.

VBIT2 can be compiled and run on Windows or Linux. VBIT2 has been tested on _Buster_ and _Bullseye_ Raspberry Pi OS.

## Installing
These instructions detail how to get a VBIT2 teletext system running on a Raspberry Pi and generating a teletext signal for your TV with raspi-teletext. 

Install Raspberry Pi OS as detailed at the [download page](https://www.raspberrypi.com/software/).

Get your Pi online using WiFi or wired ethernet.  
The first time you run your Pi it will guide you through setting the language and locale, and get you online.

### Installing VBIT2
An install script is provided to set things up for you. From a terminal or console window enter:

`source <(wget -O - https://raw.githubusercontent.com/peterkvt80/vbit2/master/getvbit2)`

This will download and compile the latest release of VBIT2, raspi-teletext, and start the [[VBIT2 configuration tool|Configuring services using vbit config]] to install a teletext service and set startup options.

There are a couple YouTube videos of people installing the system
* Detailed technical look with a few peeks under the hood. [NiksCave teletext install](https://www.youtube.com/watch?v=PQLhmKh1qI4)
* Shorter and entertaining guide for absolute beginners. [Tomodachisim534 teletext install](https://youtu.be/t8CNr6-9620)

If you already have an older version of VBIT2 installed, please follow the instructions on [[updating]].

### Video output
While you can install VBIT and raspi-teletext using HDMI, the teletext signal can only be decoded via (PAL) composite video on a compatible television.
When you want to switch from HDMI to running VBIT you first must switch off your Pi. Remove the HDMI cable and connect to your TV using the analogue video port instead and reboot. If you see half a line of flickering dots at the top of the screen you are trying to run VBIT in HDMI mode.

All original form-factor Raspberry Pi models are supported with an appropriate composite video cable. The Raspberry Pi Zero models can be used via their unpopulated composite video header connector/solder pads. The Raspberry Pi 400 keyboard computer cannot be used as it does not provide the required analogue video output.
