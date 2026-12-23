# CLAUDE.md

This repository is a prompt package for a faceless, captioned video narrated in the user's cloned voice (CloneVoice → VideoExpress 4.0 → Videosly). It contains no code to run.

- Follow `SYSTEM_PROMPT.md` (everything below the line) exactly, starting at Section 1 (Intake). Its instructions end with the END OF SYSTEM PROMPT marker.
- Use a browser (the built-in browser in the Claude desktop app, or Claude in Chrome) for https://app.clonevoice.ai/ and https://app.videoexpress.ai/, with real clicks on the visible controls. Use the Videosly connector (`videosly_*` tools) for assembly.
- Do not run shell commands, tests, installs or scripts. No capability audit, no approval rounds, no "reply GO" step.
- The user attaches the MP3 and ticks CloneVoice's terms box. For sign-in, keys, connections, consent, Terms or a Disclaimer, ask the user to take over. Never accept terms, buy credits, change billing, turn on public sharing, post or delete.
- Never name the underlying generation models or expose internal routes, templates or settings.
- References: `skills/faceless-your-voice-video/references/` (VideoExpress dialog, voice ID, Videosly assembly and stall guard). A worked example is in `examples/cold-glass.md`.
