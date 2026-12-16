---
title: OP151XGS
tags:
  - OP151XGS
  - ZISACOM
  - XGSPON-ONU-STICK
  - PRX126
---

# OP151XGS [^1] [^2]

![OP151XGS](op151xgs/op151xgs.webp)

## Specifications

|             |                                                          |                |
| ----------: | -------------------------------------------------------- | -------------- |
| __SoC__     | PRX126 @ 400 MHz - MIPS interAptiv 34Kc                  | [Architecture] |
| __NAND__    | 128 MB *(1 Gbit)*                                        |                |
| __RAM__     | 1 GB                                                     |                |
| __BOSA__    | SC/APC - Tx: 1270 nm / Rx: 1577 nm                       |                |
| __Power__   | 3.3 V, < 3 W *(Industrial temp: -40 °C to 85 °C)*        |                |
| __EEPROM__  | :check_mark: *(A0h / A2h DDM)*                           |                |
| __UART__    | Rx: pin 7 / Tx: pin 2 - 115200-8-1-N                     |                |

### Firmware

Ships with the official [8311 community firmware] pre-installed.

|             |                                                          |                |
| ----------: | -------------------------------------------------------- | -------------- |
| __IP__      | [192.168.11.1](https://192.168.11.1/)                    |                |
| __HTTP(S)__ | :check_mark: *(Default user: `root`, no password)*       |                |
| __SSH__     | :check_mark:                                             |                |

 [Architecture]: #architecture
 [8311 community firmware]: https://github.com/djGrrr/8311-was-110-firmware-builder/releases

{% include 'ont/prx126-architecture.md' %}

## Supported Standards & Optical Parameters

- **Standards**: ITU-T G.9807.1 / G.9807.2 (XGS-PON), G.987.2 (XG-PON), G.988 (OMCI)
- **Line Rate**: 9.953 Gb/s symmetrical upstream / downstream (up to 20 km SMF)
- **Tx Optical Power**: 4 to 9 dBm
- **Rx Sensitivity / Overload**: -29 dBm / -9 dBm
- **Configurable PON Parameters**: PON Serial Number (ONT ID), Vendor ID, Equipment ID, Logical ONU ID (LOID), Logical Password, MAC Address

{% include 'ont/host-interface.md' %}

[^1]: <https://www.zisacom.com/shop/122111-op151xgs-xgspon-onu-sfp-60>
[^2]: <https://github.com/ZISACOM/OP151XGS-XGSPON-Docs>
