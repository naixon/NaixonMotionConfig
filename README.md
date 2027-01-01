<img src="docs/images/logo.png" width="96" alt="NaixonMotion Config">

# NaixonMotion Config

**Free setup software for the NaixonMotion CNC board**: machine settings, inputs and outputs, PLC program, cameras, firmware update.

[Français](README.fr.md) · [Download](https://github.com/naixon/NaixonMotionConfig/releases/latest) · [Changelog](CHANGELOG.md) · [naixon.com](https://www.naixon.com)

![Homing settings](docs/images/en/homing.png)

> This software only works with the NaixonMotion board, which is not on sale yet. The built-in **simulator** lets you look around without a board. For a GRBL or FluidNC board, use [grblConfig](https://github.com/naixon/grblConfig).

## Features

| Tab | Contents |
|---|---|
| **Machine** | Motors, motion, limits, homing, spindle, tool change, axes, handwheel. Every setting has a help text, and often a drawing. Import and export as a file. |
| **Tools, Magazine** | Tool table; linear or carousel magazine, with a Lua tool change script run by [NaixonCam](https://github.com/naixon/NaixonCam). |
| **Handwheel** | Axis, encoder and speed of the handwheel. |
| **Inputs / Outputs** | Live state, input inversion, manual control of the outputs. |
| **PLC** | Program of the board in Structured Text: editor, compiler, live variables, step-by-step debugger. |
| **PLC Analyser** | Timing diagram of the PLC variables, CSV and VCD export. |
| **Cameras** | Calibration with a printed target, camera-to-spindle offset, light, jog. |
| **Buttons** | G-code or Lua buttons shown in NaixonCam. |
| **Network** | IP address of the board. |
| **Firmware** | Versions of the board and update from a `.nmfw` file. |

![PLC program](docs/images/en/plc.png)

The interface is in English and French. The other languages of the list are only partly translated.

## Installation

Windows 64-bit: download one of the two files of the [latest release](https://github.com/naixon/NaixonMotionConfig/releases/latest).

| File | Use |
|---|---|
| **NaixonMotionConfig-Setup-x.y.z.exe** | Installer |
| **NaixonMotionConfig-x.y.z-portable.exe** | Runs without installation |

The program is not signed yet, so Windows may show a warning: check that the file comes from this page, then **More info → Run anyway**. The language is chosen at the top right of the window (**Langue**).

## Use

1. Choose **TCP** (network, address `192.168.1.97` by default) or **USB**, then click **Connect**. Without a board, click **Simulator**.
2. Change the settings: changed values turn orange, refused values turn red.
3. **Apply** sends them to the board; **Save to EEPROM** keeps them after a restart.

The IP address can only be changed over USB. **Release** frees the board for NaixonCam.

## Safety

A wrong setting or PLC program can make the machine move the wrong way or too fast, or switch an output on. Export your settings before changing them, make the first test with the spindle stopped and without material, and keep a physical emergency stop within reach. Neither this software nor the PLC of the board replaces a safety circuit.

## Report a problem

Open an [issue](https://github.com/naixon/NaixonMotionConfig/issues) with the version of the software (**About**), the version of the firmware (**Firmware** tab) and what you did.

## License

Free of charge, source code not published: see [LICENSE](LICENSE). This repository holds the documentation; the program is in the [Releases](https://github.com/naixon/NaixonMotionConfig/releases). Third-party components: [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).
