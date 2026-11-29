# Starbie 

Starbie is a custom PCB featuring a small OLED display, motion sensing, and buttons that let you play with a digital pet.

<img width="426" height="390" alt="image" src="https://github.com/user-attachments/assets/dd3cc425-021f-4190-93ed-ba81bd461d19" />


##  Features

-  **Star-shaped PCB** 
-  **128 x 64 OLED screen** 
-  **2 buttons** 
-  **MPU6050 Accelerometer and Gyroscope** 
-  **DHT11 sensor** 

## Project Overview
To build Starbie, I had to design the circuits, build the PCB and finally make the software.

I split the project into three main parts:
- Schematic design: Connected the components in Kicad
- PCB Design: Designed the PCB in Kicad
- Code: Edited the program using the Arduino IDE

### Schematic
The first step of the project was making circuit schematic in KiCad. 

I installed the necessary footprint and symbol libraries and then connected the components. 

The schematic shows how the XIAO ESP32-C3, OLED display, other components are connected. 

![Starbie schematic](https://github.com/user-attachments/assets/8b46631c-d966-47de-a254-decbc8f90cf0)

### PCB Layout

The next step was to convert the schematic into a PCB. I imported
all the components and arranged them onto a star shaped PCB into KiCad's PCB Editor.

Then, I routed the traces to connect the pads. 

Finally, I added  artwork and my initials to the F.Silkscreen layer.

<img width="452" height="393" alt="image" src="https://github.com/user-attachments/assets/2ab789e0-04d5-4612-a99f-db8079d1bed6" />


### Firmware and Digital Pet

For the code and firmware, I added a sparkle trail effect to make
the animations more interesting and my own custom bitmap pet. 

![Starbie firmware and digital pet](https://github.com/user-attachments/assets/2725b172-63ad-4cc7-bb97-32b7d4c790d4)

##  Bill of Materials (BOM)

List of components used to build Starbie. Includes suppliers and costs. All prices are in CAD.

| Component | Qty. | Supplier | Cost/Item | Total Cost |
|---|---:|---|---:|---:|
| [Seeed Studio Grove OLED Yellow & Blue Display 0.96" (SSD1315) V1.0](https://ca.robotshop.com/products/seeedstudio-grove-oled-yellow-blue-display-096-in-ssd1315-v10) | 1 | RobotShop | $7.86 | $7.86 |
| [6 DOF Gyro, Accelerometer IMU — MPU6050](https://ca.robotshop.com/products/6-dof-gyro-accelerometer-imu-mpu6050?variant=42411369627799) | 1 | RobotShop | $18.43 | $18.43 |
| [Cherry MX2A Red Keyswitch](https://ca.robotshop.com/products/cherry-mx2a-red-keyswitch) | 2 | RobotShop | $2.79 | $5.58 |
| [Seeed Studio XIAO ESP32-C3](https://ca.robotshop.com/products/seeedstudio-xiao-esp32c3-tiny-mcu-w-wi-fi-ble?variant=42740657782935) | 1 | RobotShop | $8.50 | $8.50 |
| [DHT11 Temperature & Humidity Sensor Module Breakout](https://ca.robotshop.com/products/dht11-temperature-humidity-sensor-module-breakout?variant=42412120277143) | 1 | RobotShop | $2.16 | $2.16 |
| [Custom PCB](https://cart.jlcpcb.com/quote?spm=jlcpcb.Public.2006) | 1 | JLCPCB | $15.53 | $15.53 |
| [10 kΩ Resistor](https://ca.robotshop.com/products/sparkfun-resistor-10k-ohm-pth-20-pack) | 1 | RobotShop | $1.36 | $1.36 |
| [Cherry MX Keycap — R2 (Opaque Black)](https://ca.robotshop.com/products/cherry-mx-keycap-r2-opaque-black) | 2 | RobotShop | $1.50 | $3.00 |
| **Estimated shipping** | — | — | — | **$21.97** |
| **Grand Total** | | | | **$84.39** |


##  Controls

Starbie uses two  buttons and motion input for the digital pet.

| Input | Action |
|---|---|
| **Button 1** | Opens the radial menu |
| **Tilt the board** | Moves the menu selection |
| **Button 1 while the menu is open** | Confirms the selected action |
| **Button 2** | Toggles the statistics display |
| **Shake the board** | Increases joy by 5, decreases energy by 2, and decreases fullness by 1 |

### Radial Menu

The radial menu contains four actions for caring for the pet.

| Direction | Action | Joy Change | Energy Change | Fullness Change |
|---|---|---:|---:|---:|
| Up | **NAP** | +1 | +18 | -4 |
| Right | **PLAY** | +12 | -9 | -5 |
| Down | **FEED** | +3 | +2 | +18 |
| Left | **PET** | +7 | 0 | 0 |

##  Hardware Connections

Pin assignments for the XIAO ESP32-C3:

| Component | Signal | XIAO ESP32-C3 Pin |
|---|---|---|
| OLED display | SDA | D4 / GPIO6 |
| OLED display | SCL | D5 / GPIO7 |
| MPU6050 | SDA | D4 / GPIO6 |
| MPU6050 | SCL | D5 / GPIO7 |
| DHT11 sensor | Data | D1 / GPIO3 |
| Button 1 | Input | D2 / GPIO4 |
| Button 2 | Input | D3 / GPIO5 |


##  Firmware

Starbie's firmware is written in C++ for the Arduino environment

### How It Works

- The SSD1306 OLED shows the pet sprite and stats
- The MPU6050's accelerometer detects shaking and tilting
- The DHT11 provides temperature and humidity readings

The firmware is configured for a 128 × 64 display and uses a 32 × 32 pixel pet bitmap.

### Required Libraries

Install the following libraries through the Arduino IDE Library Manager:

- `Adafruit GFX Library`
- `Adafruit SSD1306`
- `Adafruit MPU6050`
- `Adafruit Unified Sensor`
- `DHT sensor library`

### Uploading the Firmware

1. Install the Arduino IDE.
2. Install the libraries listed above.
3. Connect the XIAO ESP32-C3 to your computer.
4. Open the Starbie firmware `.ino` file.
7. Upload the firmware to the microcontroller.

### Manufacturing Files

| File | Purpose |
|---|---|
| `.kicad_sch` | Schematic |
| `.kicad_pcb` | PCB layout |
| `.kicad_pro` | KiCad project settings |
| Gerber files | PCB fabrication layers |
| Firmware `.ino` | Arduino firmware |
| `README.md` | Project documentation |


---


