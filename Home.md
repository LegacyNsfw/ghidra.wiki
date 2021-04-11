The changes in this branch are now in a pull request, awaiting consideration by the NSA's Ghidra team:

https://github.com/NationalSecurityAgency/ghidra/pull/2617

The goal here is to get Motorola/Freescale's "CPU32" instructions implemented in Sleigh so that we can reverse engineer General Motors P01 and P59 Powertrain Control Modules... so that we can more easily hack new features into them.

Sleigh development is much easier with Eclipse and the SleighDevTools plugin (which is included in the Ghidra distribution).

To begin, open the build.xml file in "Ghidra\Processors\68000\data" and then just Run it. If there is anything wrong with your Sleigh code, you'll get errors from the compiler.

After you know your Sleigh compiles, you'll want to try decompiling something...  One option (maybe not the best, but it's the first thing I found and it works) is to create a Ghidra Module project and Run that. You'll be prompted to pick regular Ghidra or headless Ghidra, you almost certainly want the regular version. Open a binary and try to decompile it. Watch the Eclipse log window for warnings and errors. Check the disassembled / decompiled code for completeness and accuracy.

