Some of the settings in this template are 'hardcoded' to paths on my local machine. Your setup may be different. Here's a list of things to check:

#Host Tools
Zephyr development requires a bunch of Host Tools. They take about 1.2 Gbyte of diskspace and they are common for all Zephyr projects, so it makes sense to install them once in a single location. I did use the Workbench for Zephyr extension, which did install these tools into `${userHome}\.zinstaller` which expands to `C:\Users\pasca\.zinstaller`

* in `zephyrWorkspace.code-workspace` there is a terminal profile which references this path
* `zinit.ps1` adds all these tools to the PATH

#SDKs
Zephyr requires a toolchain (cross-compiler, -assembler, -linker, ...) for the targeted processor architecture (eg ARM, RISC-V, Xtensa). These are also common to all (or multiple) Zephyr projects, so they can be installed outside the project repository. I decided to install them in a folder `${userHome}\Documents\Projects\Zephyr\SDKs`   `C:\Users\pasca\Documents\Projects\Zephyr\SDKs`

*  in `zephyrWorkspace.code-workspace` there is a setting for Intellisense which references this path
* `zinit.ps1` sets an ENVironment variable so Zephyr knows where the SDK is