Here is how-to use debugProbes for Zephyr development under WSL/Ubuntu : 

* connect the probe
* bind / attach the device to WSL so it shows up under Ubuntu ```lsusb```

## ST-Link
ST-Link works fine with OpenOCD, which is part of Zephyr tools. It is possible to install ST programmer tools so you can run it with an ST-runner (TBC).  
use ```west flash --runner openocd```

## BlackMagicProbe
Requires no special software.  
use ```west flash --runner blackmagicprobe```

## J-Link
Requires J-Link to be installed : 64bit DEB package. Install with ```sudo dpkg -i JLink_Linux_V*_x86_64.deb```.  It has some dependencies, you can resolve them with ```sudo apt-get install -f```.  
use ```west flash --runner jlink```