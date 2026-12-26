# IPEM Power and Energy Monitor

[DMA and waveform data](https://docs.ditronix.net/projects/ipem/DMA-Overview) — E32/E36 differences, board control options, S3 examples, code, tools and measured results.


<!-- ditronix-project-overview -->
The original IPEM E32 and E36 boards combine ESP32 processing with dedicated mains power and energy metering.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Code docs](https://docs.ditronix.net/code/IPEM-IoT-Power-Energy-Monitor/) · [GitHub Wiki](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki/Updates) · [Discussions](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Generation | Original IPEM platform; newer alternatives are listed below. |
| Meter variants | ATM90E32 or ATM90E36; match the firmware to the fitted IC. |
| Inputs | AC voltage references and current-clamp sensing. |
| Interfaces | I²C display and peripheral connections. |
| Resources | Retained board documentation and firmware examples. |
<!-- /ditronix-project-at-a-glance -->

These pages support the original IPEM E32 and E36 boards, which have been superseded by the current range.

## Compare current energy monitors

**[Compare DitroniX mains power and energy monitors](https://ditronix.net/pages/compare-mains-power-energy-monitors)** to choose an alternative for your sensing and connectivity requirements.

The following current models include an embedded MCU for onboard firmware:

- [IPEM S3-AI](https://docs.ditronix.net/projects/ipem-s3-ai/) — ESP32-S3.
- [IPEM SIX](https://docs.ditronix.net/projects/ipem-six/) — ESP32-C5.
- [IPEM Plus](https://docs.ditronix.net/projects/ipem-plus/) — ESP32-C5.
- [IPEM NB-IoT](https://docs.ditronix.net/projects/ipem-nb-iot/) — ESP32-C5.
- [EPEM E32 and E36](https://docs.ditronix.net/projects/epem/) — ESP32-C6.

[IPEM PiHat and PiHat Lite](https://docs.ditronix.net/projects/ipem-pihat/) are also available for Raspberry Pi or another external controller; they do not include an embedded MCU.

**For Installation, Flashing and Configuration information click [here](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki/Firmware-Configuration-and-Flashing)**

**IPEM with OLED**
![Display-Type-B](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20with%20OLED%20Display.jpg?raw=true)

**IPEM Example Real-Time Output to ThingSpeak**
![Display-Type-B](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20ThingSpeak%20Example.png?raw=true)
[https://thingspeak.com/channels/2179490](https://thingspeak.com/channels/2179490)

**IPEM Production - Connections**
![Display-Type-B](https://ditronix.net/wp-content/uploads/2023/02/IPEM-ESP32-ATM90E32-ATM90E36-IoT-Power-Energy-Monitor-Board-Connections-1-scaled.jpg?raw=true)

Dave Williams March 2024

DitroniX.net
