# Welcome to the vbit2 wiki!
## Introduction
VBIT2 together with raspi-teletext implements teletext generation on a Raspberry Pi. VBIT2 handles carousels using a timer for precise timing unlike simpler systems. It also handles all transmission flags so it can be used for subtitles, newsflash and header inhibit etc. It has a system to format various fields such as time into the header and rows. VBIT2 loads files into memory and plays them out from there so it has a very low CPU usage. It has a file monitor which can add, update, and delete pages from memory whenever the corresponding page file is changed. 

A page file must be in MRG tti format. VBIT2 takes page files and generates a teletext stream from them. A teletext stream is simply a stream of character data. If you have Vbit hardware you can feed the stream into vbit-py. Experimenters can feed the stream into other software and hardware. VBIT2 can be compiled and run on Windows or Linux. VBIT2 has been tested on Stretch and Buster Rasbian.

While you can install VBIT using HDMI, it can only run correctly on composite video. When you want to run VBIT you must switch off. Remove the HDMI cable and connect to your TV using the analogue video port instead and reboot. If you see half a line of flickering dots at the top of the screen you are trying to run VBIT in HDMI mode.

## Installing
These instructions details how to get Teefax running on a Raspberry Pi. Teefax is a teletext service informally run by a number of contributors. The software that this uses is VBIT2 together with raspi-teletext. 

Install a recent version of Raspbian as detailed at the [download page](https://www.raspberrypi.org/downloads/raspbian/) . Either Raspbian or start with NOOBS and ask it to install Raspbian.
Get your Pi online using WiFi or wired ethernet.  
The first time you run your Pi it will guide you through setting the language and locale, and get you online.

### Installing a basic Teefax system
This installs VBIT2 and Teefax pages.
* Open a console window (Click on the Terminal icon in the menu bar)
* `cd /home/pi`
* `wget -N https://raw.githubusercontent.com/peterkvt80/vbit2/master/getvbit2`
* `sudo chmod +x getvbit2`
* `./getvbit2`
This process puts a few useful scripts in the /home/pi directory  
You can start the system manually by typing `./vbit2.sh start`  
You can get the Teefax updates by typing `./updatePages.sh`

### Pi4 video out

If you have a Pi4 you need to add another line to config.txt. Note that this will slow your Pi down so when you are not using teletext you should disable this. Type in "raspi-config" to get to the settings page. Enable PAL output and video out.

Also, raspi-teletext doesn't seem to support Pi4 so it won't generate teletext unless it has been fixed. Sorry.

sudo nano /boot/config,txt
```
enable_tvout=1
```
  
### Making VBIT2 start automatically

Create a file called `/etc/systemd/system/vbit2.service` that contains

```
[Unit]
Description=VBIT2 Teletext Service
[Service]
ExecStart=/home/pi/vb2
[Install]
WantedBy=multi-user.target
```
Then enable vbit2 to start as a service.

* `sudo systemctl enable vbit2`

You can also start the server with these commands
* `sudo systemctl start vbit2`

In theory you can also stop the server, but I haven't worked out this bit yet so it won't work
* `sudo systemctl stop vbit2`

If you don't get a composite video signal make sure that you enable sdtv and disable hdmi_force_hotplug.
```
sudo nano /boot/config.txt
```
Make sure that you have this line uncommented
```
sdtv_mode=2
```
and also comment out this line which NOOBS might add at the end of the file
```
#hdmi_force_hotplug=1
```


### Poll for Teefax pages every two minutes
Keep your Teefax pages up to date. Pages in the /home/pi/teletext folder are kept current by polling the Teefax server every two minutes. If there are any changes to pages then these are downloaded. So any changes will take no more than two minutes to get through.
Edit the cron job (If it asks you to select an editor, press 2 to select nano)  
    `sudo crontab -e`  
Add this line to the end. It updates the pages every 2 minutes:  
    `*/2 * * * * /home/pi/updatePages.sh >/dev/null 2>&1`