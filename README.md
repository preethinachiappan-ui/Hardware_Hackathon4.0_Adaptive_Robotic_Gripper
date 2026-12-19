# Hardware_Hackathon4.0_Adaptive_Robotic_Gripper

> **[ADD ONE-LINE TAGLINE — e.g., Button-triggered, self-locking adaptive robotic gripper built for Hardware Hackathon 4.0 (PCB Cupid).]**

![Hero image of the robotic gripper](images/hero.jpg)
**[ADD HERO IMAGE: Save your best overall photo as `images/hero.jpg`]**

---

## 📋 Table of Contents

- [Problem Statement](#problem-statement)
- [Target Users](#target-users)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [Wiring](#wiring)
- [Bill of Materials](#bill-of-materials)
- [Build Instructions](#build-instructions)
- [CAD and PCB Links](#cad-and-pcb-links)
- [Firmware](#firmware)
- [FirmGen Task List Screenshots](#firmgen-task-list-screenshots)
- [Photos](#photos)
- [Demo Video](#demo-video)
- [Current Limitations](#current-limitations)
- [Team](#team)
- [Repository Structure](#repository-structure)
- [Acknowledgements](#acknowledgements)
- [Submission Checklist](#submission-checklist)

---

## ❓ Problem Statement

**[EDIT IF NEEDED]**

Many low-cost robotic grippers either require continuous motor power to hold an object, crush delicate items due to open-loop control, or fail to adapt to irregular shapes without complex actuators. This project explores a single-button, self-locking adaptive gripper that confirms object presence, slows down before contact, classifies basic surface types, holds its grip with the stepper motor powered off, and verifies a clean release on an onboard OLED display.

---

## 🎯 Target Users

**[EDIT IF NEEDED]**

- **Students and makers** learning mechatronics, PCB integration, and closed-loop sensor control.
- **Robotics hobbyists** needing a compact, battery-powered adaptive gripper with a 0–70 mm opening.
- **Prototyping and education labs** demonstrating fin-ray compliance and self-locking scroll-disc mechanisms.
- **Hackathon and competition teams** looking for a modular ESP32-C6 gripper baseline.

---

## ✨ Key Features

- **Adaptive Fin-Ray Jaws (0–70 mm):** Two 3D-printed PLA fin-ray jaws conform to object shapes across a 0–70 mm opening range.
- **Self-Locking Scroll-Disc Mechanism:** Holds the object mechanically with the stepper motor turned off, reducing power draw during holds.
- **Single-Button Operation:** One push button triggers both gripping and releasing.
- **Multi-Sensor Feedback:**
  - **HC-SR04** ultrasonic sensor confirms object presence and range.
  - **DRV5032** Hall-effect sensor detects home position (zero) and jaw contact.
  - **2 × TTP223** capacitive touch sensors classify metal/organic vs plastic objects.
  - **ACS712** current sensor monitors motor current during release verification.
- **Onboard Status UI:** 0.96" OLED display provides live feedback (including `"RELEASED OK"` after release verification).
- **Custom PCB (`hh4_pcb`):** Integrates the **U1 GLYPH C6 (ESP32-C6)** microcontroller with motor driver, power, and sensor connections on a 2-layer FR4 board (125.05 × 77.55 mm).
- **Battery Powered:** Runs on 3 × 18650 cells (11.1 V) with an LM2596 buck converter stepping voltage down to 5 V.

---

## ⚙️ How It Works

### Mechanism Overview

![Scroll-disc and fin-ray jaw mechanism diagram](docs/diagrams/mechanism-diagram.png)
**[ADD DIAGRAM: Save a clear diagram of the scroll-disc and fin-ray jaws as `docs/diagrams/mechanism-diagram.png`]**

A NEMA 17 stepper motor (driven by an A4988 driver) rotates a 3D-printed scroll disc that drives two compliant fin-ray jaws inward or outward along a 0–70 mm opening. Because the scroll disc is self-locking, the jaws stay clamped even after the motor is disabled.

### Grip Sequence

1. **Home:** Jaws close until the DRV5032 Hall-effect sensor reports zero.
2. **Trigger & Confirm:** On button press, the HC-SR04 ultrasonic sensor confirms an object is present.
3. **Two-Stage Close:** The stepper closes fast initially, then slows down as the jaws approach the object.
4. **Contact & Classification:** The Hall sensor detects contact, and the two TTP223 touch sensors classify the object as metal/organic vs plastic.
5. **Squeeze & Lock:** Extra squeeze steps are applied, then the motor is turned off while the spiral scroll disc mechanically holds the grip.
6. **Release:** On the next button press, the jaws open to **object width + 20 mm**.
7. **Release Check:** The gripper checks the Hall sensor, touch sensors, ultrasonic sensor, and ACS712 motor current sensor; when clear, the OLED displays **`"RELEASED OK"`**.

---

## 🔌 Wiring

![System wiring diagram](docs/diagrams/wiring-diagram.png)
**[ADD DIAGRAM: Save your wiring schematic/block diagram as `docs/diagrams/wiring-diagram.png`]**

### Power Distribution

- **Battery Pack:** 3 × 18650 cells in series (11.1 V nominal).
- **5 V Rail:** LM2596 buck converter steps 11.1 V down to 5 V **[CONFIRM: list exact components fed by 5 V vs 11.1 V vs 3.3 V]**.

### Pin Map — U1 GLYPH C6 (ESP32-C6)

| GPIO Pin | Connected Module | Signal / Function | Notes |
| --- | --- | --- | --- |
| `GPIO6` | A4988 stepper driver | `STEP` | Step pulse output |
| `GPIO7` | A4988 stepper driver | `DIR` | Rotation direction |
| `GPIO14` | A4988 stepper driver | `EN` | Driver enable (active state **[CONFIRM]**) |
| `GPIO1` | HC-SR04 ultrasonic sensor | `TRIG` | Trigger pulse output |
| `GPIO3` | HC-SR04 ultrasonic sensor | `ECHO` | Echo input (**[CONFIRM: voltage divider/level shifting if used]**) |
| `GPIO2` | ACS712 current sensor | Analog output | Motor current sensing |
| `GPIO18` | DRV5032 Hall sensor | Digital output | Home zero & contact detection |
| `GPIO19` | TTP223 touch sensor 1 | Digital output | Material classification |
| `GPIO20` | TTP223 touch sensor 2 | Digital output | Material classification |
| **[ADD GPIO]** | 0.96" OLED display | `SDA` (I2C) | **[CONFIRM EXACT GPIO ON GLYPH C6 / `hh4_pcb`]** |
| **[ADD GPIO]** | 0.96" OLED display | `SCL` (I2C) | **[CONFIRM EXACT GPIO ON GLYPH C6 / `hh4_pcb`]** |
| `GPIO15` | Push button | Digital input | Triggers grip / release |

---

## 🧾 Bill of Materials

| Item | Qty | Notes | Cost |
| --- | --- | --- | --- |
| GLYPH C6 (ESP32-C6) | 1 | U1 microcontroller on `hh4_pcb` | **[ADD PRICE]** |
| Custom PCB (`hh4_pcb`) | 1 | 2-layer FR4, 125.05 × 77.55 mm, 1.6 mm thickness, HAL SnPb (per `hh4_pcb-job.gbrjob`) | **[ADD PRICE]** |
| NEMA 17 stepper motor | 1 | Drives scroll-disc mechanism (**[CONFIRM: exact model/rating]**) | **[ADD PRICE]** |
| A4988 stepper driver module | 1 | Stepper motor driver | **[ADD PRICE]** |
| HC-SR04 ultrasonic sensor | 1 | Object presence and distance | **[ADD PRICE]** |
| DRV5032 Hall-effect sensor | 1 | Homing zero and contact detection | **[ADD PRICE]** |
| TTP223 capacitive touch sensor | 2 | Metal/organic vs plastic classification | **[ADD PRICE]** |
| ACS712 current sensor | 1 | Motor current check (**[CONFIRM: 5 A / 20 A / 30 A variant]**) | **[ADD PRICE]** |
| 0.96" OLED display (I2C) | 1 | Status display (SSD1306 **[CONFIRM]**) | **[ADD PRICE]** |
| Push button | 1 | Grip / release trigger | **[ADD PRICE]** |
| 18650 Li-ion cells | 3 | 11.1 V nominal (3S) power source (**[ADD HOLDER/BMS IF USED]**) | **[ADD PRICE]** |
| LM2596 buck converter | 1 | Steps 11.1 V down to 5 V | **[ADD PRICE]** |
| 3D-printed PLA parts | 1 set | Scroll disc and 2 × fin-ray jaws (`cad/3D_print.stl`) | **[ADD PRICE]** |
| Laser-cut acrylic parts | 1 set | Frame / structural parts (`cad/ALL_ACRYLIC_PARTS.dxf`) **[CONFIRM]** | **[ADD PRICE]** |
| Fasteners, connectors & wiring | **[ADD QTY]** | Screws, standoffs, headers, jumpers, magnets **[CONFIRM]** | **[ADD PRICE]** |
| **Total** | — | — | **[ADD PRICE]** |

---

## 🛠️ Build Instructions

1. **Print and cut mechanical parts:** 3D print the PLA scroll disc and two fin-ray jaws from [cad/3D_print.stl](cad/3D_print.stl) (**[ADD PRINT SETTINGS: layer height, infill, supports]**). Cut acrylic frame parts from [cad/ALL_ACRYLIC_PARTS.dxf](cad/ALL_ACRYLIC_PARTS.dxf) if used (**[CONFIRM material thickness]**).
2. **Assemble the gripper mechanics:** Follow [cad/00_full_assembly_v6.step](cad/00_full_assembly_v6.step) to mount the frame, scroll disc, two fin-ray jaws, and NEMA 17 stepper motor. Confirm smooth travel across the 0–70 mm range.
3. **Fabricate and populate `hh4_pcb`:** Order the 2-layer PCB using the Gerber and drill files in [pcb/gerber/](pcb/gerber/) (or open the PCB project in [pcb/](pcb/)). Solder headers, U1 GLYPH C6, A4988 driver, and connectors.
4. **Prepare power:** Assemble the 3 × 18650 (11.1 V) pack and adjust the LM2596 buck converter output to **5.0 V** with a multimeter *before* connecting electronics.
5. **Mount and wire sensors & UI:** Install the HC-SR04, DRV5032 Hall sensor (and target magnet **[CONFIRM]**), 2 × TTP223 touch pads on the jaws, ACS712 current sensor, 0.96" OLED, and push button according to the [Wiring](#wiring) table.
6. **Verify A4988 current limit:** Set the A4988 `Vref` potentiometer to match your NEMA 17 motor rating (**[ADD TARGET `Vref` / CURRENT LIMIT]**) before running motion tests.
7. **Flash firmware & test:** Upload the firmware from [firmware/](firmware/) (see [Firmware](#firmware)), power on, confirm homing to Hall zero, then test a full grip-and-release cycle.

---

## 📐 CAD and PCB Links

| Asset | Path / Link | Details / Notes |
| --- | --- | --- |
| Full Assembly (STEP) | [cad/00_full_assembly_v6.step](cad/00_full_assembly_v6.step) | AP242 STEP model (`Gripper v6 hybrid`, includes `Frame`, `Scroll disc`, `04_jaw_x2`) |
| 3D Print STL | [cad/3D_print.stl](cad/3D_print.stl) | Scroll disc and fin-ray jaw prints |
| Acrylic Cut File (DXF) | [cad/ALL_ACRYLIC_PARTS.dxf](cad/ALL_ACRYLIC_PARTS.dxf) | **[CONFIRM: acrylic thickness and part list]** |
| STEP / CAD Folder | [cad/](cad/) | All mechanical design files |
| PCB Project Source | [pcb/](pcb/) — **[ADD LINK HERE]** | **[CHOOSE: KiCad / EasyEDA / Altium / CircuitSpell]** *(Gerber job file `hh4_pcb-job.gbrjob` reports **KiCad 10.0.8**, `hh4_pcb.kicad_pcb` — upload source project files to `pcb/`)* |
| Gerber & Drill Folder | [pcb/gerber/](pcb/gerber/) | 2-layer `hh4_pcb` Gerbers, PTH (119 holes) & NPTH (4 holes) drill files, `hh4_pcb-job.gbrjob` |

---

## 💻 Firmware

- **Source folder:** [firmware/](firmware/) (**[ADD MAIN SKETCH/PROJECT FILENAME]**)
- **Target board:** U1 GLYPH C6 (ESP32-C6)

### Required Libraries

- `Adafruit_GFX`
- `Adafruit_SSD1306`
- **[ADD ANY OTHER LIBRARIES USED, e.g., `Wire`, stepper library, etc.]**

### How to Flash

**[CONFIRM: Arduino IDE / PlatformIO workflow]**

1. Install **Arduino IDE** (with the **ESP32** board package supporting ESP32-C6) or **PlatformIO** (**[ADD EXACT BOARD PACKAGE VERSION]**).
2. Install the required libraries via the Library Manager:
   - `Adafruit_GFX`
   - `Adafruit_SSD1306`
3. Open the firmware project inside [firmware/](firmware/).
4. Select the **GLYPH C6 / ESP32-C6** board (**[ADD EXACT BOARD NAME & SETTINGS]**) and the correct serial port.
5. Verify/compile and click **Upload**.
6. Open the Serial Monitor (**[ADD BAUD RATE]**) if debugging, and confirm the gripper homes and the OLED initializes properly.

---

## 🧠 FirmGen Task List Screenshots

Documentation of the **CraftifAI FirmGen** workflow used during this build:

### Generated Plan

![FirmGen generated plan screenshot](firmgen/task-list-plan.png)
**[ADD SCREENSHOT: Save the FirmGen generated task plan as `firmgen/task-list-plan.png`]**

### Iteration History

![FirmGen iteration history screenshot](firmgen/iteration-history.png)
**[ADD SCREENSHOT: Save the FirmGen iteration history as `firmgen/iteration-history.png`]**

### Exported Chat

- **Exported FirmGen chat file:** [firmgen/](firmgen/) — **[ADD LINK / EXACT FILENAME HERE]**

---

## 📸 Photos

> Add **4–6 hardware photos** plus **1 team photo** inside `images/` and update filenames below if needed.

| # | Caption | Image |
| --- | --- | --- |
| 1 | Front / overall view of the assembled gripper | ![Photo 1](images/photo-01.jpg) **[ADD PHOTO]** |
| 2 | Close-up of the scroll-disc and fin-ray jaws | ![Photo 2](images/photo-02.jpg) **[ADD PHOTO]** |
| 3 | Custom PCB (`hh4_pcb`) top and bottom view | ![Photo 3](images/photo-03.jpg) **[ADD PHOTO]** |
| 4 | Sensor mounting (HC-SR04, Hall, TTP223 touch, ACS712) | ![Photo 4](images/photo-04.jpg) **[ADD PHOTO]** |
| 5 | OLED displaying status / `"RELEASED OK"` | ![Photo 5](images/photo-05.jpg) **[ADD PHOTO]** |
| 6 | Gripper holding an object with motor powered off | ![Photo 6](images/photo-06.jpg) **[ADD PHOTO]** |

### Team Photo

![Team photo holding the adaptive robotic gripper](images/team-photo.jpg)

![Alternate team photo holding the adaptive robotic gripper](images/team-photo-2.jpg)

---

## 🎥 Demo Video

Uploaded video clips inside [video/](video/):

| Clip | File | Description |
| --- | --- | --- |
| 1 | [video/demo_clip_01.mp4](video/demo_clip_01.mp4) | **[ADD BRIEF DESCRIPTION]** |
| 2 | [video/demo_clip_02.mp4](video/demo_clip_02.mp4) | **[ADD BRIEF DESCRIPTION]** |
| 3 | [video/demo_clip_03.mp4](video/demo_clip_03.mp4) | **[ADD BRIEF DESCRIPTION]** |
| 4 | [video/demo_clip_04.mp4](video/demo_clip_04.mp4) | **[ADD BRIEF DESCRIPTION]** |

- **Combined 1–2 minute demo video link (optional):** **[ADD LINK HERE if combining into a single YouTube / Google Drive video]**

---

## ⚠️ Current Limitations

- **PLA wear & temperature sensitivity:** 3D-printed PLA jaws and scroll disc may flex, creep, or soften under heavy loads or warm environments. **[CONFIRM]**
- **Fixed maximum jaw opening:** Limited mechanically to **0–70 mm**.
- **Basic material classification:** Two TTP223 capacitive touch sensors only distinguish metal/organic vs plastic and can be affected by object moisture, coatings, or thin walls. **[CONFIRM]**
- **Ultrasonic blind zone & reflections:** HC-SR04 readings can be unreliable for very close, angled, soft, or small objects. **[CONFIRM]**
- **Open-loop position after homing:** Stepper position relies on homing to Hall zero and tracking steps; skipped steps are not directly measured by an encoder. **[CONFIRM]**
- **Battery management & safety:** Verify charging, protection/BMS, and low-voltage cutoff for the 3 × 18650 (11.1 V) pack. **[CONFIRM]**
- **Calibration required:** Sensor thresholds (Hall, ultrasonic, touch, ACS712 current) and extra squeeze steps need tuning per build. **[CONFIRM]**

---

## 👥 Team

| Name | Role | Contact / GitHub |
| --- | --- | --- |
| **[ADD MEMBER 1 NAME]** | **[ADD ROLE]** | **[ADD LINK / HANDLE]** |
| **[ADD MEMBER 2 NAME]** | **[ADD ROLE]** | **[ADD LINK / HANDLE]** |
| **[ADD MEMBER 3 NAME]** | **[ADD ROLE]** | **[ADD LINK / HANDLE]** |
| **[ADD MEMBER 4 NAME]** | **[ADD ROLE]** | **[ADD LINK / HANDLE]** |

*(Add or remove rows to match your team size.)*

---

## 📁 Repository Structure

```text
Hardware_Hackathon4.0_Adaptive_Robotic_Gripper/
├── README.md
├── firmware/
├── firmgen/
├── pcb/
│   └── gerber/
├── cad/
├── docs/
│   └── diagrams/
├── images/
└── video/
```

---

## 🙏 Acknowledgements

- **PCB Cupid** for organizing **Hardware Hackathon 4.0** and providing the hackathon platform and support.
- **CraftifAI FirmGen** for firmware planning and iteration support.
- **Mentors** (**[ADD MENTOR NAMES IF DESIRED]**) for technical guidance and feedback throughout the build.

---

## ✅ Submission Checklist

- [x] Repository uses the required name: `Hardware_Hackathon4.0_Adaptive_Robotic_Gripper`
- [ ] All 19 README sections are completed and placeholders (`**[... ]**`) are replaced
- [ ] PCB source files (`pcb/`) uploaded (**[x]** Gerber + drill files uploaded in `pcb/gerber/`)
- [ ] Firmware source code is uploaded in `firmware/`
- [ ] Exported FirmGen chat file and screenshots are uploaded in `firmgen/`
- [x] STEP assembly (`cad/00_full_assembly_v6.step`) plus STL and DXF files uploaded in `cad/`
- [ ] 4–6 hardware photos added in `images/` (**[x]** team photo uploaded: `images/team-photo.jpg`, `images/team-photo-2.jpg`)
- [x] Demo video clips uploaded in `video/` (**[CONFIRM final 1–2 min combined video]**)
