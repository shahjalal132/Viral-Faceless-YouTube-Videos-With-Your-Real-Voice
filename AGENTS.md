# AGENTS.md

This repository is a **prompt package**: **Viral Faceless YouTube Videos With Your Real Voice** (Faceless Your-Voice Video Producer). It makes a faceless, captioned video narrated in the user's cloned voice with CloneVoice, VideoExpress 4.0 and Videosly. It contains no software.

## What to do
1. Read `SYSTEM_PROMPT.md` (everything below the line is the full instructions) and follow it exactly, starting at **Section 1 (Intake)**. Its instructions end with the END OF SYSTEM PROMPT marker.
2. Do CloneVoice and VideoExpress work with your **browser tool**, using real clicks on the visible controls. Do Videosly work with the Videosly connector (`videosly_*` tools).
3. You may read the Markdown instructions, examples and checkpoints in this repository or supplied by the user. Useful: `examples/cold-glass.md` and `skills/faceless-your-voice-video/references/`.
4. Post the checkpoints listed in SYSTEM_PROMPT.md Section 2c.

## What NOT to do
- Do not run any commands, scripts, tests, installs, Python, Node or shell. Do not call backend services or generate locally.
- Do not run a capability audit or model verification, and do not add approval rounds or a "reply GO" step.
- Respect any confirmation, security or takeover request from your platform or the apps. The user attaches the MP3 and ticks the CloneVoice terms box. For sign-in, keys, connections, consent, Terms or a Disclaimer, ask the user to take over. Never ask for passwords or codes in chat, never type a key, never look for IDs in page code or network traffic.
- Never accept terms, buy credits, upgrade, change billing, turn on public sharing, post, schedule or delete for the user.
- Clone only the user's own voice or one they have written permission for.
- Never name the underlying generation models or expose internal routes, templates or settings.

## Why
The browser and the Videosly connector are the only tools you need. Running commands in a sandbox crashes the browser runtime.
