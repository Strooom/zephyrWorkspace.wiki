Here is how-to use debugProbes for Zephyr development under WSL/Ubuntu : 

* insert the probe
* bind / attach the device to WSL so it shows up under Ubuntu ```lsusb``` ([more...](https://github.com/Strooom/zephyrWorkspace/wiki/WSL2-%E2%80%90-Flashing-and-Monitoring-via-USB))

# Flashing
## ST-Link
ST-Link works fine with OpenOCD, which is part of Zephyr tools. It is possible to install ST programmer tools so you can run it with an ST-runner (TBC).  
use ```west flash --runner openocd```

## BlackMagicProbe
Requires no special software.  
use ```west flash --runner blackmagicprobe```

## J-Link
Requires J-Link to be installed : 64bit DEB package. Install with ```sudo dpkg -i JLink_Linux_V*_x86_64.deb```.  It has some dependencies, you can resolve them with ```sudo apt-get install -f```.  
use ```west flash --runner jlink```

# Debugging
## J-Link
Using the visual debugger in VSCode with J-Link works smooth and fast.  
After building and flashing your binary, you can simply press F5 to start the debugger. Here is what's needed to configure this:
### Install Cortex Debug extension
Install this extension in your VSCode under the WSL/Ubuntu.  
### Add a launch.json
VSCode looks for .vscode/launch.json to find out how to start the debugging. Here is my setup:
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug (J-Link)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "jlink",
      "device": "STM32WLE5JC",
      "interface": "swd",
      "executable": "${workspaceFolder}/build/zephyr/zephyr.elf",
      "gdbPath": "/home/strooom/projects/zephyr/sdks/zephyr-sdk-0.17.4/arm-zephyr-eabi/bin/arm-zephyr-eabi-gdb",
      "svdFile": "${workspaceFolder}/svd/stm32wle5.svd",
      "runToEntryPoint": "main",
      "showDevDebugOutput": "none"
    }
  ]
}
```

Let's explain this config file, so you can adapt it to your needs:

```"name": "Debug (J-Link)"``` : The label shown in the VSCode Run and Debug dropdown. Pick anything descriptive.

```"type": "cortex-debug"``` : Selects the [Cortex-Debug](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug) VSCode extension as the debug provider. Required for ARM MCU debugging.

```"request": "launch"``` : Tells VSCode to start a new debug session (vs. "attach" which connects to an already-running GDB server).

```"servertype": "jlink"``` : Which GDB server backend to use. Cortex-Debug launches this automatically. Common options: jlink, openocd, pyocd.

```"device": "STM32WLE5JC"``` : The exact J-Link device name for your MCU. J-Link uses this to select the correct flash algorithm and memory map.

```"interface": "swd"``` : Physical debug interface. swd (2-wire) is standard for STM32. The alternative is jtag (4-wire).

```"executable": "${workspaceFolder}/build/zephyr/zephyr.elf"``` : Path to the ELF file — the compiled firmware with full debug symbols. The ${workspaceFolder} variable resolves to the workspace root at runtime.

```"gdbPath": "/home/.../arm-zephyr-eabi-gdb"``` : Full path to the GDB binary from the Zephyr SDK. Must match the architecture (ARM here) and the toolchain used to build.

```"svdFile": "${workspaceFolder}/svd/stm32wle5.svd"``` : A vendor-supplied SVD (System View Description) XML file. It gives Cortex-Debug the register map of the MCU so peripheral registers appear as named fields in the Peripherals panel.

```"runToEntryPoint": "main"``` : After flashing and reset, GDB automatically runs until it hits main() — so you land at the start of your application code, not deep in the Zephyr startup sequence.

```"showDevDebugOutput": "none"``` : Controls how much Cortex-Debug's internal GDB communication is shown in the output panel. "none" keeps the console clean; use "raw" or "parsed" to troubleshoot connection issues.


## BlackMagicProbe
I also got debugging working with the blackmagicprobe. It requires a slightly different launch.json compared to jlink:
```
{
      "name": "Debug (Black Magic Probe)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "bmp",
      "device": "STM32WLE5JC",
      "interface": "swd",
      "BMPGDBSerialPort": "/dev/ttyACM0",
      "executable": "${workspaceFolder}/build/zephyr/zephyr.elf",
      "gdbPath": "/home/strooom/projects/zephyr/sdks/zephyr-sdk-0.17.4/arm-zephyr-eabi/bin/arm-zephyr-eabi-gdb",
      "svdFile": "${workspaceFolder}/svd/stm32wle5.svd",
      "runToEntryPoint": "main",
      "showDevDebugOutput": "none"
    }
```

Note : It is possible to have multiple configs in a single launch.json file. You can then select the one you want as follows:
* switch to run and debug in VSCode (left toolbar)
* next to the green 'play' button, to start the debugger, select the correct config from the dropdown listbox.

<img width="487" height="465" alt="image" src="https://github.com/user-attachments/assets/ab4d9398-8917-41b0-b8cc-86cef79ec69c" />


## ST-Link
Here is how to configure for debugging using an ST-Link debugprobe. This requires OpenOCD, but it is already installed in the zephyr SDK. It was not found in PATH, so I added an absolute path to openocd.  
OpenOCD also needs to be a recent version, which supports your SOC. In my example  
```/home/strooom/projects/zephyr/sdks/zephyr-sdk-0.17.4/sysroots/x86_64-pokysdk-linux/usr/bin/openocd --version```  
resulted in  
```Open On-Chip Debugger 0.12.0-01018-gb89d626c6 (2025-08-15-10:01)```  
which does support STM32WL family.

```
   {
      "name": "Debug (ST-Link)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "openocd",
      "device": "STM32WLE5JC",
      "interface": "swd",
      "configFiles": [
        "interface/stlink.cfg",
        "target/stm32wlx.cfg"
      ],
      "serverpath": "/home/strooom/projects/zephyr/sdks/zephyr-sdk-0.17.4/sysroots/x86_64-pokysdk-linux/usr/bin/openocd",
      "executable": "${workspaceFolder}/build/zephyr/zephyr.elf",
      "gdbPath": "/home/strooom/projects/zephyr/sdks/zephyr-sdk-0.17.4/arm-zephyr-eabi/bin/arm-zephyr-eabi-gdb",
      "svdFile": "${workspaceFolder}/svd/stm32wle5.svd",
      "runToEntryPoint": "main",
      "showDevDebugOutput": "none"
    }
```