<!-- The public README: canonical here and mirrored to trackplustrace/Rimpeling by CI's release job on publish
     (Docs/assets/rimpeling.png as assets/rimpeling.png; the manual and index.html to docs/). Edit it here, never on
     GitHub. Build steps for this repo are in CLAUDE.md. -->

# RIMPELING

### A filter bank that follows a moving drawn curve

![Rimpeling](assets/rimpeling.png)

VST3 for macOS and Windows, by [track+trace](https://github.com/trackplustrace).
This is a public beta: it is stable enough to make music with, it is not finished, and it is
not code-signed.

**[Read the manual](https://trackplustrace.github.io/Rimpeling/rimpeling_manual.html)** to see what every control does before installing.

> **Before you install on macOS, read [Installing on macOS](#installing-on-macos).** macOS
> will tell you Rimpeling may contain malware and offer to delete it, and the button that
> deletes it is the default option. There is a way through, but macOS will not show it to you.

## What it is

Rimpeling splits your audio into 64 fixed bands and sets each band's level from a shape you draw.
The shape lies across the spectrum, low frequencies on the left and high on the right, and it
moves: it slides up or down the spectrum at a free rate or one synced to your host. Where the
shape dips, those frequencies are cut, and as it moves the cuts travel with it.

Two layers each hold a shape. **Blend** crossfades between them. **Modulate** lets one layer bend
the other's phase as it moves, the idea behind FM applied to a curve across the spectrum, and
**Amount** sets how far. **Speed** moves both layers faster or slower together, and **Link** makes
B follow A's Cycles, Rate, and sync.

**It only cuts.** A flat curve passes your audio through, and a shape takes level away where it
dips. To lift a shape above your audio, raise **Output** and set **Master Depth** that much deeper:
the tops of the shape then sit above the input and the dips stay where they were. [Levels](#levels)
lists where the bank strays from that.

**The filters never retune.** Motion only changes how loud each band is, so the bank itself stays
the same while audio plays, and the shape moves across it.

Typical territory is moving ripples on pads, drones, and loops, a slowly drifting EQ curve, and
stereo movement where the left and right channels read the shape at different points.

## What you need

macOS 12 Monterey (or later) or Windows 11, and a host that loads VST3 plugins.
On macOS, Rimpeling is tested on 26 Tahoe in Ableton Live 12.3.
On Windows, Rimpeling needs a processor with AVX2, as Live 12 does.

## Installing on macOS

*read this before you download*

macOS will refuse to open the installer and tell you Apple cannot verify it is free of
malware. It says this about all unsigned software. Rimpeling is unsigned because notarisation
requires a paid Apple Developer Program membership. The warning is about a missing certificate,
not about anything found in the software.

Getting past it takes half a minute:

1. Double-click `Rimpeling.pkg`. macOS says *"Rimpeling.pkg" Not Opened* and offers **Done** and
   **Move to Bin**. Press **Done**.
2. Open **System Settings**, go to **Privacy & Security**, and scroll down to **Security**.
   There is a line reading *"Rimpeling.pkg" was blocked to protect your Mac* with an **Open
   Anyway** button beside it. Press that.
3. A second warning appears, telling you not to open this unless you are certain it is from a
   trustworthy source. Press **Open Anyway** again. It sits underneath Move to Bin.
4. Authenticate with Touch ID or your password.
5. The installer opens. Continue through it as normal.

Rimpeling installs to `/Library/Audio/Plug-Ins/VST3`, which every DAW scans, so it will be found on
the next plugin rescan. It installs for all users, so the installer asks for an administrator
password once.

The factory presets install to `/Library/Audio/Presets/track+trace/Rimpeling/Presets` and are
available the first time you open Rimpeling. Your own presets and shapes go to
`~/Library/Audio/Presets/track+trace/Rimpeling` in your home folder, in `Presets` and `Shapes`.
Rimpeling reads both.

The warning applies to the installer, not the plugin itself, so your DAW will load it without
complaint.

## Installing on Windows

The zip contains `Rimpeling.vst3`, a `Rimpeling Presets` folder with the factory presets, and
`JetBrainsMono-OFL.txt`, the licence of the typeface the interface uses.

1. Copy `Rimpeling.vst3` into `C:\Program Files\Common Files\VST3`.
2. Copy the `Factory` folder from `Rimpeling Presets` into
   `C:\Users\<you>\AppData\Roaming\track+trace\Rimpeling\Presets`. Rimpeling makes that folder the
   first time it opens, so open it once first, or make the folder yourself. If you have moved your
   preset folder, copy `Factory` there instead.

The presets show under Factory in the preset list. Your own presets and shapes go to
`C:\Users\<you>\AppData\Roaming\track+trace\Rimpeling`, in `Presets` and `Shapes`.

## Reporting issues

Open an [issue](../../issues). That is what this repository is for.

Include the version number shown in the title bar, to the left of the power button. It matches the
release you downloaded, so it tells us exactly which build you are on. Beyond that: your OS
and DAW with versions, what you did, what you expected, and what happened instead. Say whether
it happens every time or only sometimes, and mention the source material if the problem only
shows up on certain audio.

Crashes, failures, confusing functionality, unexpected behaviour, feature requests, everything
is worth reporting.

## Levels

Nothing in Rimpeling feeds back, so a setting cannot make your audio run away. **Output** sets
the level after the bank, from -24 to +24 dB. There is no dry/wet control: the power button in the
title bar fades to your dry audio and back.

The bank follows the input closely but not exactly. A shape with sharp vertical edges, a square
for example, can lift a narrow region by up to about 2 dB as an edge passes. Below about 40 Hz
the bank rises by up to about 4.5 dB towards 20 Hz, with a flat curve too.

## Source and terms

Rimpeling is not open source. This repository carries the builds, the release notes, and the
issue tracker. The source lives elsewhere and is private. All rights reserved.

It is also a free beta, provided as is and without warranty of any kind. It will have bugs,
and you use it at your own risk.

---

<sub>Built with <a href="https://juce.com">JUCE</a>. The interface is set in
<a href="https://github.com/JetBrains/JetBrainsMono">JetBrains Mono</a> (SIL Open Font License 1.1).</sub>
