# 🎸 DST Guitar Suite

**Modular Guitar Processing Software for Windows**

**Version 1.0.3 | Public Beta | Windows x64 | ASIO | VST3**

DST Guitar Suite is a modular guitar processing application designed for real-time playing, recording and professional tone shaping using Neural Amp Modeler technology and cabinet impulse responses.

Available as a standalone application and three independent VST3 plugins.
## Screenshots

### DST Guitar Suite – Standalone

![DST Guitar Suite](standalone.png)

### Gate VST3

![Gate VST3](Gate.png)

### NAM Loader VST3

![NAM Loader VST3](NAM%20Loader.png)

### IR Loader VST3

![IR Loader VST3](IR%20Loader.png)


## Main Features

### Advanced Noise Gate
- Independent GATE and HISS reduction controls
- Three-band noise reduction
- Automatic noise profile learning
- Real-time input and threshold visualization
- Stereo output metering

### Dual NAM Loader
- Two independent serial NAM slots
- Pedal and amplifier capture combinations
- Independent bypass controls
- Previous and next model navigation
- Input and output gain controls
- Three-band EQ: Bass, Middle and Treble
- Double-click parameter reset

### Dual IR Loader
- Two independent cabinet impulse response slots
- Automatic phase alignment
- Independent volume and stereo panning
- Polarity inversion
- Individual mute controls
- IR blend control
- Frequency response visualization
- Stereo output metering

### Standalone Application
- Low-latency ASIO audio support
- Configurable audio device and buffer size
- Audio latency information
- Complete preset management
- Automatic session restoration
- Resizable graphical interface
- Installable and portable versions

## Signal Chain

Gate / Hiss Reduction → Input Gain → NAM A → NAM B → Output Gain → Three-Band EQ → Dual IR Loader → Stereo Output

## Included Components

| Component | Version | Format |
|---|---|---|
| DST Guitar Suite | 1.0.3 | Standalone |
| DST Gate | 1.0.0 | VST3 |
| DST NAM Loader | 1.0.1 | VST3 |
| DST IR Loader | 1.0.0 | VST3 |

## Download

Download the latest available version from the [Releases](../../releases) section.

Distribution options:

- Complete Windows installer
- Portable standalone application
- Individual VST3 plugins

The installer allows users to select which components to install.

## System Requirements

- Windows 10 / 11 (64-bit)
- ASIO-compatible audio driver recommended
- VST3-compatible DAW for plugin operation
- User-supplied NAM models and cabinet IR files

No NAM models or cabinet impulse responses are included by default.

## Development Technologies

- C++
- Visual Studio 2026
- CMake
- JUCE Framework
- Steinberg VST3 SDK
- ASIO
- Neural Amp Modeler Core
- Eigen
- Inno Setup
- PowerShell

## Development Status

DST Guitar Suite is currently under active development.

This is a beta release. Bugs, compatibility issues and unexpected behavior may occur.

Feedback, bug reports and feature suggestions are welcome through the GitHub Issues section.

## Acknowledgements

Special thanks to the developers and communities behind:

- Neural Amp Modeler
- JUCE Framework
- Steinberg VST3 and ASIO
- Eigen
- Inno Setup

Third-party components are subject to their respective license terms.

---

**DST Guitar Suite**

*One unified interface. Three independent plugins. Your tone, your signal chain.*
