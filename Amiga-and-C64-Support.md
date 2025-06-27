We have basic c64 and amiga emulation working on RooK based on retropie. 
The starting point is a normal retropie setup for the Raspberry Pi 4. There are a few steps involved.
All things discussed here can be done using controllers. No keyboard is nessecary.

## update the setup

From the EmulationStation main Menu choose the "RetroPie" option and then the "Retropie setup" option.
The first step is to use the update option to update the RetroPie script and to update the operating system.
Once that's done reboot RooK.

## Install amiberry and vice

After rebooting, choose the RetroPie menu again and launch RetroPie-Setup again.
This time choose "manage packages" and navigate to "opts".

In the following list you will find "amiberry". Choose that one and choose to install from precompiled binaries.
Afterwards check for vice and do the same.

## BIOSes

Amiberry needs some Amiga ROMs, which need to be Placed in `~/RetroPie/BIOS/amiga/`
You need to get those somewhere.

## Games

once both emulators are installed, you will find an amiga and an c64 folder in ~/RetroPie/ROMs`. Place the games there. Enjoy plaing.

## Caveats

Both emulators ignore the retroarch network command interface. So the buttons on RooK won't work. If you have configured a hotkey button, use that to exit the game. Both emulators have different network interfaces we can utilize. But that's not done yet.