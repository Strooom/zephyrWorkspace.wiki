When using WSL2 you have basically an Ubuntu running as a virtual machine under Windows.  
Now when you plug in a USB device, it is detected by Windows and made available under Windows. But as we are developing we are mostly in the Ubuntu environment, so we need the USB device there. In order to make your USB device show up under Ubuntu, take the following steps:
## 1 : Get BUSID in Windows
in Windows, terminal (Powershell), run the command ```usbipd list``` which will list available devices, eg.
```
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
8-1    413c:2106  USB Input Device                                              Not shared
9-3    0483:374e  ST-Link Debug, USB Mass Storage Device, STMicroelectronic...  Not shared
```
Now you can see the ST-Link. Note the BUSID, eg ```9-3```.  
Note : this BUSID *can* change when you plug in the device next time... Apparently these IDS are not persistent.

This device is **not** available under Ubuntu, if you go to your Ubuntu terminal and run ```lsusb```, I get
```
(venv) strooom@Strooom-XPS15:~/projects/zephyr/newZephyrProjectWorkspace/app$ lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
```

## 2 Share the device
Then **share** this device with ```usbipd bind --busid 9-3``` 
You will now see 
```
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
8-1    413c:2106  USB Input Device                                              Not shared
9-3    0483:374e  ST-Link Debug, USB Mass Storage Device, STMicroelectronic...  Shared
```

## 3 Attach the device to WSL
Then **attach **this device to your WSL Ubuntu with ```usbipd attach --wsl --busid 9-3```  
You will hear the 'sub disconnect' sound, as the device is being disconnected from Windows and Attached to WSL.
The device list now shows
```
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
8-1    413c:2106  USB Input Device                                              Not shared
9-3    0483:374e  ST-Link Debug, USB Mass Storage Device, STMicroelectronic...  Attached
```
In your Ubuntu terminal you now see
```
(venv) strooom@Strooom-XPS15:~/projects/zephyr/newZephyrProjectWorkspace/app$ lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 002: ID 0483:374e STMicroelectronics STLINK-V3
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
```

Note : sometimes plugging in a USB debugprobe, opens a windows explorer, showing the device as external storage. You can not attach this device to WSL/Ubuntu while this explorer window is still open : ```usbipd: warning: The device appears to be used by Windows; stop the software using the device, or bind the device using the '--force' option.```

## 4 Detach
If you want to remove your device from WSL/Ubuntu and go back to using it in Windows, you can do ```usbipd detach --busid 9-3```

