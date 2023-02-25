The **IPEM, IoT Power Energy Monitor** board, has been designed to be flexible and whilst providing Energy Monitoring functionality, it also has other options for experimenting.

Board configuration options are a mix of hardware and software.  The board hardware solder jumpers are set out below.

**IPEM IoT Power Energy Monitor ATM90E32 Solder Jumpers**

![IPEM IoT Power Energy Monitor ATM90E32 Solder Jumpers](https://ditronix.net/wp-content/uploads/2023/02/IPEM-ESP32-ATM90E32-IoT-Power-Energy-Monitor-Board-Solder-Links-scaled.jpg)

**IPEM IoT Power Energy Monitor ATM90E36 Solder Jumpers**

![IPEM IoT Power Energy Monitor ATM90E36 Solder Jumpers](https://ditronix.net/wp-content/uploads/2023/02/IPEM-ESP32-ATM90E36-IoT-Power-Energy-Monitor-Board-Solder-Links-scaled.jpg)

**Configurable Solder Jumpers**

<ul dir="auto">
 	<li>4 x CT Clamp Burden Resistor 22R</li>
 	<li>CT4 configuration options
<ul dir="auto">
 	<li>ATM90E36 I4 inputs</li>
 	<li>ESP32 ADC 1 CH7 - GP35</li>
</ul>
</li>
 	<li>AC Voltage Measure V1P
<ul dir="auto">
 	<li>Via AC Power Supply input</li>
 	<li>Via AC Voltage Header</li>
</ul>
</li>
 	<li>ATM90E36 DMA
<ul dir="auto">
 	<li>Auto DMA via ESP32 GP12</li>
 	<li>DMA Control
<ul dir="auto">
 	<li>SPI Mode</li>
 	<li>DMA Mode</li>
</ul>
</li>
</ul>
</li>
 	<li>Power Modes
<ul dir="auto">
 	<li>Normal</li>
 	<li>Partial Measure</li>
 	<li>Detection</li>
 	<li>Idle</li>
</ul>
</li>
 	<li>PSU AP632x DC-DC SMPS
<ul dir="auto">
 	<li>AP63203 Fixed Voltage</li>
</ul>
</li>
 	<li>OLED / I2C Header
<ul dir="auto">
 	<li>Configurable Pin 1 and 2
<ul dir="auto">
 	<li>Pin 1 Ground or 3V3</li>
 	<li>Pin 2 Ground or 3V3</li>
</ul>
</li>
