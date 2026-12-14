# Bottle Recycle: PET Bottle to 3D-Printer Filament

A Recreator 3D MK6 "Fun Size" machine that I built to turn PET drink bottles into 3D-printing filament by pultrusion, with my own Arduino controller for the hotend temperature and the spool motor.

![Type: Guided build](https://img.shields.io/badge/Type-Guided%20build-blue)
![Status: Archived](https://img.shields.io/badge/Status-Archived-lightgrey)
![Category: Embedded](https://img.shields.io/badge/Category-Embedded-purple)
![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?logo=arduino&logoColor=white)
![PID](https://img.shields.io/badge/Control-PID-informational)

![Bottle Recycle poster: cut, form and wind, from PET bottle to filament](project_poster.png)

▶️ [Watch the machine running](https://youtube.com/shorts/fKzB53I-jQc?feature=share)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [File guide](#files)
- [Project photos](#photos)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

This project was about **recycling plastic for my 3D printer**. It came from a very practical need: I produce a lot of plastic waste, and it could become 3D-printing filament.

It worked: I printed a **test cube**. But **recycled PET isn't very printable**. The cube wasn't precise enough, bed adhesion was poor and layer adhesion was poor too. So I barely finished the project and then **discontinued it**, because it isn't very effective.

<a id="operation"></a>
## ⚙️ How It Works

1. **Cut:** the bottle cutter slices the bottle wall into a continuous strip.
2. **Form:** the strip is pulled through a heated nozzle, which shapes it into filament.
3. **Wind:** a motorised spool pulls the plastic and collects the filament. Because the plastic is pulled, not pushed, the process is called **pultrusion**.

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| Recreator 3D MK6 Fun Size (open design) | Mechanics: bottle cutter, hotend mount, spooler | Printed and assembled the parts |
| Arduino Uno + PCB (Gerber files in the repo) | Controller | Built the electronics and adapted the sketch |
| PID on the hotend (thermistor + PWM) | Keeps the nozzle temperature | Configured the PID loop (default 220 °C, range 190–230 °C) |
| Stepper motor + driver | Turns the spool | Wired step/dir and set the speed |
| OLED SSD1306 + rotary encoder | Settings menu: temperature, speed, motor on/off | Wired and tested them |

### 🔍 Engineering Spotlight: Temperature control with PID

**Why I used it:** PET must be formed in a narrow temperature window: too cold and it doesn't shape, too hot and it gets ruined.

**Implementation:** [`my_bottle_recycler_sketch.ino`](my_bottle_recycler_sketch/my_bottle_recycler_sketch.ino) reads the thermistor on A2, runs a PID loop (`Kp=80`, `Ki=35`, `Kd=80`) and drives the heater by PWM on pin 9. The encoder sets the target temperature and the spool speed shown on the OLED. The sketch is based on [The DIY Life PET bottle recycler guide](https://www.the-diy-life.com/pet-bottle-recycler-part-1-using-an-arduino-uno-r4-to-control-a-3d-printers-hotend/).

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`my_bottle_recycler_sketch/my_bottle_recycler_sketch.ino`](my_bottle_recycler_sketch/my_bottle_recycler_sketch.ino) | Controller: PID temperature, stepper, OLED menu |
| [`Gerber-PCB-Filament-Recycler-Uno/`](Gerber-PCB-Filament-Recycler-Uno) | PCB manufacturing files for the Uno controller |
| `the-recreator-3d-*` folders | STL files and PDFs of the MK6 Fun Size and the bottle cutter |
| `*.zip` libraries | PID, thermistor and SSD1306 libraries used by the sketch |
| [`useful_links.txt`](useful_links.txt) | Source guides and design pages |

<a id="photos"></a>
## 🖼️ Project Photos

![Electronics inside the base: Arduino with a protoboard shield and stepper driver, next to the spooler and hotend](media/electronics_inside.jpg)

*Inside the build: the Arduino controller in the base, with the spooler gears and the hotend behind it.*

![Render of the assembled Recreator 3D MK6 Fun Size](media/mk6_assembled.png)

*The assembled MK6 Fun Size design.*

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** printed, assembled and wired the machine and tested the filament.
- Mechanical design: [Recreator 3D MK6 Fun Size](https://www.printables.com/model/352729-the-recreator-3d-mk6-fun-size-a-diy-pet1-plastic-b) ([recreator3d.com](http://recreator3d.com/)). Controller based on The DIY Life guide.

<a id="future"></a>
## 🔭 Future Work

- **What I'd do differently:** PET recycled this way is hard to print well (precision, bed and layer adhesion), so the project is discontinued.
