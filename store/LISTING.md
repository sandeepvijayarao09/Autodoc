# Listing copy — Autodoc for Mac

Autodoc is distributed directly as a notarized DMG, not through the Mac App Store —
screen capture across all applications plus a local model server is not sandbox-compatible.
See [DISTRIBUTION.md](../DISTRIBUTION.md) and [RELEASE_CHECKLIST.md](../RELEASE_CHECKLIST.md).

## One-liner (120 characters max)

```
A menu-bar app that watches how you work and writes the running log for you — entirely on your own Mac.
```

102 characters.

## Short description

```
Autodoc logs what you do across your projects and turns it into a per-project running log,
using a vision model that runs on your own machine. Capture, inference and storage are all
local; the only network traffic is to your own Ollama server on localhost.
```

## Full description

```
Autodoc keeps the log you never get round to writing.

IT WATCHES, YOU WORK
A menu-bar app captures what is on your screen while you are actually working, reads it
with a local vision model, and writes a running log per project. Activity mode means an
idle machine costs nothing.

EVERYTHING IS LOCAL
Capture, inference and storage all happen on your Mac. The only network traffic is to
your own Ollama server on localhost. There is no account, no telemetry, and no server of
ours for your work to reach.

PRIVATE BY CONSTRUCTION, NOT BY PROMISE
Raw screen text is never written to disk in the clear: it is encrypted with CryptoKit
AES-GCM under a key held in the Keychain. Credentials are stripped by a redactor before
anything is stored, summarised or shown to the model. Apps you choose — password
managers, personal messaging — are excluded from capture entirely at the system level,
so they are never recorded in the first place.

BUILT THE WAY APPLE SAYS TO
ScreenCaptureKit for capture, reporting a denied permission explicitly instead of quietly
recording a blank desktop. Swift 6 strict concurrency with actors, so capture never
blocks on the model. A SwiftUI menu-bar app with no Dock icon.

LOGS THAT DO NOT DUPLICATE
Summaries are keyed by session and replace their block, so re-running never leaves you
with the same entry twice.

WHAT IT COSTS YOU
Autodoc runs a real vision model on your own hardware: roughly 10 to 20 seconds of
inference per capture on an M-series Mac. On a laptop during sustained work, you will
notice it. That is the price of not sending your screen to somebody else.

WHAT YOU NEED
macOS 14 or later. Ollama 0.20.0 or later with gemma4:e4b, a 9.6 GB one-time download.
About 10 GB of disk for the model; logs are well under 1 MB a day.
```

## Required disclosures for the release page

State these above the download link:

1. **Requires Ollama and a 9.6 GB model download** — the app does nothing without it.
2. **Needs Screen Recording permission.**
3. Expect 10–20 s of inference per capture; this is CPU/GPU-intensive.
4. Until the app is notarized, Gatekeeper refuses the first launch (right-click → Open).

## Assets

| Asset | Spec | Status |
|---|---|---|
| App icon | full macOS set 16–1024 (`makeicon.swift`) | [ ] verify |
| Screenshot: the menu-bar popover mid-capture | 2560×1600 | [ ] |
| Screenshot: a generated per-project log | 2560×1600 | [ ] |
| Screenshot: excluded-apps setting | 2560×1600 | [ ] |
| Screenshot: the permission explanation | 2560×1600 | [ ] |

Use a demo project. Screenshots of a real log will contain real screen text from your own
work — check every pixel before publishing.
