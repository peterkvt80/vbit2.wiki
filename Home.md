#Welcome to the vbit2 wiki!
##Introduction#
VBIT2 together with raspi-teletext implements teletext generation on a Raspberry Pi. VBIT2 handles carousels using a timer for precise timing unlike simpler systems. It also handles all transmission flags so it can be used for subtitles, newsflash and header inhibit etc. It has a system to format various fields such as time into the header and rows. VBIT2 loads files into memory and plays them out from there so it has a very low CPU usage. It has a file monitor which can add, update, and delete pages from memory whenever the corresponding page file is changed. 

A page file must be in MRG tti format. VBIT2 takes page files and generates a teletext stream from them. A teletext stream is simply a stream of character data. If you are an experimenter, you can feed the stream into other software and hardware. VBIT2 can be compiled and run on Windows or Linux.

VBIT2 is a complete rewrite of vbit-pi-stream.

##Installing#
If you already have installed vbit-pi-stream as an auto starting program, you'll need to disable it.
    sudo update-rc.d -f vbit remove

Install Rasbian. The instructions here use the PIXEL version of Rasbian. Get your Pi online using WiFi or wired ethernet.
* Open a console window
* `cd /home/pi`
* `wget -N https://raw.githubusercontent.com/peterkvt80/vbit2/master/getvbit2`
* `sudo chmod +x getvbit2`
* `./getvbit2`