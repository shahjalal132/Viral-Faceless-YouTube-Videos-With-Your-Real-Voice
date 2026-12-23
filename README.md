# Viral Faceless YouTube Videos With Your Real Voice (v4.0.0-rc2)

**Faceless Your-Voice Video Producer** for VideoExpress 4.0. Give your AI one recording of your voice and one idea. It clones your voice in CloneVoice, makes one silent clip per line in VideoExpress, and puts them together in Videosly with captions, narrated in your own voice. You get an editable Videosly video you can change before exporting.

- Default: about 30 s, vertical 9:16, captions on, no music. 15–90 s, or landscape 16:9, on request.
- One standalone prompt: [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md). Everything below its line is the whole workflow.
- Status: release candidate. Clips were made on VideoExpress 4.0 before release and assembled in Videosly for five films, 9:16 and 16:9, photorealistic and 3D (see [docs/tested-run.md](docs/tested-run.md)). The cloned voice inside Videosly comes from the end-to-end test of the previous version.

## What you need

- An MP3 of one clear speaker: **your own voice, or one you have written permission to clone**. 1–10 minutes, little background noise.
- CloneVoice (voice cloning), VideoExpress (clip generation) and Videosly with its connector (MCP; included with Videosly All-Access).
- One chat that can use a browser **and** the Videosly connector: the ChatGPT desktop app or web (Work, Full access), Codex with browser control, Claude in Chrome or the Claude desktop app.
- In Videosly, VideoExpress and CloneVoice connected under integrations. You enter any key yourself.

## Quick start

1. Sign in to app.clonevoice.ai, app.videoexpress.ai and app.videosly.ai in the browser your AI uses, and turn on the Videosly connector in your chat app.
2. Paste everything below the line of `SYSTEM_PROMPT.md` into a new chat.
3. Answer the intake: attach your MP3 (or say "use my existing clone"), give the idea, and say any length, ratio, caption or music preference.
4. The AI posts the script and starts. You attach the MP3 and tick CloneVoice's terms box yourself, and you handle any sign-in, key or connection screen.
5. You get the Videosly player link and project ID. Ask for edits, or say "render an MP4" when you want the file.

## What changed from the previous version

- One standalone prompt with the CloneVoice, VideoExpress and Videosly steps folded in; no separate playbook to load.
- No script-approval round: the AI posts the script and keeps going; change any line before the clips finish.
- VideoExpress 4.0 dialog: one picture per Create Image, the image prompt enhancer re-ticks itself, the public-gallery box is ticked on every open, clips matched by Video ID, picture, order and real length (labels are rewritten), clip lengths come out slightly longer than asked.
- New prompt endings: no writing/logos/watermarks in pictures; no voices, music or on-screen text in clips.
- One fixed OBJECT text keeps the hero object the same from shot to shot.
- Voice ID: the CloneVoice card may no longer show the voice result block; the prompt lists the order to find the numeric ID.

See [CHANGELOG.md](CHANGELOG.md), [CHATGPT_SETUP.md](CHATGPT_SETUP.md) and [docs/troubleshooting.md](docs/troubleshooting.md).
