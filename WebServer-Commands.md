The **IPEM WebServer** [Code](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Code/IPEM_1_Test_Code_ATM90E32_ATM90E36), includes the below.

  **WebServer URL Commands.**  _An example is http://ipaddress/pwm-on  e.g. http:192.168.0.5/pwm-on_
   * /**pwm-local** - This is Enable PWM to take use Local Power reading from specificed variable and output.
   * /**pwm-remote** - This is Enable PWM to take use Remote Power reading from specificed variable and output.
   * /**pwm-on** - This is Enable PWM to take use Local Power reading from specificed variable and output.
   * /**pwm-off** - This is Turn Off PWM Output
   * /**pwm-test** - This will turn on a test PWM Loop and output


   * /**dac-local** - This is Enable DAC to take use Local Power reading from specificed variable and output.
   * /**dac-remote** - This is Enable DAC to take use Remote Power reading from specificed variable and output.
   * /**dac-on** - This is Enable DAC to take use Local Power reading from specificed variable and output.
   * /**dac-off** - This is Turn Off DAC Output
   * /**dac-test** - This will turn on a test DAC Loop and output

Using this URL structure, you are able to directly control the IPEM board, from the same IP as the OTA, or control from Home Automation, such as Domoticz.

The DAC Test includes three modes.  Modes 0 = Dynamic Output based on CT Power. 1 = Sinewave (Default 10Hz).  2 = Fixed Test Voltage.  This being used for calibration etc.

The DAC control includes the ability to Set Fixed DAC Output from Remote Value, or Leave to Dynamic CT Power Values (WIP)

_Work is underway, so the WebServer Page will also include additional information / buttons, relating to this._