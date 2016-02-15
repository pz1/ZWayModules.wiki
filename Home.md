Download Rasbian-jessie-lite from http://raspberrypi.org
Write image to SD card with Win32DiskImager.exe or similar
Insert SDcard in Raspberry (and if not yet done so Zwave>me RaZberry or UZB1) while disconnected. 
Apply power, and wait two minutes or so to let the system start.

Login to your RaspberryPi with Putty or similar secure access
Do a basic configuration with:
**sudo raspi-config**
There:
- Do Expand File system
- Iternationalisation
     - Set your TimeZone
Optional if you have more than one Raspberrypi do a rename:
- Advanced
     - Hostname
Exit this configurator, but do not reboot until you have done the following configuration settings.
sudo nano /etc/fstab
Append following two lines at the bottom:
tmpfs /var/log tmpfs defaults,noatime,nosuid,mode=0755,size=128m 0 0
tmpfs /var/run tmpfs defaults,noatime,nosuid,mode=0755,size=8m 0 0
Save with [CTRL]-O, and is successful exit with [CTRL]-X

**Reboot your Raspberrypi**

Recommendation: Now make a copy of your SDcard to serve as a base image for future rebuilds. Issue command

**sudo shutdown -h now**

And wait 3 minutes before disconnecting the power.

