# Mimo 🤖

Mimo is a small desktop robot that I have been working on using the Seeed Studio XIAO ESP32-S3. The idea was to make a little robot that can show different expressions and do some basic things like displaying time and weather.

I designed the PCB in KiCad and made the enclosure in Fusion 360. It also has an OLED display, a touch sensor, a speaker and Wi-Fi connectivity. Most of the work involved designing the electronics, making everything fit inside the case and getting the different features working together.

## Design and Development

<img width="1029" height="394" alt="Mimo schematic" src="https://github.com/user-attachments/assets/add99e50-c9e0-4e2b-8fdd-ad9473f4257e" />

<img width="387" height="419" alt="Mimo circuit design" src="https://github.com/user-attachments/assets/fba7a5a6-e467-42c4-95ef-a1c63459a08d" />

<img width="447" height="506" alt="Mimo schematic design" src="https://github.com/user-attachments/assets/32961bbe-4a90-4163-aad1-a1bef523eef8" />

<img width="624" height="512" alt="Mimo final PCB" src="https://github.com/user-attachments/assets/32c484b4-45d3-4edb-b857-6cbf87a9d06c" />

<img width="585" height="436" alt="image" src="https://github.com/user-attachments/assets/fdf8d6af-5acc-4da6-b290-c3eabdbc51a1" />

<img width="448" height="368" alt="image" src="https://github.com/user-attachments/assets/3f8fbd7d-b48c-4db9-bde8-0db1a7b3ac00" />



## Features

- Animated eyes with different expressions
- 2.42" SSD1309 OLED display
- TTP223 touch sensor
- Wi-Fi connection
- Weather information from an online API
- Real-time clock
- MAX98357A audio amplifier
- Speaker for sound effects
- Li-Po battery power
- Physical ON/OFF switch
- Custom PCB designed in KiCad
- 3D-printed case designed in Fusion 360

## How It Works

When Mimo is turned on, it starts showing its eye animations on the OLED. I added a TTP223 touch sensor so that the user can switch between different modes just by touching it.

The modes work like this:

| Touch | What happens |
|---|---|
| First touch | Shows the time |
| Second touch | Shows the weather |
| Third touch | Goes back to eye animations |

For the time, the ESP32 connects to an NTP server. For weather, it gets the current temperature and weather condition using the Open-Meteo API. The MAX98357A is used to drive the speaker and play simple sound effects.

## Hardware

| Component | Purpose |
|---|---|
| Seeed Studio XIAO ESP32-S3 | Main microcontroller |
| 2.42" SSD1309 OLED | Displays eyes and information |
| TTP223 | Touch sensor |
| MAX98357A | Audio amplifier |
| Speaker | Plays sound effects |
| Li-Po Battery | Power supply |
| Physical Switch | Turns Mimo ON/OFF |
| Custom PCB | Connects the electronics |

## Software

I am using Arduino IDE and C++ for the firmware.

Some of the libraries and technologies used in the project are:

- ESP32 Arduino Core
- U8g2
- ArduinoJson
- Wi-Fi
- HTTPClient
- I2S audio
- Open-Meteo API
- NTP time synchronization

## Project Structure

```text
Mimo/
├── firmware/
│   └── mimo.ino
├── pcb/
│   └── KiCad/
├── case/
│   └── Fusion360/
├── README.md
└── LICENSE
```

## PCB

I designed the Mimo PCB in KiCad to connect the main components together. It includes connections for the XIAO ESP32-S3, OLED, touch sensor, audio amplifier and power system.

The main goal was to keep the wiring organised and make the board small enough to fit inside the enclosure. I also added mounting points so the PCB can be fixed to the base.

## 3D-Printed Enclosure

I made the enclosure in Fusion 360. I wanted it to have a simple cube-like shape with two small horns on the sides, but it also needed enough space inside for all the electronics.

The case is made of two main parts: the outer shell and the base chassis. This makes it easier to install the components and access them later if something needs to be repaired.

### 1. Outer Shell

The shell is the main cube-shaped cover of Mimo. It is open from the bottom and has a few openings for the components.

- The front has a window for the OLED display.
- The back has a grille for the speaker.
- One side has an opening for the USB-C port.
- There is a horn glued on each side.

The electronics are not directly attached to the shell. They are all mounted on the base chassis instead.

### 2. Base Chassis

The base chassis holds the internal electronics, including the PCB, OLED and speaker. It works like a small sled that slides into the bottom of the outer shell.

Once everything is installed, the base is pushed into the shell and secured with four M3 screws, one at each corner. This also means that when I open the case, the electronics come out together with the base and I don't have to disconnect all the wiring.

### Opening the Case

To open Mimo, first disconnect the USB-C cable and turn the robot upside down on a soft cloth. Remove the four M3 screws from the corners of the base.

After removing the screws, carefully pull the base chassis out of the shell. The PCB, OLED and speaker stay attached to the base, so the internal electronics can be accessed without removing each component separately.

### Closing the Case

Before putting the base back, check that the OLED is facing the front window, the speaker is lined up with the rear grille and the USB-C port is facing the side opening.

Slide the base straight into the shell. The fit is quite tight, with around 0.2 mm clearance on each side. After that, tighten the four M3 screws in a cross pattern. They should only be tightened until they feel secure, not forced.

One small thing when putting the screws back: turn each screw backwards gently until you feel it click into its old thread, then tighten it. This helps avoid damaging the threads in the 3D-printed plastic.

### How the Components Are Mounted

I installed the parts in the following order:

1. **Horns:** The two horns are glued onto the sides of the outer shell.
2. **PCB mounting nuts:** M2 nuts are pressed into the mounting standoffs on the base chassis.
3. **Speaker:** The speaker goes into its pocket and is held in place with a retainer strap using two M2×6 self-tapping screws.
4. **OLED:** The OLED is mounted on its upright using four M2×6 self-tapping screws. These need to be tightened carefully because the display is delicate.
5. **PCB:** The PCB is fixed to the base using two M2×10 screws that go into the mounting nuts. The USB-C connector should face the side opening.
6. **Wiring:** Finally, the cables are connected and the electronics are tested before closing the case.

### 3D Printing

The enclosure parts were designed in Fusion 360 for 3D printing. The shell and base are separate parts, which makes assembly and maintenance easier.

The print-plate layout is shown below.

![Mimo production print plate](productionFocused_iso.png)

## Everyday Use

Mimo can be turned on and off using the physical switch. The USB-C port can also be used to upload new firmware without opening the case, as long as the port is accessible.

Once it is running, just touch the sensor to switch between the different modes.

## Future Improvements

There are still a few things I would like to add or improve:

- More eye animations and expressions
- More touch interactions
- Better weather animations
- Battery level display
- More sound effects
- Sleep and wake animations
- Some extra interactive features

## Project Status

Mimo is an ongoing project. The PCB, enclosure and basic firmware features have been developed, but there are still things I want to improve. I plan to keep working on the animations, sounds and overall design.

## License

This project is open source. See the LICENSE file for details.
