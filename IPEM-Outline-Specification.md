![IPEM ESP32-ATM90E3x-SDK-1.2302-101-PCB-SMD-BETA-1](https://ditronix.net/wp-content/uploads/2023/02/IPEM-ESP32-ATM90E3x-SDK-1.2302-101-PCB-SMD-BETA-1-scaled.jpg)

<p dir="auto">The <strong>IPEM IoT Power Energy Monitor</strong> board main features:</p>

<ul dir="auto">
 	<li><strong>Compact</strong> and <strong>Flexible Design</strong> SDK Board
<ul dir="auto">
 	<li>All connections are <strong>low voltage</strong>, for <strong>safe operation</strong></li>
 	<li><strong>Easy to interface</strong></li>
</ul>
</li>
 	<li><strong>Espressif</strong> <strong>ESP32</strong> <strong>WROOM <em>Options</em></strong>
<ul dir="auto">
 	<li><strong>ESP32-WROOM-32E-N4</strong>
<ul dir="auto">
 	<li>Integral Antenna Wireless and Bluetooth</li>
</ul>
</li>
 	<li><strong>ESP32-WROOM-32UE-N4</strong>
<ul dir="auto">
 	<li>Ext Antenna - U.FL Socket</li>
 	<li>Wireless and Bluetooth</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>ATM90E3x <em>Options</em></strong>
<ul dir="auto">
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
 	<li>Power Modes Settings</li>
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
 	<li><strong>24C64</strong> EEPROM
<ul dir="auto">
 	<li>Parameter Settings</li>
 	<li>Logging</li>
</ul>
</li>
 	<li><strong>OLED I2C</strong>
<ul dir="auto">
 	<li>I2C Interface</li>
 	<li>OLED I2C Connector
<ul dir="auto">
 	<li>Configurable Power Pins</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>AC Low Voltage</strong> Input (for Safety)
<ul dir="auto">
 	<li>Power safely derived from a SELV / Wall AC/AC Power Supply
<ul dir="auto">
 	<li>8 to 12V AC RMS</li>
 	<li>Examples GreenBrook DAT01A or TLC TC TR7</li>
</ul>
</li>
</ul>
</li>
 	<li>Onboard <strong>3V3 DC SMPS</strong> Power Supply
<ul dir="auto">
 	<li>Power taken from AC Input</li>
</ul>
</li>
 	<li>Arduino <strong>Wemos D1 Compatible</strong> USB Interface
<ul dir="auto">
 	<li>On-board Micro USB Socket</li>
 	<li>Flashing and Programming</li>
 	<li>Example wemos_d1_mini32</li>
 	<li>Can also used to power the board</li>
 	<li>Debugging</li>
</ul>
</li>
 	<li>On Board <strong>NTC</strong> (PCB Ambient Temperature)
<ul dir="auto">
 	<li>ESP32 GP39 VN</li>
</ul>
</li>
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
 	<li><strong>Configurable Solder Jumpers</strong>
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
</ul>
</li>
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
 	<li>PCB designed to fit into an BMC enclosure
<ul dir="auto">
 	<li>Also allows for the display to be included, or not.</li>
</ul>
</li>
 	<li><strong>Size</strong> 70 mm x 53 mm</li>
</ul>