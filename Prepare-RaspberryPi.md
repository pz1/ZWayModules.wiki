_HowTo_  (work in progress, not recommended to use)     
Download **Rasbian-jessie-lite** from [raspberrypi.org](https://www.raspberrypi.org/downloads/raspbian/)
Write image to SD card with [Win32diskimager](https://sourceforge.net/projects/win32diskimager/) or similar
Insert SDcard in Raspberry (and if not yet done so Zwave>me RaZberry or UZB1) while disconnected. 
Apply power, and wait two minutes or so to let the system start.

Login to your RaspberryPi with [Putty](http://www.putty.org/) or similar secure client. Give the following two commands:   

**sudo apt-get update**   
**sudo apt-get dist-upgrade**   

Do a basic configuration with:   
**sudo raspi-config**   
There:
- Do Expand File system
- Internationalisation
     - Set your TimeZone   

Optional if you have more than one Raspberrypi do a rename:
- Advanced
     - Hostname   
   
Exit this configurator, and let it reboot. 

Next install the appropriate Zway version and restart  
**wget -q -O - razberry.z-wave.me/install/v2.2.1-rc7 | sudo bash**   
**sudo reboot**   
  
**sudo nano /etc/fstab**   
To reduce SD card wear, create a ramdisk for some heavily used directories. **Nota bene:** after power off the contents of these files are lost.   
Append following two lines at the bottom of file _fstab_:
```
tmpfs /var/log tmpfs defaults,noatime,nosuid,mode=0755,size=128m 0 0
tmpfs /var/run tmpfs defaults,noatime,nosuid,mode=0755,size=8m 0 0
```
Save with [CTRL]-O, and is successful exit with [CTRL]-X

Restart your Raspberrypi:   
**sudo reboot**

Recommendation: Now make a copy of your SDcard to serve as a base image for future rebuilds. Issue command

**sudo shutdown -h now**

And wait 3 minutes before disconnecting the power.