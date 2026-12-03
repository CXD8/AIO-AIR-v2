# AIO-AIR-V2

A compact ESP32 based air-quality monitor combining dedicated sensors for CO₂, particulate matter, VOCs, NOx, temperature and humidity.
This is a compact, custom air quality monitor built around the ESP32-S3. I designed it to be an all-in-one solution for tracking environmental data, giving me a much better understanding of the air quality in my workspace.  

# PCB
![Alt text](https://github.com/CXD8/AIO-AIR-v2/blob/71408ca1630c75612f7a3e87ab16bef816e1d59f/pcb/images/AIO-AIR-v2-pcb-front.PNG)
# Assembly
![Alt text](pcb/images/cad_new.png)
![Alt text](pcb/images/assem2.png)
![Alt text](pcb/images/assem1.png)

# Schematic
![Alt text](https://github.com/CXD8/AIO-AIR-v2/blob/main/pcb/sch/sch.PNG)

## Features

- **True NDIR CO₂ measurement w/ temperature and humidity** Sensirion SCD30
- **Particulate monitoring** Sensirion SPS30
  - PM1.0
  - PM2.5
  - PM4.0
  - PM10
- **VOC & NOx monitoring** Sensirion SGP41
- **240×320 colour TFT display**
- **ESP32-S3 powered**
- **Wi-Fi connectivity**
- **Home Assistant integration**
  - Live sensor data
  - Individual sensor controls
  - Remote sensor enable/disable
  - Historical data
- **Real-time air-quality status indicators**
- **Compact all-in-one design**

## How to Use

### 1. Flash the Firmware using Ardiuno IDE

### 2. Connect the Sensors
Solder connections respectively from the sensors TX to RX, GND to GND, POWER to POWER as per silkscreen.

### 3. Configure Wi-Fi

Enter your Wi-Fi credentials in the firmware configuration

Flash the firmware after changing the credentials.

### 3. Home Assistant
Once connected to Wi-Fi, the device can be added to **Home Assistant**.

Home Assistant provides access to the sensor readings and allows supported sensor settings to be changed remotely, including:

- Sensor enable/disable
- Historical data
- more

| Item | References | Value | Footprint | Quantity | Unit Price (USD) | Total (USD) | Link |
|---:|:---|:---|:---|---:|---:|---:|:---|
| 1 | C1, C4, C6, C9, C11, C13, C14, C16, C19 | CL10B104KB8NNNC | CL10B104KB8NNNC | 9 | $0.0082 | $0.0738 | [LCSC](https://www.lcsc.com/product-detail/C1591.html) |
| 2 | C2, C10, C17, C18 | CL10A106KP8NNNC | CL10A106KP8NNNC | 4 | $0.0308 | $0.1232 | [LCSC](https://www.lcsc.com/product-detail/C19702.html) |
| 3 | C5, C7, C12, C15 | CL10A226MP8NUNE | CL10A226MP8NUNE | 4 | $0.0435 | $0.1740 | [LCSC](https://www.lcsc.com/product-detail/C86295.html) |
| 4 | R1, R4 | RC0603FR-0710KL | RC0603FR-0710KL | 2 | $0.0034 | $0.0068 | [LCSC](https://www.lcsc.com/product-detail/C98220.html) |
| 5 | R2, R3 | RC0603FR-075K1L | RC0603FR-075K1L | 2 | $0.0023 | $0.0046 | [LCSC](https://www.lcsc.com/product-detail/C105580.html) |
| 7 | U1 | ESP32-WROOM-32U_8MB | ESP32-WROOM-32U_8MB | 1 | $4.5341 | $4.5341 | [LCSC](https://www.lcsc.com/product-detail/C328062.html) |
| 8 | U2 | AP2114H-3_3TRG1 | AP2114H-3_3TRG1 | 1 | $0.2319 | $0.2319 | [LCSC](https://www.lcsc.com/product-detail/C150716.html) |
| 10 | U5 | DISPLAY | 2_54-1_4 | 1 | $8.50 | $8.50 | [AliExpress](https://www.aliexpress.com/item/1005012793358185.html) |
| 12 | SW1 | TS-1088-AR02016 | TS-1088-AR02016 | 1 | $0.0504 | $0.0504 | [LCSC](https://www.lcsc.com/product-detail/C720477.html) |
| 13 | CN1 | SGP41 | PH2_0-4P | 1 | $9.01 | $9.01 | [Sensirion](https://sensirion.com/products/catalog/SGP41) |
| 14 | CN2 | SCD30 | B5B-PH-K-S-_LF_SN | 1 | $47.36 | $47.36 | [Sensirion](https://sensirion.com/products/catalog/SCD30) |
| 15 | CN3 | SPS30 | B5B-PH-K-S-_LF_SN | 1 | $38.99 | $38.99 | [Sensirion](https://sensirion.com/products/catalog/SPS30) |
| 16 | CN4 | LUX SENSOR | B5B-PH-K-S-_LF_SN | 1 | $2.10 | $2.10 | [AliExpress](https://www.aliexpress.com/item/1005007790877449.html) |
| 17 | USB1 | TYPE-C_16P_QTWT | TYPE-C_16P_QTWT | 1 | $0.0713 | $0.0713 | [LCSC](https://www.lcsc.com/product-detail/C5187472.html) |
| 18 | -	| PCB + Shipping | - | 1 | 30 | 30 | jlcpcb.com |
| **TOTAL** | | | | ** ** | | **$142** | |

Changelog:
- Reworking housing for an open design. Easier Assembly.
