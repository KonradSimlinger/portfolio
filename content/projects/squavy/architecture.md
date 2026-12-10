---
title: Architecture
description: How Squavy is built.
tags:
  - squavy
---

Back to [[projects/squavy/index|Squavy]].

## Overview

TODO: the big picture. The diagram below is a starting point; adjust it to how Squavy actually works.

```mermaid
flowchart LR
  UI[SolidJS UI] --> State[Project state]
  State --> Engine[Audio engine]
  Engine --> WASM[WebAssembly DSP]
  Engine --> Out[Web Audio output]
```

## Frontend (SolidJS)

TODO: component structure and how state is managed.

## Audio engine

TODO: how audio is scheduled and processed in the browser.

## WebAssembly

TODO: what runs in WebAssembly, which language it is written in, and why.

## Design decisions

TODO: trade-offs you made and what you would do differently.
