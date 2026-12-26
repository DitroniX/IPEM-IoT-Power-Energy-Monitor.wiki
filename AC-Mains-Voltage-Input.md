The IPEM, IoT Power Energy Monitor board, has been designed to be flexible and whilst providing Energy Monitoring functionality, it also has other options for experimenting.

**This information does NOT apply is using the board for full three phase power monitoring**

The board has 3 x AC Voltage Inputs (ATM_V1P, ATM_V2P and ATM_V3P). _By default, the AC Input Terminal Socket is configure to go to ATM_V1P only and the board is software configured to Single Voltage - which is fine for testing._

In order to correctly read Active Power, Apparent Power etc. with a single AC supply, you will need to:

**1)** Short ATM_V1P, ATM_V2P and ATM_V3P - which are the 1, 2 and 3 on the board.

**2)** Short the ATM V1P Jumper (All three pads).

![](https://hackster.imgix.net/uploads/attachments/1602068/2023-06-14_07_19_57_ewFaNNkXI9.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)

**The result of this simple modification, is that single AC input voltage from the 12V transformer, to the terminal block, will feed into all three AC voltage channels.**

NB.  You should normally leave the ATM_SINGLEVOLTAGE true, as you are sampling the single (common to all) AC Mains Voltage, irrespective of the current clamps, which could be on the mains tail, inverter etc.

<!-- transformer-analysis-links -->
## Transformer analysis and measured comparisons

See [AC Mains Transformer Analysis](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis) for the recorded setup, transformer comparisons, off-load voltages, waveform/THD examples and the meaning of the gain settings.

- The measurements were made on **IPEM S3-AI**, not this board. Check this board's metering IC, divider, input limits and control wiring before applying the method or selecting a transformer.
- SPI RMS calibration and raw-waveform DMA capability are different features. Do not assume an ATM90E32AS board supports the ATM90E36A streaming mode or runs the S3 firmware unchanged.
- [Related IPEM/EPEM voltage and transformer pages](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#other-ipem-and-epem-monitors) link the corresponding board-specific guides.

<!-- /transformer-analysis-links -->

DitroniX.net
