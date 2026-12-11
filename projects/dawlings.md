---
layout: page
title: dawlings
permalink: /projects/dawlings/
---

**Godot 4.7 · 3D music studio game · MIT**
Source: [github.com/jacob-sabella/gd-dawlings](https://github.com/jacob-sabella/gd-dawlings)

A music studio you walk around in. The mixing desk, the rack plugins, the cable routing and the tape machine are all physical objects in the room. You turn the knobs, move the faders and patch the cables yourself, and the reels turn while the song plays.

It has its own engine built in, so you don't need any other music software. It opens on a demo song. If you already have a project in Reaper, it can drive that instead, live.

It's early and still in development. Builds for Linux and Windows are on the [releases page](https://github.com/jacob-sabella/gd-dawlings/releases).

Written almost entirely with Claude, directed and reviewed by me.

![The studio](https://raw.githubusercontent.com/jacob-sabella/gd-dawlings/master/docs/media/venue-studio.jpg)

## What's in it

- A modular synth room with modules from Mutable Instruments, Airwindows and DaisySP
- A singer built on the [CHIMERA](https://github.com/jamesondh/chimera-vocal-synth) voice
- Visuals that react to the audio
- Songs save as `.dawproject` files, the open format Bitwig, Studio One and Cubase also use
- Multiplayer. One person hosts and others join, and everyone works the same desk
- PC VR

## How it works

- The gear in the room doesn't know what's making the sound. It sends the same commands to whichever backend is loaded, either the built-in engine or Reaper
- The built-in engine is [dawkit](/projects/dawkit/), a DAW engine for Godot that I split out into its own repo
- The Reaper link uses OSC for things that move and a ReaScript bridge for structure, like creating routing
- A full list of the other people's work it uses is in [CREDITS.md](https://github.com/jacob-sabella/gd-dawlings/blob/master/CREDITS.md)
