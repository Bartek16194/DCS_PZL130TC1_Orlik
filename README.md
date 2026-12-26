<h1 align="center">PZL-130 TC-I Orlik for DCS World</h1>
<p align="center"><strong>Version 1.0 · Polish turboprop trainer · Free community module by Bartek16194</strong></p>

![Orlik 044 under the lights in the hangar](Preview/GitHub/Hangar.png)

<p align="center">
  <strong><a href="https://github.com/Bartek16194/DCS_PZL130TC1_Orlik/releases">Download the latest release</a></strong>
  · <a href="https://discord.com/invite/7gxJfUQFV8">Join Discord</a>
  · <a href="#pilot-resources">Manuals</a>
  · <a href="#installation">Installation</a>
</p>

The **PZL-130 TC-I Orlik** is a Polish military turboprop trainer. This free DCS World module puts you in the front seat with a clickable analogue cockpit and a custom flight model. Fly a training circuit, navigate by radio beacon or practise formation flying over the Caucasus.

## Features

### OrlikFM flight model

- Custom external flight model (EFM) with forces calculated separately for **18 sections per wing**.
- Propeller slipstream effects on the wings, tail and control response.
- Asymmetric stalls and distinct left and right spin behaviour.

### Engine and systems

- **Walter M601T** turboprop with start-up, temperature and fuel consumption modelling.
- **Avia V510T** five-blade propeller with governor, beta range and reverse thrust.
- Electrical, fuel and hydraulic systems. Battery voltage and starter current affect engine start-up.
- Pitot icing, instrument errors and working pitot heat.

<p align="center">
  <img src="Preview/GitHub/Trainer.png" width="49%" alt="Orlik 044 with the landing gear down">
  <img src="Preview/GitHub/Pilot.png" width="49%" alt="Pilot in the front seat under the closed canopy">
</p>
<p align="center">
  <em>Orlik 044 · Studio renders of the DCS module</em>
</p>

### Pilot and cockpit

- **Animated pilot** in cockpit and external views. Hands and feet follow the controls, and the pilot looks into turns.
- Animated helmet visor, adjustable mirror and an in-cockpit kneeboard with **11 pages**.
- **121 clickable controls** in the front cockpit, analogue instruments, a fuel computer, warning lights and lamp tests.
- Polish and English cockpit labels, kneeboard pages and flight manuals.

<p align="center">
  <img src="Preview/GitHub/Cockpit.png" width="49%" alt="Front cockpit with Polish labels and analogue instruments">
  <img src="Preview/GitHub/Navigation.png" width="49%" alt="RS-6106 radio and navigation controls on the centre panel">
</p>

### Radio and navigation

- **RS-6106 VHF radio** · 20 programmable channels, DCS radio menu, DCS Voice Chat and SRS integration.
- **ARL-1603 ADF** · 10 presets for NDB navigation, plus a GIK heading indicator and marker beacon receiver.
- **KT 76A transponder** · Mode 3/A code sharing with LotATC via SRS.
- **Cockpit GPS** · Optional [NS430 3D mod](https://github.com/Bartek16194/DCS-NS430-3D-Mod/releases), installed separately.

### Failures and damage

- **29 configurable failures** in the DCS Mission Editor, with adjustable timing and probability.
- **36 damage zones** with effects on lift, drag, control response and aircraft systems.
- Manual landing gear uplock releases and nitrogen-powered emergency gear extension.

### Visuals, sound and missions

- Reworked 3D model and animations, PBR materials, instrument lighting and rain on the canopy.
- Three liveries with dynamic aircraft numbers — **Orlik**, **Christmas Reindeer** and **Orlik Tribute**.
- An **SCSG-5PZL smoke generator** with 10 minutes of smoke.
- Separate engine and propeller sounds for cockpit and external views.
- **9 Instant Action missions** and **7 interactive training missions** on the Caucasus map.

## Limitations

The EFM simplifies aerodynamic forces and moments. Icing affects instrument readings only.

The module supports one pilot in the **front cockpit**. A functional rear cockpit and multicrew support are not planned.

## Pilot resources

| Language | Flight manual | Kneeboard checklists |
| --- | --- | --- |
| English | [Pilot’s manual](PZL-130TC1/Doc/Orlik-TC-I-Manual-EN.pdf) | [Kneeboard](PZL-130TC1/Doc/Orlik-TC-I-Kneeboard-EN.pdf) |
| Polski | [Instrukcja pilota](PZL-130TC1/Doc/Orlik-TC-I-Instrukcja-PL.pdf) | [Nakolannik](PZL-130TC1/Doc/Orlik-TC-I-Kneeboard-PL.pdf) |

## Discord and support

[Join the Orlik Discord](https://discord.com/invite/7gxJfUQFV8) to talk to other pilots. Already a member? Visit the [support channel](https://discord.com/channels/608014479166275585/1583213891633160322) or [report a bug](https://discord.com/channels/608014479166275585/1583213780463128686).

## Installation

<details>
<summary><strong>Install the Orlik</strong> · DCS World for Windows</summary>

Download **TC130-1.0.zip** from [Releases](https://github.com/Bartek16194/DCS_PZL130TC1_Orlik/releases). Close DCS and extract the ZIP into your active DCS profile folder. The resulting path should be

```text
%USERPROFILE%\Saved Games\DCS\Mods\aircraft\PZL130TC1\entry.lua
```

If your profile uses `DCS.openbeta`, substitute that folder for `DCS`.

</details>

## Credits

**DCS World module development** · Bartek16194

Thank you to **Michał “empeck” Puto** for permission to use material from SimHangar’s [unreleased FSX project](https://il2forum.pl/index.php/topic,9165.0.html) and release the Orlik for DCS World.

**Original 3D model** · Michał Puto and Michał “some1” Krawczyk · SimHangar © 2009 Michał Puto<br>
**Original flight model data** · Jacek Simon
