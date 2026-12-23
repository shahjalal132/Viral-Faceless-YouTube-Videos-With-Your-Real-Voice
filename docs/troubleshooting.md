# Running it and fixing problems

## Run it
1. Sign in to app.clonevoice.ai, app.videoexpress.ai and app.videosly.ai in the browser your AI uses. Turn on the Videosly connector in your chat app; in Videosly connect VideoExpress and CloneVoice (you enter the keys).
2. Paste everything below the line of `SYSTEM_PROMPT.md` into a new chat and answer the intake.
3. Attach your MP3 and tick CloneVoice's terms box when asked. Take over for any sign-in, key or connection screen.
4. Wait for the final message with the Videosly link. Ask for edits, or "render an MP4".

## Symptom → fix

| What you see | What to do |
|---|---|
| ChatGPT: "process launcher failed" / "browser-control session exited" | Turn on Full access for this chat (CHATGPT_SETUP.md) and reply `done`. |
| "The Videosly tools are missing" | Turn on or re-authorize the Videosly connector for this chat, reply `done`. Voice and clips are kept. |
| The AI can't attach your MP3 | Attach it yourself in the open CloneVoice form, tick terms, reply `done`. |
| The voice search shows only built-in narrators | Normal. Your clone is used by its numeric ID. If no ID is shown anywhere, the AI may ask to use Videosly's own CloneVoice picker. |
| The video failed with "CloneVoice: The voice id field is required" | The wrong ID (the `uuid`) was used; the numeric `id` is needed. |
| The video stays on "generating" with one voice take short | The AI follows the stall guard: it waits, checks CloneVoice My Audio, and makes at most one replacement. Don't start another cloned-voice video meanwhile. |
| The video failed with "… 404" on the first clip | One unchanged retry usually fixes it. |
| The glass (or your hero object) changes shape between shots | Ask the AI to remake that shot's picture with the exact OBJECT text. |
| A clip goes strange near its end | The AI trims it to its good part in Videosly. |
| Captions mishear a word | Ask for a caption fix; the voice stays the same. |
| A scene freezes on its last frame | The line is longer than its clip: shorten the line or remake the clip longer (up to 10 s). |
| The chat stopped partway | Paste the last checkpoint or resume block and reply `Resume this production from the checkpoint.` |
