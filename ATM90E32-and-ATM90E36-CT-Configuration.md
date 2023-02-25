The **IPEM, IoT Power Energy Monitor** board, has been designed to provide compatibility for either an ATM90E32 or ATM90E36 Energy Metering device, as highlighted below for the forth CT input.  CT1, CT2 and CT3 remain the same for both devices.

<ul>
 	<li><strong>ATM90E3x <em>Options</em></strong>
<ul>
 	<li><strong>ATM90E32</strong> Energy Monitor
<ul dir="auto">
 	<li>3 x Phases Line CT Clamp Input
<ul dir="auto">
 	<li>Example YHDC SCT013000</li>
</ul>
</li>
 	<li>1 x Phase CT Clamp Input (To ESP32 ADC)
<ul dir="auto">
 	<li>Example YHDC SCT013000</li>
</ul>
</li>
 	<li>3 x Voltage Inputs (AC RMS)</li>
</ul>
</li>
 	<li><strong>ATM90E36</strong> Energy Monitor
<ul dir="auto">
 	<li>3 x Phases Line CT Clamp Input
<ul dir="auto">
 	<li>Example YHDC SCT013000</li>
</ul>
</li>
 	<li>1 x Phase Neutral CT Clamp</li>
<ul dir="auto">
 	<li>Example YHDC SCT013000</li>
</ul>
<li>3 x Voltage Inputs (AC RMS)</li>
</ul>
</li>
</ul>
</li>
</ul>


***


Whilst the PCB itself remains consistent between the two variants, we need to make alterations to the solder jumpers and ideally a minor tweak to the RC network.

**ATM90E32**

* R27 and R28 = 10K
* R19 and R20 = 0R
* C9 = 10u

![ATM90E32](https://ditronix.net/wp-content/uploads/2023/02/IPEM-ESP32-ATM90E32-Configured-CT4-Input-SDK-1.2302-201P.png)



**ATM90E36**

* R27 and R28 = 1K
* R19 and R20 = 2R4
* C9 = 18n

![ATM90E36](https://ditronix.net/wp-content/uploads/2023/02/IPEM-ESP32-ATM90E36-Configured-CT4-Input-SDK-1.2302-201P.png)


