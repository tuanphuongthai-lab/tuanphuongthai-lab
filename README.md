# Hi there, I'm Thái Tuấn Phương 👋

**Hardware & PCB Design Engineer | IoT & Embedded Systems Developer**  
🎓 Computer Engineering Technology & IoT Student at Industrial University of Ho Chi Minh City (IUH)

---

### 🔧 About Me
I am a hardware engineer passionate about researching and developing **IoT systems** and **custom PCB designs**. I enjoy reading technical datasheets thoroughly to understand component electrical characteristics, timing constraints, and application notes—turning raw specifications into practical hardware architectures and complete project ideas.

- 🔌 **Datasheet-to-Design Mindset:** Analyze IC pinouts, power budgets, communication interfaces, and reference circuits to select suitable components and build reliable hardware prototypes.
- 🧩 **End-to-End Hardware & IoT:** Work across schematic capture, multi-layer PCB layout, power rail design, embedded firmware, and enclosure prototyping.
- 🚀 **Current Focus:** Developing a **Distributed Smart Parcel Locker System** (Raspberry Pi 4 Master + custom ESP32-S3 Slave PCB) alongside modular sensor, power, and wireless control boards.
- 📫 **Contact:** **tuanphuongthai@gmail.com**

---

### 🛠️ Technical Skills & Tools

| Domain | Technologies & Tools |
| :--- | :--- |
| **EDA & PCB Design** | Altium Designer 24, KiCad 10.0, Schematic Capture, Multi-layer Routing, DRC, BOM Generation, Gerber |
| **Microcontrollers & SoCs** | ESP32-S3, STM32 (F103), WCH RISC-V (CH32V003, CH592F), RP2040, Raspberry Pi 4 |
| **Embedded Firmware** | C/C++, Python, PlatformIO, Arduino Framework, FreeRTOS |
| **Protocols & Interfaces** | UART, I2C, SPI, I2S, BLE 5.4, PWM, 4G LTE (SIMCOM), Firebase / Cloud Sync |
| **Mechanical & 3D CAD** | Autodesk Fusion 360 (STEP/STL Modeling, 3D-Printed Enclosures & Mechanisms) |
| **Lab & Debugging** | Digital Multimeter, UART Protocol Analysis, Oscilloscope, SMD Rework |

---

### 🚀 Featured Hardware & Embedded Projects

#### 1. Smart Parcel Locker System (Graduation Thesis)
- **Hardware:** Custom ESP32-S3-WROOM-1 main controller PCB + Multi-rail LM2596/XL1509 power board, Raspberry Pi 4 master unit, dual PCF8574/MCP23017 I2C I/O expanders, MAX98357A I2S audio, SIMCOM A7680C 4G module.
- **Features:** Computer vision parcel sizing (YOLO), 5-compartment servo actuation, optical/magnetic door sensing, local WAV voice guidance, and real-time Firebase synchronization.
- **Repository:** [smart-locker-web](https://github.com/tuanphuongthai-lab/smart-locker-web)

#### 2. BLE 5.4 Motorcycle RGB LED Controller
- **Hardware:** Custom compact PCB designed around WCH **CH592F** RISC-V BLE microcontroller driving WS2812 addressable LEDs with automotive power protection.
- **Scope:** Schematic design, PCB layout, and wireless lighting control firmware (developed during R&D internship).

#### 3. Automated Color Sorting System
- **Hardware:** STM32F103C8T6 microcontroller, TCS34725 RGB color sensor, servo actuators.
- **Features:** Real-time RGB color classification with UART communication to a C# desktop monitoring interface.
- **Repository:** [STM32F1-TCS4725_SenColor](https://github.com/tuanphuongthai-lab/STM32F1-TCS4725_SenColor)

#### 4. Triple-Output LM2596 Buck Power Supply PCB
- **Hardware:** Custom 3-channel DC-DC step-down power board based on **LM2596** buck regulators, featuring shielded SMD power inductors (CD127), resettable PPTC fuses, and separated power/signal ground planes.
- **Features:** Delivers 3 independent, regulated output rails to isolate sensitive logic/audio circuits from high-current actuators (servo motors, 4G modules), preventing voltage sag and switching noise.

---

### 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=tuanphuongthai-lab&show_icons=true&theme=default&hide_border=true)
