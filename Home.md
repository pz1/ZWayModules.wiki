## Work in progress not everything here has been thoroughly tested
###Prepare RaspberryPi
_Summary of my system (20160221)_   
Z-Way **2.2.1** on RaspiB/[RaZberry](http://razberry.zwave.me/index.php?id=9) and **2.2.1-rc7** on Raspi2/[UZB1](http://www.z-wave.me/index.php?id=28)   
These systems are sattelites to my OpenRemote Pro 1.4.0 on DS212+ DSM 4.3-3827 See [OpenRemote UI](http://www.openremote.org/x/nwFWAQ)    
There are: 1 [ZME WALLC S controller](http://forum.z-wave.me/viewtopic.php?f=3424&t=21965); 9 [StellaZ](http://forum.z-wave.me/viewtopic.php?f=3424&t=20963&p=53657&hilit=StellaZ#p53657) and 1 Danfoss 2.50 Thermostatic Radiator Valves; 5 ZME Binary Power Switches; 2 Aeon Labs Repeaters; 1 Fibaro Wall Plug FGWPE-101; 2 Fibaro [Univeral Binary Sensor FGBS-001](http://www.openremote.org/x/vCBdAQ); 1 vision ZD2102EU 2013 Window sensor; 1 Duwi Schuko plug switch; 1 Fibaro Double Relay Switch FGS-221   

_Note: The hyperlinks on my devices refer to the description of an application/recipe involving that device._
****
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

\- to be completed \-