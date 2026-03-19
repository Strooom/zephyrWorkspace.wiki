Under WSL/Ubuntu, USD devices require permissions to be used.
This can be set up once by adding a 'rules' file, which sets the permissions for your debug probes.  
## 1
Find the vendor and product IDs of the devices you want to use : eg. run ```lsusb``` and you will get ```Bus 001 Device 006: ID 0483:374e STMicroelectronics STLINK-V3```  
Another way to find out is when you run ```west flash```, it will show what device it is using : ```Info : STLINK V3J14M5 (API v3) VID:PID 0483:374E```

0483 is the VendorID,  
374E is the ProductId.

## 2
Now you need a rules file ```/etc/udev/rules.d/49-stlink.rules```  
Inside this file you out a list of all your devices : 
```
# ST-Link DebugProbes
ATTRS{idVendor}=="0483", ATTRS{idProduct}=="374e", TAG+="uaccess"
ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3754", TAG+="uaccess"
```

Note that I'm adding 3 devices, all with vendor 483 (ST Microelectronics) but with different productIds, as different variants of the debugprobes, will have different productIds. The idea is to add all possible productIds of the devices you have, so they all work.

To make the new rules effective, run ```
sudo udevadm control --reload-rules
sudo udevadm trigger
```
Next time you boot Ubuntu, they will be active automatically.



