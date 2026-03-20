Under WSL/Ubuntu, USD devices require permissions to be used.
This can be set up once by adding a 'rules' file, which sets the permissions for your debug probes.  
## 1. Find the vendor and product IDs
### Windows
```usbipd list``` and get ```9-3    0483:374e  ST-Link Debug, USB Mass Storage Device, STMicroelectronic...  Attached```

### Ubuntu
run ```lsusb``` and get ```Bus 001 Device 006: ID 0483:374e STMicroelectronics STLINK-V3```  

### west flash
Another way to find out is when you run ```west flash```, it will show what device it is using : ```Info : STLINK V3J14M5 (API v3) VID:PID 0483:374E```

0483 is the VendorID,  
374E is the ProductId.

Note : These IDs are hardwired into the device, so they won't change.

## 2. Create rules file
```/etc/udev/rules.d/49-stlink.rules```  
Inside this file you out a list of all your devices : 
```
# ST-Link V3MINI
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="374e", MODE="0666", GROUP="plugdev"
# ST-Link V3MINIE
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3754", MODE="0666", GROUP="plugdev"
# BlackMagic
SUBSYSTEMS=="usb", ATTRS{idVendor}=="1D50", ATTRS{idProduct}=="6018", MODE="0666", GROUP="plugdev"
# J-Link
SUBSYSTEMS=="usb", ATTRS{idVendor}=="1366", ATTRS{idProduct}=="1020", MODE="0666", GROUP="plugdev"
```

Note that I'm adding four devices, two with vendor 0483 (ST Microelectronics) but with different productIds, as different variants of the debugprobes, will have different productIds. I am also adding the Ids for a BlackMagic probe and my Segger J-Link. The idea is to add all possible productIds of the devices you have, so they all work.

To make the new rules effective, run 
```
sudo udevadm control --reload-rules
sudo udevadm trigger
```
Next time you boot Ubuntu, they will be active automatically.



