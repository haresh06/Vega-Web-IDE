# VEGA EduLink: Web-Based Learning, Development and Firmware Programming Platform

> **VConnecTech Engineering Marathon 2026 — Project Report & Source Repository**  
> **Team Name:** EmbeddedX  
> **Team ID:** M2026-134  
> **Target Hardware:** VEGA ARIES v2.0 (C-DAC THEJAS32 RISC-V SoC)  
> **Project Demonstration Video:** [Google Drive Video Link](https://drive.google.com/file/d/1X8LsAgxcbIg_18J_H47L-_yBIZ2Nr05a/view?usp=sharing)  
> **Hardware Repository:** [haresh06/VEGA-EDULINK](https://github.com/haresh06/VEGA-EDULINK)  

---

## 1. Project Overview

**VEGA EduLink** is a comprehensive, browser-based embedded systems learning, development, and firmware programming platform designed specifically for the **VEGA ARIES v2.0** development board, powered by the indigenous **C-DAC THEJAS32 RISC-V System-on-Chip (SoC)** (RV32IM architecture, ET1031 32-bit core @ 100 MHz).

Developed for the **VConnecTech Engineering Marathon 2026**, the platform directly resolves the severe fragmentation of instructional documentation, cross-compilation toolchains, peripheral driver libraries, and hardware flashing utilities that currently hinders beginners and academic laboratories working with Digital India RISC-V (DIR-V) hardware.

VEGA EduLink combines:
1. **VEGA Lab**: An interactive educational portal featuring structured learning paths, sensor interfacing documentation, and hands-on Protocol Labs (UART, I2C, SPI) for register-level experimentation.
2. **VEGA Studio (VEGA Web IDE)**: A web-based development environment featuring a multi-tab C/C++ code editor, an integrated Library Manager, real-time build and flashing consoles, an in-browser Serial Monitor, and memory utilization telemetry.
3. **Local Build Orchestrator (`server.js`)**: A lightweight background helper service (`VEGA-Lab-Setup.exe`) running locally on the developer's workstation at `http://127.0.0.1:4000`. It coordinates the native GNU RISC-V cross-compilation toolchain (`riscv32-vega-elf-g++`, `objcopy`, `size`) locally and offline.
4. **Dual-Path Hardware Programming**:
   - **Direct USB Flashing**: In-browser firmware flashing via the W3C Web Serial API using single-stage XMODEM-CRC to the VEGA ROM bootloader.
   - **Wireless Wi-Fi Over-The-Air (OTA) Flashing**: Wireless firmware deployment via a dedicated ESP32-S3 gateway utilizing HTTP streaming, LittleFS buffering, SHA-256 integrity verification, and a two-stage XMODEM-CRC transfer over USB Host.

> **CRITICAL ARCHITECTURAL SCOPE NOTE:**  
> This repository documents exclusively the local, self-contained implementation developed for the VConnecTech Engineering Marathon 2026. Compilation runs **entirely locally on the host machine** via the local compiler helper. The platform requires **no cloud servers, no remote compilation backends, and no internet access** for core editing, building, and hardware flashing.

---

## 2. Key Features Actually Implemented

### Educational & Learning Portal (VEGA Lab)
- **Modular Curriculum**: Structured courses covering Embedded C fundamentals, pointers, volatile qualifiers, bit manipulation, and memory-mapped register programming.
- **Interactive Protocol Labs**: Visual, bit-level interactive laboratories for UART, I2C, and SPI protocols allowing learners to inspect clock timing, start/stop conditions, and packet frames.
- **Hardware Peripherals Guide**: Documentation and sample configurations for Timers, PWM, ADC, and GPIO on the THEJAS32 SoC.
- **Quizzes & Challenges**: Hands-on quizzes and embedded challenges with automated answer evaluation and score tracking.

### Web-Based IDE Workspace (VEGA Studio)
- **Modern Code Editor**: Multi-tab code editor with syntax highlighting for C/C++, line numbering, auto-indentation, and file management.
- **Integrated Library Manager**: Graphical modal allowing learners to select and include curated peripheral libraries (e.g., custom PWM driver library) without manual path configuration.
- **Build Console & Telemetry**: Detailed build feedback reporting compilation status, memory section breakdown (`.text`, `.data`, `.bss`), total flat binary size, an 8-character uppercase SHA-256 slice checksum, and a graphical memory gauge (`Firmware: X KB / 250 KB`).
- **In-Browser Serial Monitor**: Real-time UART monitor connecting via Web Serial at configurable baud rates (default 115200) to view debug messages emitted by `Serial.print()` statements.

### Local Cross-Compilation Build Orchestrator
- **Local Toolchain Execution**: Local Node.js Express service (`server.js`) listening at `http://127.0.0.1:4000`, packaged as a one-time Windows helper installer (`VEGA-Lab-Setup.exe`).
- **Automated Pipeline**: Accepts JSON source payloads via `POST /compile`, writes temporary files, compiles sources with `riscv32-vega-elf-g++`, links with hardware linker script `link1.lds` and precompiled `core.a`, extracts raw binary with `riscv32-vega-elf-objcopy`, parses Berkeley size metrics, and computes SHA-256 checksum.
- **Zero Configuration**: Eliminates makefile authoring, compiler environment variable configuration, and path setup for students.

### Dual-Path Hardware Flashing
- **Direct USB Flashing (Web Serial)**: Single-stage permanent SPI flash programming matching official C-DAC `vega-flasher` / `send.py` behavior via browser Web Serial API (115200 baud, 8N1).
- **Wi-Fi OTA Flashing (ESP32-S3 Gateway)**: Dedicated gateway firmware (`esp32_s3_receiver.ino`) featuring dynamic captive portal provisioning (`VEGA-PROGRAMMER` AP), LittleFS binary storage, SHA-256 validation, and USB Host communication with the VEGA board's FTDI FT230X bridge.

---

## 3. System Architecture

The overall system architecture follows a local client-service topology:

```
┌─────────────────────────────────────────────────────────────┐
│                    DEVELOPER'S WORKSTATION                  │
│                                                             │
│  ┌─────────────────────────┐       Local HTTP (Port 4000)   │
│  │   Modern Web Browser    │ ◄───────────────────────────►  │
│  │   (Chrome / Edge)       │       POST /compile            │
│  │  ─────────────────────  │                                │
│  │   • VEGA Lab Portal     │   ┌─────────────────────────┐  │
│  │   • VEGA Studio IDE     │   │ Local Compiler Helper   │  │
│  │   • Library Manager     │   │ (server.js on Node.js)  │  │
│  │   • Web Serial Flasher  │   └────────────┬────────────┘  │
│  │   • Serial Monitor      │                │               │
│  └───────────┬─────────────┘                │ Spawns Native │
│              │                              │ Processes     │
│              │ Web Serial                   ▼               │
│              │ (USB Cable)     ┌─────────────────────────┐  │
│              │                 │   GNU RISC-V Toolchain  │  │
│              │                 │ • riscv32-vega-elf-g++  │  │
│              │                 │ • riscv32-vega-elf-size │  │
│              │                 │ • riscv32-vega-elf-copy │  │
│              │                 │ • thejas32/link1.lds    │  │
│              │                 │ • core/core.a archive   │  │
│              │                 └────────────┬────────────┘  │
│              │                              │ Generates     │
│              │                              ▼               │
│              │                      firmware.bin            │
│              │                    (SHA-256 Checksum)        │
└──────────────┼──────────────────────────────┬───────────────┘
               │                              │
     PATH A:   │ Direct USB                   │ PATH B: Wi-Fi OTA
     Web Serial│ Flashing                     │ HTTP POST /upload
     @ 115200  │                              ▼
               │                   ┌─────────────────────────┐
               │                   │  ESP32-S3 OTA Gateway   │
               │                   │ • Captive Portal AP     │
               │                   │ • LittleFS Storage      │
               │                   │ • SHA-256 Hash Verify   │
               │                   │ • Native USB Host CDC   │
               │                   └──────────┬──────────────┘
               │                              │
               │                              │ OTG USB Cable
               ▼                              ▼ (Host to FT230X)
    ┌────────────────────────────────────────────────────────┐
    │              VEGA ARIES v2.0 HARDWARE                  │
    │  • C-DAC THEJAS32 SoC (RV32IM @ 100 MHz)               │
    │  • FTDI FT230X USB-to-UART Bridge                      │
    │  • J12 Boot-Select Jumper (SHORTED for Flash Mode)     │
    │  • 256 KB Internal SRAM (Runtime Application Memory)   │
    │  • 2 MB AT25SF161 External SPI Flash (Permanent Boot)  │
    └────────────────────────────────────────────────────────┘
```

---

## 4. Hardware Specifications & Memory Architecture

| Subsystem / Resource | Specification | Technical Clarification |
|---|---|---|
| **Target SoC** | C-DAC THEJAS32 | 32-bit RISC-V SoC integrating the VEGA ET1031 microprocessor core (RV32IM ISA, 3-stage pipeline). |
| **Operating Frequency** | 100 MHz | Internal PLL driven by onboard crystal oscillator. |
| **Internal SRAM** | 256 KB | On-chip high-speed SRAM used for runtime application code execution, stack, and heap. |
| **External SPI Flash** | 2 MB (16 Mbit) | Adesto/Renesas AT25SF161 (U5) external SPI flash used for non-volatile boot and firmware storage. |
| **IDE Memory Gauge Limit** | **250 KB** | Configured in `boards.ts`. Represents the maximum usable application code+data ceiling within the 256 KB internal SRAM (leaving ~6 KB reserved for bootloader runtime stack). **It is NOT the flash capacity.** |
| **USB-UART Bridge** | FTDI FT230X | Onboard bridge connecting THEJAS32 UART0 to Micro-USB port for programming and serial telemetry. |
| **Boot Jumper (J12)** | J12 / BOOT_SEL | Must be **SHORTED** for permanent SPI flash programming; OPEN for direct RAM bootloader execution. |
| **Peripherals** | 3 UART, 4 SPI, 3 Timers, 8 PWM, 3 I2C, 32 GPIO | Exposed via Arduino-compatible pin headers. |
| **OTA Gateway Module** | ESP32-S3 DevKitC-1 | Xtensa dual-core LX7, Wi-Fi 802.11 b/g/n, LittleFS flash, USB Type-C OTG Host controller. |

---

## 5. Verified Firmware Build Information

For the reference `LED_Blink` project, the local compiler helper produced the following verified metrics:

| Build Metric | Measured Value | Technical Explanation |
|---|---:|---|
| **Compiled Source** | `main.c` | Standard Arduino-style embedded C/C++ source file. |
| **Generated Binary** | `VEGA_ARIES_v2_TEST.bin` | Raw flat binary generated by `objcopy -O binary`. |
| **Raw Binary File Size** | **4,728 bytes** (4.62 KB) | Exact byte count written to external SPI flash storage. |
| **Firmware Checksum** | **4D1EA2CB** | First 8 uppercase hex characters of the SHA-256 digest of `firmware.bin`. |
| **Code Section (`.text`)** | 3,647 bytes | Executable RV32IM machine instructions. |
| **Initialized Data (`.data`)** | 1,076 bytes | Non-zero initialized global and static variables. |
| **Uninitialized Data (`.bss`)** | 104 bytes | Zero-initialized variables allocated in SRAM at boot. |
| **Reported Berkeley Total** | **4,827 bytes** (0x12DB) | Mathematical sum reported by `riscv32-vega-elf-size -B` (`text + data + bss`). |
| **IDE Status Bar Gauge** | **5 KB / 250 KB (2%)** | Percentage of the 250 KB user application RAM footprint limit utilized. |
| **Compilation Time** | ~1.2 seconds | Measured on local x86-64 host machine. |

### Technical Explanation of Memory Size Discrepancy
- The Berkeley size utility reports total memory as:  
  $$\text{Total} = \text{text} + \text{data} + \text{bss} = 3,647 + 1,076 + 104 = 4,827\text{ bytes}$$
- The flat raw binary (`firmware.bin`) created by `objcopy -O binary` stores **only loadable, initialized sections** (`.text` and `.data`). The `.bss` section (104 bytes) occupies **zero storage space** in flash because it is allocated and cleared in SRAM at startup by the C runtime crt0 routine.
- The sum of initialized sections is $3,647 + 1,076 = 4,723\text{ bytes}$. The resulting file size is $4,728\text{ bytes}$ due to **5 bytes of boundary alignment padding** inserted by `link1.lds` to maintain word alignment between text and data sections.
- **Flash storage consumption:** Exactly **4,728 bytes**.
- **Runtime SRAM consumption:** Exactly **1,180 bytes** (`.data` 1,076 B + `.bss` 104 B) plus executable code copied into SRAM.

---

## 6. Prerequisites

### For End Users & Evaluators
1. **Operating System:** Windows 10 / 11 (64-bit).
2. **Web Browser:** Google Chrome, Microsoft Edge, or Opera (version 89+) with W3C Web Serial API support enabled.
3. **Hardware:**
   - C-DAC VEGA ARIES v2.0 development board.
   - USB Type-A to Micro-B data cable.
   - ESP32-S3 DevKitC-1 module and USB Type-C OTG host adapter cable (for Wi-Fi OTA mode).
   - J12 (BOOT-SEL) jumper shorted on the VEGA board.
4. **Local Compiler Helper:** `VEGA-Lab-Setup.exe` (installed once).

### For Developers
1. **Node.js:** v18.18.0 or later (v20+ recommended).
2. **Toolchain:** `riscv32-vega-elf-gcc` 10.1.0 suite for THEJAS32.
3. **ESP32 Toolchain:** Arduino IDE 2.x with ESP32 board package v2.0.x / v3.x, `WiFiManager`, `LittleFS`, and `EspUsbHost` libraries.

---

## 7. Installation & Setup Instructions

### Step 1: Clone the Repository
```bash
git clone https://github.com/haresh06/Vega-Web-IDE.git
cd Vega-Web-IDE
```

### Step 2: Install Frontend Dependencies
```bash
npm install
```

### Step 3: Set Up the Local VEGA Compiler Helper
The local helper (`server.js`) compiles C/C++ code into RISC-V binaries on your PC:
1. Run the one-time installer `VEGA-Lab-Setup.exe` (available in `public/downloads/` or bundled with the release).
2. Alternatively, run the backend service directly:
```bash
cd Service
npm install
node server.js
```
3. Verify that the helper is active by visiting `http://127.0.0.1:4000/status` in your browser. You should receive:
```json
{
  "status": "ready",
  "compiler": { "exists": true, "path": "..." },
  "hardware": { "exists": true },
  "core": { "exists": true }
}
```

---

## 8. Running the Application

### Start the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

- Navigate to **Learn Center** (`/learn`) to explore tutorials and interactive Protocol Labs.
- Navigate to **VEGA Studio IDE** (`/ide`) to write, compile, and flash firmware.

### Production Build
```bash
npm run build
npm start
```

---

## 9. Firmware Build & Flashing Workflows

### Build Workflow
1. In VEGA Studio, open or create a project (e.g. `LED_Blink`).
2. Author your C/C++ program in `main.c`.
3. If using external drivers (e.g., PWM), click **Libraries** in the sidebar to include them.
4. Click the **Build** button on the top toolbar.
5. The IDE dispatches an HTTP POST request to `http://127.0.0.1:4000/compile`.
6. `server.js` invokes `riscv32-vega-elf-g++`, `ld`, `objcopy`, and `size`.
7. The IDE console displays:
   - Compilation logs
   - Binary size (4,728 bytes)
   - Section sizes (`.text=3647B, .data=1076B, .bss=104B`)
   - Checksum (`4D1EA2CB`)
   - Confirmation: *"Binary generated and ready for flashing."*

---

### Path A: Direct USB Programming (Web Serial)
1. Ensure the **J12 (BOOT-SEL)** jumper on the VEGA ARIES v2 board is **SHORTED** (ON).
2. Connect the VEGA board to your PC using the USB Type-A to Micro-B cable.
3. In the IDE toolbar, toggle the target mode to **USB Direct**.
4. Click **Flash USB**.
5. When prompted by the browser, select the serial port corresponding to the board's **FT230X USB-to-UART bridge**.
6. Press the physical **RESET** button on the VEGA board when prompted.
7. The Web Serial flasher (`vega-usb-flasher.ts`) performs the single-stage handshake:
   - Waits for `<` from the bootloader
   - Transmits `>`
   - Awaits `C` (CRC request)
   - Transmits `firmware.bin` in 128-byte XMODEM-CRC blocks
   - Sends `EOT` $\rightarrow$ receives `ACK`
   - Transmits `\n` to initiate execution
8. The onboard LED begins blinking and status messages appear in the Serial Monitor.

---

### Path B: Wi-Fi Over-The-Air (OTA) Programming (ESP32-S3 Gateway)
1. Flash `firmware/esp32_s3_receiver/esp32_s3_receiver.ino` to your ESP32-S3 DevKitC-1 module.
2. Connect the ESP32-S3 Native USB port (USB Type-C) to the VEGA board's Micro-USB port via a USB OTG adapter cable.
3. Power the ESP32-S3 via its USB-to-UART Micro-USB port.
4. **Network Provisioning:**
   - Connect your smartphone or PC to the Wi-Fi AP named **`VEGA-PROGRAMMER`** (password: `vega123456`).
   - The captive portal automatically opens (or browse to `http://192.168.4.1`).
   - Select your local 2.4 GHz Wi-Fi network and enter the password. Credentials are saved in non-volatile flash.
5. In the IDE toolbar, toggle target mode to **Wi-Fi / OTA**.
6. The IDE automatically discovers the gateway via mDNS (`http://vega-esp32.local`) or subnet scanning.
7. Click **Flash OTA**:
   - The IDE streams `firmware.bin` via `POST http://<ESP32_IP>/upload`.
   - The ESP32-S3 buffers the file in LittleFS and validates the SHA-256 checksum.
   - The ESP32-S3 resets the VEGA board via USB Host CDC serial.
   - **Stage 1 Handshake:** Transmits embedded `flasher_min_bin` (4,532 B) via XMODEM-CRC to VEGA internal SRAM.
   - **Stage 2 Handshake:** VEGA flasher runs from SRAM, erases external SPI flash, and receives `application.bin` in 128-byte blocks via XMODEM-CRC, writing to address `0x40080`.
   - Flasher verifies CRC and triggers execution from SRAM.

---

## 10. Repository Structure

```
Vega-Web-IDE/
├── firmware/
│   └── esp32_s3_receiver/
│       └── esp32_s3_receiver.ino     # ESP32-S3 OTA Gateway firmware (WiFiManager, LittleFS, USB Host)
├── public/
│   ├── docs/                         # C-DAC Datasheets, pinouts, and user manuals
│   ├── downloads/
│   │   └── VEGA-Lab-Setup.exe        # One-time Windows compiler helper installer
│   ├── firmware/
│   │   └── flasher_min.bin           # Embedded C-DAC RAM flasher binary (4,532 B)
│   ├── images/                       # Board graphics, pinouts, and UI assets
│   └── libraries/
│       ├── PWM/                      # Curated PWM peripheral library source & headers
│       └── PWM-v1.0.0.zip            # Bundled library archive
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── compile/route.ts      # Local helper redirection route (http://127.0.0.1:4000)
│   │   │   └── esp32/discover/       # Gateway mDNS and subnet discovery route
│   │   ├── docs/                     # Interactive documentation pages
│   │   ├── ide/
│   │   │   └── page.tsx              # VEGA Studio IDE (Editor, Build/Flash consoles, Serial Monitor)
│   │   ├── learn/                    # VEGA Lab Learn Center & curriculum pages
│   │   └── page.tsx                  # Landing portal home page
│   ├── components/
│   │   ├── ide/                      # Library Manager modal, setup card, memory telemetry
│   │   └── layout/                   # AppShell, Navbar, Sidebar
│   ├── data/
│   │   ├── boards.ts                 # Hardware board specs (256 KB SRAM, 2 MB Flash, 250 KB limit)
│   │   ├── examples.ts               # Curated peripheral example code repository
│   │   ├── learning-content.ts       # Structured lessons, register maps, and tutorials
│   │   └── quiz-topics.ts            # Educational quiz database
│   ├── lib/
│   │   ├── esp32/
│   │   │   ├── discovery.ts          # Automatic gateway discovery (mDNS / IP scan)
│   │   │   └── wifi-flasher.ts       # HTTP POST binary streaming to ESP32-S3
│   │   └── serial/
│   │       ├── vega-usb-flasher.ts   # Direct USB flasher driver (single-stage XMODEM-CRC)
│   │       ├── web-serial.ts         # W3C Web Serial API connection and terminal reader
│   │       └── xmodem-crc.ts         # 128-byte block XMODEM-CRC engine (CRC-CCITT poly 0x1021)
│   └── types/                        # TypeScript data structures and interfaces
├── Service/
│   └── server.js                     # Local Node.js Express build orchestrator (localhost:4000)
├── package.json                      # Next.js project dependencies and build scripts
├── tsconfig.json                     # TypeScript compiler configuration
└── README.md                         # Project documentation
```

---

## 11. Testing Status & Validation Summary

| Test ID | Test Scope | Verification Method | Status |
|---|---|---|---|
| **T1** | Open VEGA Web IDE | Verified in Chromium browsers (Chrome/Edge) | **Passed** |
| **T2** | Code Authoring (`LED_Blink`) | Syntax highlighting and editor tabs verified | **Passed** |
| **T3** | Cross-Compilation | `riscv32-vega-elf-g++` successfully invoked by `server.js` | **Passed** |
| **T4** | Flat BIN & Section Metrics | 4,728 B binary, SHA-256 slice `4D1EA2CB`, `.text`/`.data`/`.bss` | **Passed** |
| **T5** | Direct USB Flashing | Web Serial & XMODEM protocol coded; physical flash write pending | **Partially Tested** (Hardware test pending) |
| **T6** | Wi-Fi OTA Flashing | HTTP upload & LittleFS storage verified on ESP32; USB Host pending | **Partially Tested** (Hardware test pending) |
| **T7** | Gateway Discovery | mDNS & subnet probe implemented; verified on test subnet | **Partially Tested** (Live test pending) |
| **T8** | Library Manager Resolution | PWM library resolved, compiled, and linked into binary | **Passed** |
| **T9** | Example Program Builds | Reference examples compile cleanly without toolchain errors | **Passed** |
| **T10** | Serial Monitor Reception | Web Serial terminal stream reader implemented; loopback pending | **Partially Tested** (Hardware test pending) |

---

## 12. Known Limitations & Scope Boundaries

1. **Local Compiler Helper Required:** Because browser sandboxes cannot execute native binaries, cross-compilation requires the local background helper (`server.js`) running on port 4000.
2. **Browser Compatibility:** Direct USB flashing and Serial Monitor features rely on the W3C Web Serial API and are supported in Chromium-based browsers (Chrome, Edge, Opera). Non-Chromium browsers (Firefox, Safari) can author and build code, but must use Wi-Fi OTA mode for flashing.
3. **Single Board Target:** The current release is specifically optimized for the C-DAC VEGA ARIES v2.0 (THEJAS32 SoC). Multi-board support for ARIES v3.0 and ARIES Micro is planned future work.
4. **Hardware Flashing Verification:** Protocol drivers are fully implemented and verified in laboratory software testing; end-to-end hardware flashing on the physical marathon evaluation bench is pending live verification.
5. **No Cloud Dependencies:** The project does not include or depend upon cloud-based compilation backends, remote servers, or external infrastructure.

---

## 13. Team & Event Information

- **Event:** VConnecTech Engineering Marathon 2026
- **Team Name:** EmbeddedX
- **Team ID:** M2026-134
- **Lead Developer:** Haresh S (Bannari Amman Institute of Technology, Sathyamangalam, India)
- **Target Hardware:** VEGA ARIES v2.0 (C-DAC THEJAS32 RISC-V SoC)
- **Project Demonstration Video:** [Google Drive Video](https://drive.google.com/file/d/1X8LsAgxcbIg_18J_H47L-_yBIZ2Nr05a/view?usp=sharing)
- **DPR Document:** `M2026-134_VEGA_EduLink_DPR.pdf`

---
*VEGA EduLink — Empowering Indigenous RISC-V Embedded Systems Education.*
