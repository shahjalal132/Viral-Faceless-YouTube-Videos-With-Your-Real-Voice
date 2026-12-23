---
name: faceless-your-voice-video
description: Make a faceless, captioned video narrated in the user's own cloned voice: clone (or reuse) the voice in CloneVoice, make one silent clip per line in VideoExpress 4.0 in the browser, and assemble with captions in Videosly through its connector. Use when the user wants a faceless or explainer video in their real voice.
---

# Faceless Your-Voice Video

Follow [`SYSTEM_PROMPT.md`](../../SYSTEM_PROMPT.md) (everything below its line) from Section 1. It is the whole workflow; the files below are quick references to the same steps.

- [videoexpress-dialog.md](references/videoexpress-dialog.md): Create Video From Prompt controls, settings, per-shot steps, clip matching and real lengths.
- [voice-and-id.md](references/voice-and-id.md): CloneVoice reuse or clone, and the order to find the numeric voice ID.
- [videosly-assembly.md](references/videosly-assembly.md): connector reads, clip matching, the one generate call, polling, the stall guard and the website fallback.

Browser for CloneVoice and VideoExpress, Videosly connector for assembly. No commands, no approval rounds. The user attaches the MP3, ticks terms and handles keys and sign-in.
