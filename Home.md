I'm just trying to get Motorola/Freescale's "CPU32" instructions implemented in Sleigh so that we can reverse engineer General Motors P01 and P59 Powertrain Control Modules... so that we can more easily hack new features into them.

Sleigh development is much easier with Eclipse and the SleighDevTools plugin (which is included in the Ghidra distribution).

One option is to open the build.xml file in "Ghidra\Processors\68000\data" and then just Run it. If there is anything wrong with your Sleigh code, you'll get errors from the compiler.

Another option is to create a Ghidra Module project and Run that. You'll be prompted to pick regular Ghidra or headless Ghidra, you almost certainly want the regular version.

