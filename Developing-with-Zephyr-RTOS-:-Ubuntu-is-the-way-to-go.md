After writing device drivers over and over again for different hardware platforms, I realized there must be a better way. And the Zephyr appeared.
I was intrigued by the general idea of it, as well as its features and decided to invest some time to climb the learning curve.

I am a Windows user, and after reading some Zephyr tutorials, it started to dawn on me that even if Zephyr supports all three OS, it really prefers Linux. So I installed Linux (Ubuntu) on an older laptop, adding some more learning on my plate. This all worked rather well, but have to go back and forth between my Linux PC and my Windows PC quickly became annoying. Then I found out about WSL : Windows Subsystem for Linux. This is basically a Linux computer, running on your Windows machine. I am always trying to keep things simple, and so initially I was a bit skeptical about virtual machines, containers, and all that. But it turned out WSL is really simple and a very smooth experience:

1. installation is simple and foolproof
2. you can easily access files from one OS in the other (*)
3. in VSCode you simply make a `remote connection` to your Ubuntu, and there you have your well-known IDE, including extensions !, but running on Linux. 

There must be some downsides for sure ? One thing which is a bit tricky is USB ports. When you plug in a debugprobe, it appears in Windows, not in Linux. It requires a powershell command to move it to Linux.

All pro's and con's taken together, I think Windows with WSL is the best way to develop for Zephyr, and with that choice made, I decided to set up some template repositories for it.

Note (*) : Windows doesn't know about Linux users and vice versa. So when you create a file on the Linux file system from the Windows Explorer, that file is owned by 'root' and not by your Linux user. So it's convenient to view Linux files from the Windows Explorer, I still recommend to create them from within Linux.
