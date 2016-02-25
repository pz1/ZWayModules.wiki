\<Work in progress>    
## Preparation
[See here](https://github.com/pz1/ZWayModules/wiki/Prepare-RaspberryPi)

## Backup
Routinely backup the following:
- With the Expert User Interface **Network/Control/Create Backup**
- With SmartHome, click tools icon in top right corner **Management/Backup**   
- Save all userModules on a solid storage medium (you might later not be able to access a specific version of your favourite module)    

**Nota Bene:** After you have included/excluded Z-Wave devices, do make a backup with Expert UI, so you can make a complete restore if your system controller(RaZberry,UZB1) is corrupted/dead.

## Restore
The prerequisite for a restore is that your Z-Wave controller is undamaged and still has all devices included. If not, do follow the Clone procedure.    
- Reboot Raspberry Pi, and after some 5 minutes with the Expert User Interface see if you have lost any Z-Wave device settings. If so do a limited restore with **Network/Control/Restore** (don't tick the second check box)   
![](https://github.com/pz1/ZWayModules/blob/master/Restorelimited.PNG)   

- If you do use SmartHome, click tools icon in top right corner **Management/Restore**. Do tick the checkbox there. I have not tested this yet, but I think that with this restore, you do not need the restore under the first bullet point.      
   
## Clone   
The following steps describe how to rebuild from existing backup files a functional copy for a (dis)similar system. The procedure was tested on backup sources from a _RaspberryPi B with RaZberry_ add-on, to a target _RaspberryPi 2 with UZB1_ stick.    
- Make sure that a Z-Wave controller is connected to the Pi.    
- If you have not yet done so, [prepare a SD card](https://github.com/pz1/ZWayModules/wiki/Prepare-RaspberryPi), insert it and fire up the raspberry pi.
- Copy your backed-up userModules to /opt/z-way-server/automation/userModules.    
- Login to SmartHome, and via the tools icon in the top right corner of the screen select Apps. Choose the Active TAB and select the Z-Wave module. If you do use the RaZberry add on, leave the port on the predefined */dev/ttyAMA0*, if you have UZB1 to set it to */dev/ttyACM0* 
- Because in this procedure you have to copy your devices to a new controller, you **must** do a full restore with the Expert User Interface. So erform a **Network/Control/Restore** and **do tick both** checkboxes.    
![](https://github.com/pz1/ZWayModules/blob/master/RestoreFull.PNG)   

- If you do use SmartHome, click tools icon in top right corner **Management/Restore**. Do tick the checkbox there.    