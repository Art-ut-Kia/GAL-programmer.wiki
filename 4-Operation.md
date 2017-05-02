First of all, a PC fitted with a parallel printer port is to be used.
Then, if you succeed to put the hand on such a vintage piece of hardware, the issue of the OS is to be solved.

The GALBlast programming software is supposed to run only with real mode Windows versions (3.11, 95, 98, Millennium).
This is because GALBlast accesses directly to the printer I/O port.
Fortunately, it is also possible to use protected mode OS's (NT, XP, 2k) thanks to special drivers that authorize direct access to I/O ports.
TOTALIO.SYS or GIVEIO.SYS is recommended on websites related to GALBlast.
Personally I had to run GALBlast over Windows XP and none of these two drivers was satisfactory.
I eventually succeeded to access parallel port with "UserPort.sys".

Another issue related to the more "recent" HW is that their parallel ports have not the addresses that are expected by GALBlast by default. This is solved by editing the c:\windows\win.ini file. Something like that will do the job:

```
[GALBlast]
LPT1=0x0378
LPT2=0
LPT3=0
```

When all this is ok, you can programm a GAL22V10 according to the following procedure (follow carefully the order of steps):
- The SUB-D25 of the programmer must be initially disconnected from the PC and the power supplies must be OFF
- Insert the GAL into the 24-pin DIL socket of the programmer
- Connect GND / VCC to a first fixed power supply supplying +5V
- Connect GND / EDIT to a variable power supply, set it at +12V at begining
- Connect the electrical ground common to the two power supplies and to the programmer (GND) to that of the PC (the connection of GND to the connector shell is equivalent and easier to handle)
- Launch the GALBlast program and:

-> Select the LPT port to use (LPT1, LPT2, ...)

-> Load the JEDEC file, the GAL type is automatically selected
- Connect the SUB-D25 to the selected LPT port of the PC
- On GALBlast:

-> Activate the command 'Write GAL'

-> The GAL PES is read and the required programming voltage is displayed.
- Set the variable supply to the programming voltage required above.
  Be careful not to overvoltage.
  If in doubt, disconnect the SUB-D25 during setup.
- On GALBlast:

-> Continue with the procedure by clicking the 'Write GAL' button.
- When the procedure is complete: disconnect the SUB-D25 plug from the printer port on the PC
- Switch off the variable power supply (programming voltage)
- Switch off the fixed supply (the one supplying the 5V VCC voltage)
- Remove the GAL from the 24-pin DIL socket
