##Work in progress should be ready in a couple of days    
## Prepare Disk
[See here](https://github.com/pz1/ZWayModules/wiki/Prepare-RaspberryPi)

## Backup
Routinely backup the following:
- With the Expert User Interface **Network/Control/Create Backup**
- With SmartHome click tools icon in top right corner **Management/Backup**   
- Save all userModules on a solid storage medium (you might later not be able to access a specific version of your favourite module)    

## Restore
The prerequisite for a restore is that your Z-Wave controller is undamaged and still has all devices included. If not, do follow the Clone procedure.    
- Reboot Raspberry Pi, and after some 5 minutes with the Expert User Interface see if you have lost any Z-Wave device settings. If so do a limited restore with **Network/Control/Restore** (don't tick the second check box)   
![](https://github.com/pz1/ZWayModules/blob/master/backuplimited.PNG)   

- If you do use SmartHome click tools icon in top right corner **Management/Restore**. Do tick the checkbox there. I have not tested this yet, but I think that with this restore, you do not need the restore under the first bullet point.      
   
## Clone   