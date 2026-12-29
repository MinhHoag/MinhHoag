<h2 align="center">Minh Dang</h2>

<p align="center">
  Computer Engineering senior at the University of Kansas, graduating May 2027.<br>
  I build embedded devices and Windows apps, from offline speech recognition on an ESP32-S3 to a shared clipboard for iPhone and PC.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/minhhoag1806"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

## Main projects

### [MAP · Muse AI Pal](https://github.com/MinhHoag/map-device)

A pocket voice companion with an e-paper display. It recognizes spoken task commands on the ESP32-S3 and saves edits offline, then syncs over Wi-Fi.

<p align="center">
  <a href="https://github.com/MinhHoag/map-device"><img src="assets/map-showcase.gif" width="69%" alt="Animated showcase of the MAP enclosure design"></a>
  <a href="https://github.com/MinhHoag/map-device/blob/main/assets/prototype-awake.jpg"><img src="assets/map-prototype.jpg" width="29%" alt="MAP prototype with the e-paper home screen and three buttons"></a>
</p>

To fit the speech model in flash, I used 4-bit quantization to shrink it from **39 MB to 5.99 MB**. On 12 held-out voice commands recorded with the board's microphone, fine-tuning improved recognition from **3 to 9 correct**. [Engineering report](https://github.com/MinhHoag/map-device/blob/HEAD/docs/ENGINEERING_REPORT.md)

**Stack** · ESP32-S3, C++, TinyML, e-paper

### [EasyClipboard](https://github.com/MinhHoag/EasyClipboard)

Copy text or a photo on your iPhone and paste it on Windows, or send it back the other way. [Download](https://github.com/MinhHoag/EasyClipboard/releases/latest) · [Setup guide](https://github.com/MinhHoag/EasyClipboard/blob/HEAD/docs/install.md)

<p align="center"><a href="https://github.com/MinhHoag/EasyClipboard"><img src="assets/easyclipboard.png" alt="EasyClipboard on Windows showing searchable clipboard history and a photo ready to copy" width="640"></a></p>

Pair once with a QR code. Transfers work over Wi-Fi or cellular through Tailscale, and you can search encrypted clipboard history by text or date.

**Stack** · C#, .NET WinForms, iOS Shortcuts, Tailscale

## Side project in focus

### [Sirenuse](https://github.com/MinhHoag/Sirenuse)

What started as a small lyrics overlay for Windows has grown into a native music companion. Follow each word as it plays, pop out a mini player, or open a full-screen lyrics view.

<a href="https://github.com/MinhHoag/Sirenuse"><img src="assets/sirenuse-demo.webp" alt="Sirenuse switching from a compact lyrics overlay to playback controls, a mini player and full-screen lyrics" width="100%"></a>

The mini player, settings and full-screen view each run in a separate process that exits when you close it.

**Stack** · Rust, Win32, Direct2D, DirectComposition

## Experience

- **VNG Corporation, Frontend Software Intern** · `Jun 2025 – Aug 2025`
- **University of Kansas, Undergraduate TA, Physics I** · `Spring 2026`

## Hardware and Embedded

- **FPGA Combination Lock**: four-digit lock on a Nexys A7, written in VHDL.
- **Automatic Braking System**: Arduino car that brakes using a LiDAR sensor, in C/C++.

## Events and Hackathons

### [Lumi](https://github.com/ChinhQuy29/techstars)

<a href="https://github.com/ChinhQuy29/techstars"><img src="assets/lumi.png" alt="Lumi home screen with the robot character" width="100%"></a>

Learning companion where kids teach math to a character. Built with a team at Techstars.

<details>
<summary>Details</summary>
<br>

Kids correct the character's deliberate mistakes and explain their reasoning. I built the phone joystick controls, Town navigation and the worksheet practice flow, kept the tutor's hints on the selected problem, and applied playtest feedback.

**Stack** · React, TypeScript, Python, FastAPI

</details>

### [The Moss Veil](https://devpost.com/software/the-moss-veil)

<a href="https://devpost.com/software/the-moss-veil"><img src="assets/the-moss-veil.png" alt="The Moss Veil gameplay with the player and a red forest boss" width="100%"></a>

2D platformer, Best Beginner Project at HackKU 2024.

<details>
<summary>Details</summary>
<br>

Built in a weekend. I led the team, learned Unity during the event, and worked on gameplay, animation mapping and level design.

**Stack** · Unity, C# · [Assets](https://github.com/MinhHoag/Assets)

</details>

## Just for fun

### [ASCII Aquarium](https://github.com/MinhHoag/ascii-aquarium)

A little Windows aquarium made out of text. Name the fish, drop food at the surface and rearrange the tank.

<a href="https://github.com/MinhHoag/ascii-aquarium"><img src="assets/ascii-aquarium.png" alt="Colorful ASCII fish swimming above a lighthouse, plants and a treasure chest" width="100%"></a>

## Other software

### [Your GPA Must Be Desperate](https://github.com/MinhHoag/desperate-gpa)

<a href="https://minhhoag.github.io/desperate-gpa/"><img src="assets/desperate-gpa.png" alt="Your GPA Must Be Desperate gameplay" width="100%"></a>

A study game made from your own notes. [Live site](https://minhhoag.github.io/desperate-gpa/)

<details>
<summary>Details</summary>
<br>

Build a question deck from your notes locally or with AI, then play through timed waves with combos, shields and a boss round.

**Stack** · JavaScript

</details>

### [CustomFolder](https://github.com/MinhHoag/CustomFolder)

<a href="https://github.com/MinhHoag/CustomFolder"><img src="assets/customfolder.png" alt="CustomFolder settings in Playnite" width="100%"></a>

Playnite extension that makes a folder for each game.

<details>
<summary>Details</summary>
<br>

Open source. Creates per-game folders from presets, with custom base folders, path checks for safer file operations, and support for portable Playnite. Versioned releases, listed in the Playnite add-on database.

**Stack** · C#, Playnite SDK

</details>

## Tools and technologies

![C](https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-24292F?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![VHDL](https://img.shields.io/badge/-VHDL-4B5563?style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/-Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![ESP32](https://img.shields.io/badge/-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/-Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

**Windows development** · .NET, WinForms, Win32, Direct2D, DirectComposition.<br>
**Hardware and embedded** · TinyML, BLE, FPGA (Nexys A7), Arduino, ESP32-S3, UART, soldering, circuit prototyping, PCB layout.<br>
**Engineering tools** · MATLAB, PSpice, Autodesk EAGLE, Webots.
