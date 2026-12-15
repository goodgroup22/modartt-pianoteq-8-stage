<h1 align="center">Modartt Pianoteq 8 Stage - Physically Modelled Piano Engine for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Modartt Pianoteq 8 Stage - physical modelling piano, live performance software, adjustable instrument models, Windows VST3</i></p>

<p align="center"><img src="./assets/cover.png" alt="Modartt Pianoteq 8 Stage on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://goodgroup22.github.io/modartt-pianoteq-8-stage/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-note velocity curve editing to the Stage tuning panel, saved inside .fxp presets.
* Fixed a MIDI note-off hang when switching instrument models while sustain pedal was held.
* Improved audio engine startup time on multicore CPUs by deferring unused model buffers.
* Reduced memory footprint of the Stage instrument rack by roughly 18 percent at default buffer sizes.
* Removed the legacy DX7-style morph slider from the Stage panel; morphing now lives in the model editor.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 8.3.2 | 2026-02-11 | Per-note velocity curves, MIDI hang fix, lower memory use |
| 8.3.1 | 2026-01-20 | Model editor morph control, ASIO buffer presets, crash fix |
| 8.3.0 | 2025-12-09 | New Stage rack layout, .fxp import rewrite, CPU tuning |
| 8.2.4 | 2025-11-04 | Sustain pedal rework, VST3 scan fix, preset browser search |
| 8.2.3 | 2025-10-15 | HiDPI scaling fix, key release noise, installer cleanup |

## Core features

* Runs the Pianoteq physical modelling engine with no samples on disk, so instrument models load from compact parameter sets.
* Provides a compact Stage rack with eight instrument slots, per-slot gain, pan, and MIDI channel routing.
* Supports VST3 and standalone operation on Windows, with ASIO, WASAPI, and DirectSound output backends.
* Exposes real-time model parameters including hammer hardness, string length, unison width, and pedal noise.
* Ships with the Stage instrument set and allows loading of additional Pianoteq instrument packs.
* Records performances to WAV or MIDI directly from the Stage toolbar without opening a host.
* Maps MIDI CC and pitch bend per slot, with learn mode for assigning controllers to model parameters.

## Migration from previous versions
​
Pianoteq 8 Stage stores presets in a new .fxp structure that carries per-note velocity curves and model morph settings; presets exported from version 7 open, but morph values assigned to the old DX7-style slider are dropped. The settings directory moved from the version 7 user folder to a versioned Pianoteq 8 folder under your Windows user profile, so the old folder is left untouched.

Before upgrading, open the version 7 Stage panel and export your custom presets as .fxp files, then copy them to a backup folder outside the Pianoteq directory. After installing version 8 Stage, use the preset browser's Import command to bring those .fxp files into the new library; MIDI controller assignments made in version 7 must be re-learned because the mapping file format changed.

## FAQ

### Can Pianoteq 8 Stage load instrument packs bought for the full Pianoteq 8?
​
Yes. Stage reads the same instrument pack files as the standard and Pro editions, and any pack already activated on your Modartt account appears in the model list after you sign in from the Stage toolbar.

### Does Stage include the model editor found in the Pro edition?

Stage exposes the main voicing parameters on its rack, but the full per-note and per-string model editor is not part of Stage. Morph settings are adjusted through the simplified panel added in version 8.3.1.

### How does Stage handle multiple MIDI controllers at once?

Each of the eight rack slots accepts its own MIDI channel and device selection, so several keyboards can drive different instrument models in the same session. Controller assignments are stored per preset rather than globally.
​
### Can I run Stage as a VST3 inside a DAW and standalone at the same time?

Yes, provided your audio interface allows shared access or you use different output devices. The standalone app and the VST3 plug-in keep separate preset libraries that both read from the same Pianoteq 8 user folder.

## Notes

Pianoteq is a registered trademark of Modartt SAS. Windows is a trademark of Microsoft Corporation. This page describes the Stage edition of Pianoteq 8 and is not affiliated with or endorsed by Modartt; feature availability follows the official release notes for each version listed above.

<!-- m:3a6cd6452f -->
