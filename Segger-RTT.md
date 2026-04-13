When you are using a JLink as debug/flash probe, it's possible to use RTT as 'channel' to get your console output from the zephyr target.  

Why would this be useful, when you already have a UART console, almost built-in into zephyr ?  
1. The RTT protocol us much faster than the UART protocol. So in case you want to do some logging without disturbing your timing on the target, eg. from inside an ISR, RTT is better than UART.
2. When you want to do some development on the UART peripheral itself, it's good to not have the UART logging interfere with that, so you could turn to RTT

# What's needed on the zephyr target / zephyr application
Set the following options in Kconfig, eg. in your prj.conf
* disable the UART console with ```CONFIG_UART_CONSOLE=n```
* enable RTT with 
```
CONFIG_USE_SEGGER_RTT=y
CONFIG_CONSOLE=y
CONFIG_RTT_CONSOLE=y
```

# What's needed on the development desktop
* you need to run a JLink server  : it listens to the JLink probe RTT and offers it to other applications. On my setup I start this with ```/opt/SEGGER/JLink/JLinkGDBServer -device STM32WLE5CC -if SWD -speed 4000```  Note that off course you may need to change the device to your actual MCU type...
* then in VSCode you can open a Serial Monitor, set it to TCP monitor mode, Host 127.0.0.1, Port 19021
* another option is to run ```/opt/SEGGER/JLink/JLinkRTTClient``` in another terminal.
* finally there is ```/opt/SEGGER/JLink/JLinkRTTLogger```

Note : For a reason I don't understand, the JLink server needs to be restarted after flashing the target with new firmware...

