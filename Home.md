## Work in progress not everything here has been thoroughly tested
###Prepare RaspberryPi
_Summary of my system (20160215)_   
Z-Way **2.2.1-rc7** on RaspiB/[RaZberry](http://razberry.zwave.me/index.php?id=9) and **2.2.1-rc7** on Raspi2/[UZB1](http://www.z-wave.me/index.php?id=28)   
These systems are sattelites to my OpenRemote Pro 1.4.0 on DS212+ DSM 4.3-3827 See [OpenRemote UI](http://www.openremote.org/x/nwFWAQ)

_HowTo_   
Download Rasbian-jessie-lite from [raspberrypi.org](https://www.raspberrypi.org/downloads/raspbian/)
Write image to SD card with [Win32diskimager](https://sourceforge.net/projects/win32diskimager/) or similar
Insert SDcard in Raspberry (and if not yet done so Zwave>me RaZberry or UZB1) while disconnected. 
Apply power, and wait two minutes or so to let the system start.

Login to your RaspberryPi with [Putty](http://www.putty.org/) or similar secure client   
Do a basic configuration with:   
**sudo raspi-config**   
There:
- Do Expand File system
- Internationalisation
     - Set your TimeZone   

Optional if you have more than one Raspberrypi do a rename:
- Advanced
     - Hostname   
   
Exit this configurator, but do not reboot until you have done the following configuration settings.   
**sudo nano /etc/fstab**   
To reduce SD card wear, create a ramdisk for some heavily used directories. **Nota bene:** after power off the contents of these files are lost.   
Append following two lines at the bottom of file _fstab_:
```
tmpfs /var/log tmpfs defaults,noatime,nosuid,mode=0755,size=128m 0 0
tmpfs /var/run tmpfs defaults,noatime,nosuid,mode=0755,size=8m 0 0
tmpfs /var/tmp tmpfs nodev,nosuid,size=50M 0 0
```
Save with [CTRL]-O, and is successful exit with [CTRL]-X

Permanently disable the use of SD-swapfile. (Answer Yes in the following instruction)    
**sudo apt-get remove dphys-swapfile**

Restart your Raspberrypi:   
**sudo reboot**

Recommendation: Now make a copy of your SDcard to serve as a base image for future rebuilds. Issue command

**sudo shutdown -h now**

And wait 3 minutes before disconnecting the power.

\- to be completed \-