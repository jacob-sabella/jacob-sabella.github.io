---
layout: page
title: dawkit
permalink: /projects/dawkit/
---

**Godot 4.7 addon · GDScript + C++ GDExtension · MIT**
Source: [github.com/jacob-sabella/gd-dawkit](https://github.com/jacob-sabella/gd-dawkit)

A DAW engine that runs inside Godot. It has a project model, a mixer and transport on Godot's own `AudioServer`, and saves projects as [DAWproject](https://github.com/bitwig/dawproject) files, the open format Bitwig, Studio One and Cubase read and write.

The engine has no UI of its own. The host app draws whatever it wants and drives the engine through its API. There's an optional 2D DAW interface for a host that wants an ordinary one. [dawlings](/projects/dawlings/) is the first host.

Written almost entirely with Claude, directed and reviewed by me.

## Engine

- Project model with tracks, folders, sends, effects, clips, markers, tempo changes and automation
- Opens DAWproject files from other DAWs too, and the tests check its output against the official schema
- Reads WAV, AIFF, FLAC, Ogg Vorbis and MP3, and writes FLAC
- A metronome and a small built-in electric piano
- Offline time-stretch and pitch-shift

## Native core

- A C++ GDExtension that mixes sample by sample, so clips on different tracks start on the same sample
- Hosts CLAP and VST3 plugins on Linux and Windows, and LV2 on Linux, effects and instruments
- Plugins are scanned in a separate process, so one that crashes on load doesn't take the host down
- A plugin's own window is captured and handed to the host, so it can be shown anywhere, like a texture in a 3D room
