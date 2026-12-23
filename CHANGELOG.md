# Changelog

## v4.0.0-rc2 (2026-12-23)

- **Scene length:** a Videosly scene ends when its line ends, so clip time after the voice is cut. Lines now aim at about 90% of their clip, and video prompts put the key moment in the first two thirds.
- **One continuous picture:** image prompts ask for one picture and never describe halves or panels (black bars and a two-panel picture were seen with 3D in 9:16).
- **Dialog timing:** wait about 9 s after Create Video before typing the next prompt.
- **Captions:** coloured presets can fade on bright scenes; check one bright frame.
- Tested with three 3D emotional films (two 9:16, one 16:9); see `docs/tested-run.md`.

## v4.0.0-rc1 (2026-12-23)

Release candidate for VideoExpress 4.0. Replaces 0.3.1.

- **Standalone prompt.** `SYSTEM_PROMPT.md` now holds the whole workflow in Sections 0–8 (rules, intake, plan and ledger, prompts, voice, clips, Videosly assembly with the stall guard, delivery, troubleshooting). The playbook and compact prompt are folded in.
- **No approval round.** The script is posted in the production card and production continues. The user can still change a line before the clips finish. Voice ownership is asked in the intake.
- **No preflight.** Connector reads are working steps, not a report.
- **VideoExpress 4.0 dialog:** Photorealistic (Cinematic) image type; untick the public gallery box every time the dialog opens; untick the image prompt enhancer after every edit; one picture per Create Image; Advanced Mode → Video Only (No Sound) + Manual Video Length; record the Video ID shown after Create Video.
- **Clip matching:** library labels are a rewritten prompt, so prompts carry no tags. Match by Video ID, start picture, order and real length.
- **Lengths:** clips come out about 0.3–0.7 s longer than asked (7 → 7.3 s, 8 → 8.7 s). Lines are planned at about 2.2 words per second, never longer than their clip.
- **Prompt endings:** image prompts end "No writing, logos or watermarks."; video prompts end "Quiet room tone only. No voices, no music, no on-screen text."
- **Consistency:** a fixed OBJECT text in every image prompt and a picture check against shot 1.
- **Voice ID:** the order to find the numeric CloneVoice ID (voice result block if shown → connector voice search → Videosly picker), since the 4.0-era My Voices card showed no ID block.
- **Videosly steps and stall guard** kept from 0.3.1: one cloned-voice project at a time, verified-stall rule, one replacement, one retry on a first-clip 404.
- **Videosly:** one passage per shot (each shot its own scene), `end` set to the clip's real length, and a library fallback when the connected VideoExpress account can't list the clips. Assembly tested on 2026-12-23 for two films (9:16 and 16:9).
- Examples: `examples/cold-glass.md` updated with 4.0 prompts and shorter lines; new `examples/bread-rises.md` (16:9).

## 0.3.1 and earlier

Previous community version (three-app workflow with playbook, compact prompt and skill references), tested end to end on 2026-12-04.
