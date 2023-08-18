With the **IPEM** board in hand, you are not doubt eager to get it running, with minimal fuss or frustration - this quick guide will hopefully help.

![IPEM ESP32UE ATM90E32 IoT Power Energy Monitor Board](https://ditronix.net/wp-content/uploads/2023/07/IPEM-ESP32UE-ATM90E32-IoT-Power-Energy-Monitor-Board-scaled.jpg)

-   **Prerequisite. You will need to have PlatformIO installed.**
	-  If you do not have PlatformIO installed
		- Download and install official Free Microsoft [Visual Studio Code](https://code.visualstudio.com/download)
		- *PlatformIO IDE is built on top of VSCode*
		- Open **VSCode** **Package Manager**
		- Search for the official **PlatformIO** IDE Extension
		- Install **PlatformIO** IDE

![VSCode with PlatformIO](https://ditronix.net/wp-content/uploads/2023/08/IPEM-PlatformIO-Home.png)

-   **Initial Quick Check**
	- Connect a Micro USB cable to Computer and IPEM Board
	- The IPEM board has bring-up code already on it - so you can just test.
	- Open a Serial Monitor
		- A quick option is ArduinoIDE, or load a project in PlatformIO and use this.
		- Baud rate defaults to 115200
		- Change Serial monitor Baud rate, if different.
	- Press board Reset
		- This should display various hardware information and default readings.
	- The board is now ready for quick voltage and current testing, if you wished to do it now
		- Press and hold USER button on board for ~ 1 second, to update Serial monitor readings
	- If you have an OLED Display connected, this will update too.

![ArduinoIDE Serial Monitor](https://ditronix.net/wp-content/uploads/2023/08/IPEM-ArduinoISE-Serial-Monitor.png)

*IPEM with OLED in the enclosure (available in our shop)
*
![IPEM - Checking OLED Display (Cased)](https://ditronix.net/wp-content/uploads/2023/08/IPEM-with-OLED-Display-compress.jpg)

-   **First Flashing**
	- Board already hardware configured for baseline use
	- Board already software tested (using the below code)
	- Download folder [source code](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Code/IPEM_1_Test_Code_ATM90E32_ATM90E36)
	- Open folder using PlatformIO
		- Libraries should auto update as needed - saves hassle.
	- Check code compiles without any errors
	- Flash firmware via USB
	- Check Serial Monitor
		- This will display hardware information and default readings.

![IPEM PlatformIO - Serial Monitor](https://ditronix.net/wp-content/uploads/2023/08/IPEM-PlatformIO-Serial-Monitor.png)



-   **Initial Configuration**
	- Leave as defaults (for ATM90E32)

-   **Setup WiFi**
	- Goto 'WiFi-OTA.h'
		- Enter SSID / Password
		- Static IP Required?
			- Enter IP, or leave for DHCP
	- Check WebServer
		- Open Web Browser using board IP address

![IPEM PlatformIO - WiFi Settings](https://ditronix.net/wp-content/uploads/2023/08/IPEM-PlatformIO-WiFi-Settings.png)

*Web Browser Example Pages*

![IPEM Push OTA Web Home Page](https://ditronix.net/wp-content/uploads/2023/07/IPEM-Push-OTA-Web-Home-Page.png)

![IPEM Push OTA Web Upload Page](https://ditronix.net/wp-content/uploads/2023/08/IPEM-Push-OTA-Web-Upload-Page.png)

-   **Connect Mains transformer.**
	- Connect 12V AC, to board AC In.
	- If only single voltage, connect V1, 2 and 3.
		+ Board will work OK without these connections but CT2 and CT3 Power Readings may not show.
	- Reset board and check Voltage

![IPEM - Greenbrook DAT01A AC Bell Transformer](https://ditronix.net/wp-content/uploads/2023/07/Greenbrook-DAT01A-AC-Bell-Transformer-compress.jpg)

-   **Connect CT Clamp(s)**
- Reset board and check Power readings

**The board is now ready.**

![IPEM with OLED Display](https://ditronix.net/wp-content/uploads/2023/08/IPEM-with-OLED-Display-compress.jpg)