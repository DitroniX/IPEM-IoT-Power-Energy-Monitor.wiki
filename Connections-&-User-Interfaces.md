The **IPEM, IoT Power Energy Monitor** board, has been designed to be flexible and whilst providing Energy Monitoring functionality, it also has other options for experimenting.

Connections have been designed to be straight forward, whilst allowing the board to neatly fit inside an enclosure - if required.

![IPEM ESP32 ATM90E32 ATM90E36 IoT Power Energy Monitor Board Connections](https://ditronix.net/wp-content/uploads/2023/02/IPEM-ESP32-ATM90E32-ATM90E36-IoT-Power-Energy-Monitor-Board-Connections-1-scaled.jpg)

**Board Connection and Interfaces**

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
 	<li>3 x Voltage Inputs (AC RMS)</li>
 	<li>1 x Phase Neutral CT Clamp</li>
 	<li>DMA Mode (Logging via SPI)</li>
 	<li>Power Modes Settings</li>
</ul>
</li>
</ul>
</li>
</ul>
<ul dir="auto">
 	<li><strong>AC Low Voltage</strong> Input (for Safety)
<ul dir="auto">
 	<li>Power safely derived from a SELV / Wall AC/AC Power Supply
<ul dir="auto">
 	<li>8 to 12V AC RMS</li>
 	<li>Examples GreenBrook DAT01A or TLC TC TR7</li>
</ul>
</li>
 	<li>Onboard <strong>3V3 DC SMPS</strong> Power Supply
<ul dir="auto">
 	<li>Power taken from AC Input</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>AC Voltage Measurement</strong>
<ul dir="auto">
 	<li>8 to 12V AC RMS  via a Transformer
<ul dir="auto">
 	<li>Can be taken from AC Power Input</li>
 	<li>3 x AC Low Voltage Inputs</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>USB</strong>
<ul dir="auto">
 	<li>Arduino <strong>Wemos D1 Compatible</strong> USB Interface
<ul dir="auto">
 	<li>On-board Micro USB Socket</li>
 	<li>Flashing and Programming</li>
 	<li>Example wemos_d1_mini32</li>
 	<li>Can also used to power the board</li>
 	<li>Debugging</li>
</ul>
</li>
</ul>
</li>
</ul>
<ul dir="auto">
 	<li><strong>USER GPIO/UART</strong>
<ul dir="auto">
 	<li>2 GPIO for User (GP16 and GP17)</li>
 	<li>UART Interfacing (UART 2)</li>
</ul>
</li>
 	<li><strong>Reset Button</strong></li>
 	<li>User <strong>Programmable Button / Link </strong>
<ul dir="auto">
 	<li>Connected to GP26</li>
</ul>
</li>
 	<li><strong>OLED / I2C</strong>
<ul dir="auto">
 	<li>With configurable Ground and 3V3 Header Pins</li>
</ul>
</li>
 	<li><strong>RGB Status LED</strong>
<ul dir="auto">
 	<li>User Configurable via GPIO</li>
</ul>
</li>
 	<li><strong>Power LED</strong>
<ul dir="auto">
 	<li>On 3V3</li>
</ul>
</li>
 	<li><strong>ATM CT LEDs</strong>
<ul dir="auto">
 	<li>CF1 - Active</li>
 	<li>CF2 - ReActive</li>
 	<li>CF3 - Fundamental</li>
 	<li>CF4 - Harmonic</li>
</ul>
</li>
</ul>