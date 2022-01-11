Adding an Emulator

## Format
The [`./config/emulators`](https://github.com/FranklyGD/Spyro-Scope/blob/master/dist/config/emulators) file generally follows the format below:

```
EmulatorProcess.exe Label
Version# MainModuleSize
RAMModule(.exe/.dll) Offset Offset ...
VRAMModule(.exe/.dll) Offset Offset ...

EmulatorProcess.exe Label
Version# MainModuleSize
RAMModule(.exe/.dll) Offset Offset ...
VRAMModule(.exe/.dll) Offset Offset ...
Version# MainModuleSize
RAMModule(.exe/.dll) Offset Offset ...
VRAMModule(.exe/.dll) Offset Offset ...
...

EmulatorProcess.exe Label
Version# MainModuleSize
RAMModule(.exe/.dll) Offset Offset ...
VRAMModule(.exe/.dll) Offset Offset ...
```

* `EmulatorProcess.exe` The name of the running executable file that the emulator is ran from
* `Label` The label that will display in Spyro Scope when it identifies the running emulator in the program list
* `Version#` The version that the emulator is built on
* `MainModuleSize` The size of the emulator program as it is loaded in your PC's RAM
* `(V)RAMModule(.exe/.dll)` and its offsets are the origin point and its pointers that will eventually lead to the beginning of the emulator's RAM and VRAM

For every new emulator (not by version) entry...  
`EmulatorProcess.exe Label`

can have one or more version entries within...  
`Version# MainModuleSize`

along with the pair of RAM and VRAM locations

# Filling in the Blanks

The following steps below will be using the emulator "Mednafen 1.27.1". This is assuming you are currently running any of the Spyro games in it. You will also be needing Cheat Engine to help in finding the addresses in the program's RAM.

## Obtaining Main Module Size

Add a blank emulator entry into the end of the file with a blank empty line proceeding it (No version entry is added)  
These steps will use `mednafen.exe Mednafen`.

So it should look like this in the file:
```
<Previous Entries>

AnotherEmulator.exe CoolEmu
0.0.1 124000
AnotherEmulator.exe 1a487 
AnotherEmulator.exe 45caf 0

mednafen.exe Mednafen
```

Save the file and open Spyro Scope. If multiple emulators are open and it detects them, select the target emulator that you are trying to add.

The program will read out the label you gave the emulator with "(Unknown)" after it. It means it found the emulator but doesn't know what version it is looking at.

Below it will have the module size of the current version the emulator is running in. You don't need to close the program yet as we will be using the number next. For "Mednafen 1.27.1", we have `0x55f1000`.

Under your `mednafen.exe Mednafen`, type in the version of the running emulator and after it the module size. This emulator's version is 1.27.1, so the next line will be `1.27.1 55f1000`. You may save the file now.

So far this looks like:
```
<Previous Entries>

AnotherEmulator.exe CoolEmu
0.0.1 124000
AnotherEmulator.exe 1a487 
AnotherEmulator.exe 45caf 0

mednafen.exe Mednafen
1.27.1 55f1000
```

At this point reopening the emulator at this state will cause an error to show since it is expecting a pair of RAM entries below the new version. For now add dummy values so that it will be able to run again, in here, `
mednafen.exe 0` is added twice on new lines:

```
<Previous Entries>

mednafen.exe Mednafen
1.27.1 55f1000
mednafen.exe 0
mednafen.exe 0
```

## Obtaining Base RAM Location

There are multiple ways to obtain the base ram location. The first step for all of them is using Cheat Engine find and connect to the running emulator.

### Method 1

Change the "Value Type" to `Array of Byte`

Copy this value to search for: `03 00 00 00 80 0c 5a 27 08 00 40 03 00 00 00 00`  
These bytes are the first series of bytes for the RAM and is always consistent for any version of the game loaded in the emulator.

Run the first scan. You may find an entry or more in the list found. Add them all to the address list. We will need to distinguish which one is the live emulator RAM.

**Don't close the emulator or Cheat Engine beyond this point.**

For each row in the address list:

  1. By double clicking on the address, a window will show a box with the address in it. It may look like `mednafen.exe+1CADE80`.
  2. In the file, replace the first `mednafen.exe 0`, with `mednafen.exe 1CADE80` then save.
  3. Reopen Spyro Scope and see if the game is identified. Make sure it is in sync with what the game is currently doing. If it isn't, it is probably a save state that is loaded in Spyro Scope. Go to the next row and start at step 1 again.

Return back to Cheat Engine. If the entry that works is in the static range of values you are done with this section. To check if static, right click on the row and `Browse this memory region`. If the bytes are colored green, then you are viewing a static region. If you remember the address being green before adding into the address list, that is also a way to distinguish a static address location.

Right click on the row and `Pointer scan for this address`. Leave the settings as default and select a file location for where the scan is written to. Copy the address number that is preselected, this is for next step. Then begin the scan.

When the scan is done, reopen the emulator and rerun the game. On Cheat Engine's pointer list window, go to `Pointer Scanner > Rescan Memory`. If in the new window doesn't already have the address number, paste it in. Begin the rescan. Do this several times while reopening the emulator again until the pointer path count no longer drops.

Find the shortest path, one with the least amount of offsets. It may look like `"mednafen.exe"+0017B9C4 0`, or longer `"mednafen.exe"+018992c8 0 20 40 0`. Using the shortest path, replace the old line `mednafen.exe+1CADE80` with `mednafen.exe 0017B9C4 0`. Save and reopen Spyro Scope. It should still work the same. Reopen the emulator once more and game. Spyro Scope should consistently be working with every new instance of the emulator program.

### Method 2

***To be added***

## Obtaining Base VRAM Location

***To be added***