The below, is a list of IPEM variables which can be published to Domoticz. 

Simply change an index number > 0, and it will automatically publish to that index.  You could add a different index to all variables, if you really wished.

This information relates to [Firmware-Configuration-and-Flashing](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki/Firmware-Configuration-and-Flashing)

**Domoticz Hardware Device Indexes**

* Set these values to the Domoticz Devices Indexes (IDX).  If Zero, then entry is ignored. Device needs to be created in Domoticz.
	* idxLineVoltage1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltage1 - Urms - Line 1 Voltage RMS
	* idxLineVoltage2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltage2 - Urms - Line 2 Voltage RMS
	* idxLineVoltage3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltage3 - Urms - Line 3 Voltage RMS
	* idxLineVoltageAverage = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltageAverage - Urms - Line Average Voltage RMS (V1+V2+V3/3)
	* idxLineVoltageTotal = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltageTotal - Urms - Line Voltage Total RMS (V1+0+V3)
	
	* idxLineCurrentCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT1 - Irms - Line 1 Current RMS
	* idxLineCurrentCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT2 - Irms - Line 2 Current RMS
	* idxLineCurrentCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT3 - Irms - Line 3 Current RMS
	* idxLineCurrentCT4 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT4 - Irms - Line 4 Current RMS (ESP)
	* idxLineCurrentCTN = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCTN - Irms - Line N Current RMS
	* idxLineCurrentTotal = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentTotal - Irms - Line Total Current RMS (CT1+CT2+CT3+(CT4))
	
	* idxCalculatedPowerCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS
	* idxCalculatedPowerCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS
	* idxCalculatedPowerCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS
	* idxCalculatedPowerCT4 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS (ESP)
	* idxCalculatedTotalPower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalPower
	
	* idxActivePowerCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT1 - Pmean - Line Mean Active Power
	* idxActivePowerCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT2 - Pmean - Line Mean Active Power
	* idxActivePowerCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT3 - Pmean - Line Mean Active Power
	* idxTotalActivePower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActivePower - Pmean - Line Mean Active Power
	* idxCalculatedTotalActivePower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalActivePower - Pmean - Line Mean Active Power
	
	* idxActivePowerImportCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT1 - Pmean - Line Mean Active Power Import
	* idxActivePowerImportCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT2 - Pmean - Line Mean Active Power Import
	* idxActivePowerImportCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT3 - Pmean - Line Mean Active Power Import
	* idxTotalActivePowerImport = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActivePower - Pmean - Line Mean Active Power Import
	
	* idxActivePowerExportCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT1 - Pmean - Line Mean Active Power Export
	* idxActivePowerExportCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT2 - Pmean - Line Mean Active Power Export
	* idxActivePowerExportCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT3 - Pmean - Line Mean Active Power Export
	* idxTotalActivePowerExport = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActivePower - Pmean - Line Mean Active Power Export
	
	* idxReactivePowerCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReactivePowerCT1 - Pmean - Line Mean Active Power
	* idxReactivePowerCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReactivePowerCT2 - Pmean - Line Mean Active Power
	* idxReactivePowerCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReactivePowerCT3 - Pmean - Line Mean Active Power
	* idxTotalReactivePower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalReactivePower - Pmean - Line Mean Active Power
	* idxCalculatedTotalReactivePower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalReactivePower - Pmean - Line Mean Active Power
	
	* idxApparentPowerCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ApparentPowerCT1 - Pmean - Line Mean Apparent Power
	* idxApparentPowerCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ApparentPowerCT2 - Pmean - Line Mean Apparent Power
	* idxApparentPowerCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ApparentPowerCT3 - Pmean - Line Mean Apparent Power
	* idxTotalApparentPower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalApparentPower - Pmean - Line Mean Apparent Power
	* idxCalculatedTotalApparentPower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalApparentPower - Pmean - Line Mean Apparent Power
	
	* idxTotalActiveFundPower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActiveFundPower
	* idxTotalActiveHarPower = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActiveHarPower
	
	* idxPowerFactorCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerFactorCT1 - PowerF - Line Power Factor
	* idxPowerFactorCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerFactorCT2 - PowerF - Line Power Factor
	* idxPowerFactorCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerFactorCT3 - PowerF - Line Power Factor
	* idxTotalPowerFactor = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalPowerFactor - PowerF - Line Power Factor
	
	* idxPhaseAngleCT1 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PhaseAngleCT1 - Phase Angle
	* idxPhaseAngleCT2 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PhaseAngleCT2 - Phase Angle
	* idxPhaseAngleCT3 = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PhaseAngleCT3 - Phase Angle
	
	* idxChipTemperature = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ChipTemperature ATM90E3x Internal Chip Temperature °C
	* idxLineFrequency = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineFrequency - Line Voltage Frequency
	
	* idxDCVoltage = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PCB DC Input (Derived from AC)
	* idxPCBTemperature = 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PCB NTC °C