# Notes
This section contains other information that you might need.
## Video Connection
The video signal is presented different by each variety of Pi. The most common is the four pole mini jack. For this you would use a "3.5 mm Jack Plug to 3 x RCA/Phono Plug Video Lead" as is sold for Camcorder/Ipad etc. Please note that the lead colours are often swapped. While yellow is intended for video, many cables will bring the video out on the red lead, so try all the leads if it doesn't work.

If you have an original Pi then all you need is a phono cable as it is fitted with an RCA socket.

The Pi Zero does not have a connector. You can solder in a 1x2 pin header 0.1" pitch (2.54mm) and make your own arrangements. In my case I usually solder in the pins then chop a phono cable and solder that to the pins.

Once you can get the phono cable output it will plug directly into the video socket if the TV has such a connection. Otherwise get a Phono In to SCART adapter, making sure that it is an Input type or switchable, as the Output variety is useless in this case.
## Video Signal
The teletext signal can not be generated at the same time as the HDMI. If you have your HDMI plugged in you may see teletext being generated at the top of the screen, but this can not be decoded. You must switch off, unplug the HDMI cable, and reboot.

If you are not getting a composite video signal then you may have installed using NOOBS. You probably need to Make sure that /boot/config.txt has hdmi_force-hotplug=1 commented out like this.

```
# hdmi_force_hotplug=1
```

# Compatibility
VBIT2 is hardware independent. However, raspi-teletext is specific to the Raspberry Pi.

# teefax
vbit2-config is normally used to manage the teletext sources. You might want to know that the Teefax SVN server is hosted at
```
http://teastop.plus.com/svn/teletext/
```
in case you want to configure it yourself.
