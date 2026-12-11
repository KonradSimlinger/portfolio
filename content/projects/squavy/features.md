---
title: Features
description: What Squavy can do.
tags:
  - squavy
---

# Feature status

## Summary

| Area                                          | State             |
| --------------------------------------------- | ----------------- |
| Node graph to synth (create, update, connect) | Works             |
| Live notes (piano, keyboard, MIDI)            | Works             |
| Piano roll editing                            | Works             |
| Track arrangement                             | Works             |
| Playback and scrubbing                        | Works             |
| Track gain, pan, mute, solo                   | Works             |
| Automations                                   | Empty panel       |
| Sample upload                                 | Works             |
| Sample preview in trees, sample editor        | Stub              |
| Save                                          | Works             |
| Load                                          | Works             |
| Multiplayer                                   | Works             |
| VST plugins through Squidge                   | Not working       |
| Pattern and audio locking between users       | Packet types only |

## TODOs in the code

- **Samples:** upload for sharing, multi-channel, preview, missing-sample download, download progress.
  `SampleRegistry.ts` currently returns an `example.com` placeholder URL.
- **Storage:** more storage providers, save notification.
- **Synth editor:** cable cycle detection, chord name matching, preset chooser.
- **Track editor:** audio sample opening and length, new track on drag.
- **MIDI:** tell the user when MIDI is unavailable.
- **Performance:** faster project diff.

Back to [[projects/squavy/index|Squavy]].
