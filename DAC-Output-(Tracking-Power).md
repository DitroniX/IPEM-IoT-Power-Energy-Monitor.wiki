A feature added to the main [Test Code](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Code/IPEM_1_Test_Code_ATM90E32_ATM90E36) is the ability have a **DAC Output Voltage** from the IPEM Board, which Tracks Power (or any other variable provided).

An example of the output can be seen in this [Output File](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/blob/main/Code/IPEM_1_Test_Code_ATM90E32_ATM90E36/Terminal%20Output%20Example%20DAC%20Enabled.txt)

**Three User Variables are provided, which enable and disable this function.**

Variables USER and External (Power Up Default)

 - **EnableDACLocal** = false;  // Enable/TurnOn DAC Local. Default(false)
   Soft Switch for Local Direct Control /DAC-On /DAC-Off
 - **EnableDACRemote** = false; // Enable/Allow DAC Remote Power Control.
   Default(false) Soft Switch for Remote Control /DAC-Remote

Development and testing Use. EnableDACTestOutput will over-ride EnableDACLocal and EnableDACRemote

 - **EnableDACTestOutput** = false; // Enable/TurnOn Continuous DAC Cycle Test.  Will Bypass Actual Readings. Default(false)

**Note**

As the IPEM board does not have a direct output from a DAC port, a simple but delicate PCB modification would be required.

WIP.  These notes are work-in-progress and will be expanded.