---
title: Squavy
description: A digital audio workstation in the browser, built on modular synthesizers.
tags:
  - project
---

![[logo.png|200]]

**Squavy** is a digital audio workstation (DAW) that runs in the browser and makes sound with modular synthesizers.

- **Stack:** TypeScript, SolidJS, WebAssembly
- **Year:** 2025
- **Source:** [Squavy-DAW on GitHub](https://github.com/Squavy-DAW)

## Documentation

- [[features|Features]]: what Squavy can do
- [[architecture|Architecture]]: how it is built

## Why I built it

Squavy was the project my team and I worked on as our diploma project. We wanted to create something where you can interact with others. Some time before we thought of this project, we wanted to create a decentralized messaging app akin to matrix. After brainstorming a few hours we arrived at our conclusion to create some kind of music production website, thus Squavy was born. Squavy underwent many development cycles and was even renamed once.

# How Squavy works

Squavy is a music studio that runs in the browser. You write notes, build your own instruments by wiring modules
together, and arrange everything on a timeline. Several people can work on the same song at once.

_This describes the intended design. For what works today, see [features.md](features.md)._

## The big picture

![Edits change the project data. That drives the synth engine, in the browser or in Squidge, and is shared with collaborators through a relay server.](./diagrams/system.svg)

Everything revolves around the **project data**: one object that holds the whole song. The editors only change that
object. Each change then goes two ways:

- **To the synth engine**, which turns it into sound.
- **To the server**, which passes it on to your collaborators.

When a collaborator changes something, it arrives as a project change too. Their computer and yours then produce the
same sound independently: the network carries edits, not audio.

| Repository | What it is                                      | Built with                            |
| ---------- | ----------------------------------------------- | ------------------------------------- |
| `Squavy`   | The app: editors, project data and synth client | TypeScript, SolidJS                   |
| `Synth`    | The audio engine, called `smse`                 | Rust                                  |
| `Squidge`  | Optional desktop app that adds VST plugins      | C++ (JUCE), with the same Rust engine |
| `Server`   | Passes messages between collaborators           | Rust (axum, socketioxide)             |

## What a song is made of

- **Pattern:** a group of notes, drawn in the piano roll. Each note has a pitch, start and length in beats.
- **Sample:** an audio file you uploaded.
- **Instrument:** a set of connected modules that turns notes into sound.
- **Track:** one instrument, its volume and panning, and the patterns or samples placed along the timeline.

A pattern can be placed many times. Editing it changes every copy.

| Editor                        | What you do there                        |
| ----------------------------- | ---------------------------------------- |
| Piano roll (`midi-editor`)    | Write the notes of a pattern             |
| Node editor (`synth-editor`)  | Wire up an instrument                    |
| Track view (`track-editor`)   | Arrange patterns and samples into a song |
| Pattern list (`pattern-list`) | Organize patterns and samples in folders |

## The synthesizer

### From an edit to a sound

Say you turn an oscillator's volume knob:

1. The node editor changes the gain value in the project data.
2. Squavy compares the project with its previous version to find what changed.
3. The **synth client** turns that change into a command, `update-oscillator-gain`.
4. The **synth engine** applies it, and you hear it in the next block of audio.

The engine is written in Rust, compiled to WebAssembly, and runs in an **AudioWorklet**: a browser thread reserved for
audio, so a busy interface doesn't make the music stutter. The browser asks it for 128 samples at a time, hundreds of
times a second.

### Inside an instrument

![Notes go through an arpeggiator to an oscillator and envelope. The audio leaves through the out node into the track mix.](./diagrams/instrument.svg)

This is an example; you can wire modules however you like. Two kinds of signal run through the cables: **notes**, which
say what to play, and **audio**, the sound itself.

| Module      | Takes         | Gives | What it does                                                |
| ----------- | ------------- | ----- | ----------------------------------------------------------- |
| Input       | –             | notes | Where the track's notes and your live playing come in       |
| Arpeggiator | notes         | notes | Plays a chord one note at a time                            |
| Chord       | notes         | notes | Adds extra notes to each one you play                       |
| Oscillator  | notes         | audio | Generates a tone: sine, square, pulse, sawtooth or triangle |
| Sampler     | notes         | audio | Plays an audio file at the pitch of each note               |
| Envelope    | notes + audio | audio | Shapes how each note fades in and out                       |
| Plugin      | notes         | audio | Runs a VST plugin through Squidge                           |
| Out         | audio         | –     | Sends the instrument's sound to the mix                     |

Audio can also **turn a knob**. A slow oscillator connected to another's pitch makes vibrato; connected to its volume,
it makes tremolo.

The engine works backward. For each block, the Out node asks its source for audio, which asks _its_ source, and so on
back to the Input node. All instruments are then mixed using each track's volume and panning.

### Playing the song

The engine keeps a song clock. Play starts it, pause stops it, and seeking moves it. For each block, the engine finds
the patterns under the clock on every track and sends their active notes to that track's instrument. Notes you play
live join them at the Input node, and are heard even while the song is paused.

### Squidge and VST plugins

Browsers can't load VST plugins, so Squidge runs them as a desktop app, with its own copy of the engine:

1. Squavy checks for Squidge on your computer once a second.
2. When it appears, Squavy hands over the engine's complete state, and Squidge takes over where the browser left off.
3. Commands now go to Squidge, which sends finished audio back to the browser to play.
4. When Squidge closes, it returns the state, and the browser engine continues.

You keep using the same editors throughout. The synth client decides which engine gets each command.

## The server

The server is deliberately simple. It never sees your song, only passes encrypted messages between people in the same
session.

### Starting and joining a session

1. The host clicks **Collaborate**. Squavy gets an unused session name from the server and creates an encryption key.
2. Squavy connects and sets the session's password. The host now has an invite link: `/?session=NAME#KEY`
3. A guest opens the link and enters the password.
4. The guest's browser asks the others for the current project, and is then in sync.

Browsers never send the part of a link after `#`, so **the server never gets the key** and can't read the messages.
The password is separate: it only controls who may join. A session is deleted five minutes after everyone leaves.

### How messages travel

| Kind      | Goes to                                | Used for                            |
| --------- | -------------------------------------- | ----------------------------------- |
| Broadcast | Everyone else                          | Sharing an edit or mouse position   |
| Unicast   | One person                             | Asking a new arrival for their name |
| Request   | Everyone else; the first answer counts | Getting the project when joining    |

Only the **changes** are sent, such as "note 12 is now longer", so editing stays fast in a large song. To avoid
conflicts, a pattern or instrument someone is editing can be locked. Samples are copied between browsers when needed.

## Words used here

| Term               | Meaning                                                          |
| ------------------ | ---------------------------------------------------------------- |
| AudioWorklet       | Browser thread reserved for producing audio                      |
| MIDI               | The standard way keyboards and music software describe notes     |
| VST                | The standard format for music plugins                            |
| WebAssembly (WASM) | Lets languages like Rust run in the browser at near-native speed |
| Relay              | A server that only passes messages along                         |
