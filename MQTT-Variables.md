The below, is a list of variables, any of which can be easily published via MQTT - either singly, or batched.

This information also relates to [Firmware-Configuration-and-Flashing](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki/Firmware-Configuration-and-Flashing)

**MQTT Hardware Device Variables**

* You are able to add any of these within the MQTT Publishing code, and also format the output value decimal places /  rounding.
	* LineVoltage1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltage1 - Urms - Line 1 Voltage RMS
	* LineVoltage2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltage2 - Urms - Line 2 Voltage RMS
	* LineVoltage3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltage3 - Urms - Line 3 Voltage RMS
	* LineVoltageAverage&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltageAverage - Urms - Line Average Voltage RMS (V1+V2+V3/3)
	* LineVoltageTotal&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineVoltageTotal - Urms - Line Voltage Total RMS (V1+0+V3)
	
	* LineCurrentCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT1 - Irms - Line 1 Current RMS
	* LineCurrentCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT2 - Irms - Line 2 Current RMS
	* LineCurrentCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT3 - Irms - Line 3 Current RMS
	* LineCurrentCT4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCT4 - Irms - Line 4 Current RMS (ESP)
	* LineCurrentCTN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentCTN - Irms - Line N Current RMS
	* LineCurrentTotal&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineCurrentTotal - Irms - Line Total Current RMS (CT1+CT2+CT3+(CT4))
	
	* CalculatedPowerCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS
	* CalculatedPowerCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS
	* CalculatedPowerCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS
	* CalculatedPowerCT4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Calculated Power V*A Watts RMS (ESP)
	* CalculatedTotalPower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalPower
	
	* ActivePowerCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT1 - Pmean - Line Mean Active Power
	* ActivePowerCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT2 - Pmean - Line Mean Active Power
	* ActivePowerCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT3 - Pmean - Line Mean Active Power
	* TotalActivePower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActivePower - Pmean - Line Mean Active Power
	* CalculatedTotalActivePower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalActivePower - Pmean - Line Mean Active Power
	
	* ActivePowerImportCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT1 - Pmean - Line Mean Active Power Import
	* ActivePowerImportCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT2 - Pmean - Line Mean Active Power Import
	* ActivePowerImportCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT3 - Pmean - Line Mean Active Power Import
	* TotalActivePowerImport&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActivePower - Pmean - Line Mean Active Power Import
	
	* ActivePowerExportCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT1 - Pmean - Line Mean Active Power Export
	* ActivePowerExportCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT2 - Pmean - Line Mean Active Power Export
	* ActivePowerExportCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ActivePowerCT3 - Pmean - Line Mean Active Power Export
	* TotalActivePowerExport&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActivePower - Pmean - Line Mean Active Power Export
	
	* ReactivePowerCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReactivePowerCT1 - Pmean - Line Mean Active Power
	* ReactivePowerCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReactivePowerCT2 - Pmean - Line Mean Active Power
	* ReactivePowerCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReactivePowerCT3 - Pmean - Line Mean Active Power
	* TotalReactivePower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalReactivePower - Pmean - Line Mean Active Power
	* CalculatedTotalReactivePower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalReactivePower - Pmean - Line Mean Active Power
	
	* ApparentPowerCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ApparentPowerCT1 - Pmean - Line Mean Apparent Power
	* ApparentPowerCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ApparentPowerCT2 - Pmean - Line Mean Apparent Power
	* ApparentPowerCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ApparentPowerCT3 - Pmean - Line Mean Apparent Power
	* TotalApparentPower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalApparentPower - Pmean - Line Mean Apparent Power
	* CalculatedTotalApparentPower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CalculatedTotalApparentPower - Pmean - Line Mean Apparent Power
	
	* TotalActiveFundPower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActiveFundPower
	* TotalActiveHarPower&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalActiveHarPower
	
	* PowerFactorCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerFactorCT1 - PowerF - Line Power Factor
	* PowerFactorCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerFactorCT2 - PowerF - Line Power Factor
	* PowerFactorCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PowerFactorCT3 - PowerF - Line Power Factor
	* TotalPowerFactor&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TotalPowerFactor - PowerF - Line Power Factor
	
	* PhaseAngleCT1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PhaseAngleCT1 - Phase Angle
	* PhaseAngleCT2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PhaseAngleCT2 - Phase Angle
	* PhaseAngleCT3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PhaseAngleCT3 - Phase Angle
	
	* ChipTemperature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ChipTemperature ATM90E3x Internal Chip Temperature °C
	* LineFrequency&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LineFrequency - Line Voltage Frequency
	
	* DCVoltage&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PCB DC Input (Derived from AC)
	* PCBTemperature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PCB NTC °C