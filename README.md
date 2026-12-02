<h1 align="center">Serato DJ Pro - Digital Vinyl Mixing Software on Windows 10/11</h1>

<p align="center"><i>A DJ performance application that reads control signals from supported turntables, CDJs and controllers and applies them to digital audio files. The Windows build runs the mixing engine, stem separation, and audio routing on the local machine. Library management and hardware mapping are handled inside the same process.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6f42c1?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Serato DJ Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://bulentpatterson.github.io/serato-dj-pro-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Serato DJ Pro is a mixing application for Windows that plays digital audio files and applies time-stretch, key lock, and scratch simulation to them. It accepts control signals from hardware that emits Serato timecode, from MIDI controllers, or from the keyboard and mouse. The Windows build performs audio decoding, stem separation, and effect processing on the host CPU and routes the result to an ASIO or WASAPI output device.

The application installs as a standard desktop program under `C:\Program Files\Serato` and registers audio and HID drivers during setup. It reads the user's music library from a folder the user selects, and writes crates, cue points, and analysis data back to that library and to its own app data directories. The user decides which hardware to connect, which audio device to use, and where the library lives. The product pre-configures the audio engine, the timecode decoding path, and the file analysis pipeline.

## Capabilities

* Decodes timecode control signals from Serato Control Vinyl and Control CD through a supported audio interface and maps them to playback position.
* Applies time-stretch and key lock to tracks during playback, with independent pitch and tempo controls.
* Writes cue points, saved loops, and beat grid markers to the track's analysis record and recalls them on reload.
* Separates a loaded track into vocal, instrumental, bass, and drum stems for live use.
* Routes master and cue audio to separate output channels on a multi-output ASIO device.
* Registers a MIDI and HID device layer so supported controllers map faders, jog wheels, and pads without manual assignment.
* Records the master output to a WAV file at a selectable sample rate through the built-in recorder.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 4 GB | 16 GB |
| GPU or network | DirectX 9 capable display adapter | Dedicated GPU for video plugin use |
| Storage | 5 GB free for application and cache | SSD with 20 GB free for library and stems |
| Audio hardware | Built-in output or any WASAPI device | ASIO interface with 2 stereo output pairs |

## Engine Comparison

| Engine mode | Max sample rate | Latency (ASIO, 256 buffer) | Stem separation | Best for |
|---|---|---|---|---|
| WASAPI shared | 48 kHz | 20 to 30 ms | Yes | Bedroom practice on laptop speakers |
| WASAPI exclusive | 96 kHz | 8 to 12 ms | Yes | Controller use without an ASIO driver |
| ASIO native | 192 kHz | 3 to 6 ms | Yes | Club and booth setups with a dedicated interface |
| Timecode vinyl | 96 kHz | 5 to 10 ms | Yes | Turntable scratching through an interface |
| Timecode CD | 96 kHz | 5 to 10 ms | Yes | CDJ setups without a laptop-mounted controller |

Pick ASIO native when a multi-output interface is available and cue routing matters. Use WASAPI exclusive or timecode modes when the hardware has no ASIO driver, accepting slightly higher latency.

## Configuration Reference

Serato DJ Pro keeps user data under the roaming and local app data folders, with shared database files under ProgramData.

| Path | Purpose |
|---|---|
| `%APPDATA%\Serato\Serato DJ Pro` | User settings, controller mappings, and preferences |
| `%LOCALAPPDATA%\Serato\Serato DJ Pro\Cache` | Waveform and analysis cache for loaded tracks |
| `%LOCALAPPDATA%\Serato\Serato DJ Pro\Logs` | Application logs and crash reports |
| `%PROGRAMDATA%\Serato\Serato DJ Pro` | Shared database files and track analysis records |
| `%APPDATA%\Serato\Serato DJ Pro\Recordings` | Default output folder for recorded mixes |
| `%PROGRAMDATA%\Serato\Serato DJ Pro\Plugins` | Location scanned for installed audio and video plugins |

## Everyday Usage

* Open the Setup panel, choose the Audio tab, and select the ASIO device that matches the connected interface.
* Drag a track from the crate list onto a deck and press the Analyze button to build its waveform and beat grid.
* Enable Stems on the deck, then use the four stem faders to mute or solo vocal, instrumental, bass, and drum parts.
* Press the record button, pick a destination folder, and capture the master output while mixing.

## FAQ

### Does Serato DJ Pro work without a connected controller or turntable?
Yes. The application runs in offline mode using the keyboard and mouse for transport and mixing, though hardware unlocks the full feature set and timecode modes.

### Can I run two audio interfaces at once for master and cue?
Only if the interface presents both output pairs under a single ASIO driver. Two separate devices are not combined by the application.

### Where are cue points stored if I move my music library?
Cue points and beat grids are written into the Serato database under `%PROGRAMDATA%` and linked to file paths. Moving files without rescanning breaks the links until the library is relocated in the app.

### Does stem separation change the original audio file?
No. Stems are generated as derived data and cached alongside the analysis record. The source file is read and left unmodified.

## Notes

Serato DJ Pro is a product of Serato Audio Research. Windows, ASIO, and WASAPI are features of Microsoft Windows and their respective driver vendors. Hardware compatibility is determined by the device manufacturer's published Serato support list.