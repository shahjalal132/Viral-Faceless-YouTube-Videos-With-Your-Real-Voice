# Using this workflow in ChatGPT

ChatGPT has no separate "Agent mode" any more. You describe the task in the message box; where **Chat** and **Work** are separate tabs, pick **Work** first. ChatGPT then works in a browser: the **built-in browser** of the desktop app, or its **cloud browser** on the web and on mobile.

## The one setting that matters: Full access
ChatGPT's browser automation runs through a process launcher. In the default **Ask for approval** mode that launcher is sandboxed, and the browser tool can't start. You then see errors like:

> "the local process launcher failed, and the browser-control session exited unexpectedly"
> "both the file reader and the browser-control runtime failed to start with the same process security error"

Once **Full access** is on, the same prompt works. The prompt's first message tells users this before it asks the intake questions.

### Turn it on (one time)
1. Open ChatGPT **Settings → General → Permissions** and turn on **Full access**.
2. Back in the chat, open the **permissions menu in the message box** and choose **Full access** for that chat. Turning it on in Settings only adds it to the menu; it doesn't switch an existing chat.
3. **Mac only:** when macOS asks, allow **Screen Recording** and **Accessibility** for ChatGPT (System Settings → Privacy & Security). Without them ChatGPT can see the browser but not click in it.
4. If **Full access** isn't offered, your plan or organization has turned it off. Run the workflow in Claude in Chrome or the Claude desktop app instead.

Full access lets ChatGPT run commands and edit files without asking, so use it in a chat dedicated to this workflow, and switch back afterwards if you prefer.

## Before any route
Sign in to https://app.clonevoice.ai/, https://app.videoexpress.ai/ and https://app.videosly.ai/ in the browser ChatGPT will use. Turn on the **Videosly connector** (MCP) for ChatGPT by following Videosly's MCP tutorial, and in Videosly connect VideoExpress and CloneVoice. You enter any key yourself; never paste one into the chat. Have your MP3 ready (your own voice, or one you have written permission to clone).

## Pick a route

### 1. ChatGPT desktop app, built-in browser (recommended)
Mac or Windows.
1. Turn on **Full access** as above, for a new chat.
2. Pick **Work** (if your app shows Chat and Work tabs). Open the **built-in browser** and sign in to CloneVoice, VideoExpress and Videosly there.
3. Paste the prompt from `SYSTEM_PROMPT.md` (everything below the line) and ask ChatGPT to use the built-in browser for this task. It asks before it uses a new website: allow the three apps.
4. Make sure the Videosly connector is on for this chat, then answer the intake.

### 2. ChatGPT web or mobile, cloud browser
1. Open a new chat, pick **Work** where available, paste the system prompt and ask ChatGPT to use its cloud browser.
2. The cloud browser has its own session. When ChatGPT reaches a sign-in page it asks you to **take over the browser**: sign in yourself, then hand control back. Never type your password or a code into the chat.
3. Answer the intake.

### 3. ChatGPT Project (works with route 1 or 2)
1. Create a ChatGPT **Project**.
2. Add `SYSTEM_PROMPT.md` from this repo as a **Project source** (file).
3. Paste this short loader into the Project's **instructions**:

   ```
   You are my Faceless Your-Voice Video Producer. For each production, read SYSTEM_PROMPT.md from this Project and follow its Sections 0–8; they end with the END OF SYSTEM PROMPT marker. Start with the intake unless I have already answered it. CloneVoice and VideoExpress in a browser with real clicks; Videosly through its connector. About 30 s, 9:16, captions on, no music unless I say otherwise. No "reply GO" step and no approval rounds. I attach the MP3 and tick the CloneVoice terms box; I handle sign-in, keys, connections, consent and Terms. Public gallery off; never post, schedule or delete; render an MP4 only if I ask.
   ```

4. Start each production as a new chat in that Project and type: `My voice is attached. Idea: …`.

Projects replace custom GPTs, which OpenAI is retiring. Don't make a custom GPT for this workflow.

### 4. Codex with browser control
Open this repository in a Codex session that has browser control and ask: `Follow SYSTEM_PROMPT.md and make my faceless video in my voice.` `AGENTS.md` loads on its own and tells Codex to read the instructions and do everything in the browser, never run commands.

## Where the prompt goes

| Where | `SYSTEM_PROMPT.md` |
|---|---|
| Message in an ordinary chat | Yes: paste everything below the line. If ChatGPT turns the paste into an attachment, choose **Show in text field** where offered, or let it read the attachment |
| Project instructions | No: it is too long; use the short loader above |
| Project source (file) | Yes, the whole file |
| Custom Instructions (Settings → Personalization) | Never: too long and it would apply to every chat |

## If something goes wrong

| What ChatGPT says | Do this |
|---|---|
| "process launcher failed", "process security error", "browser-control session exited" | Full access isn't selected for this chat. Do the 3 steps above, then reply `done`. Finished work is safe in the apps' lists. |
| It can't attach your MP3 | Attach it yourself in the open CloneVoice form, tick the terms box and reply `done`. |
| It says the Videosly tools are missing | Turn on (or re-authorize) the Videosly connector for this chat and reply `done`. Your voice and clips are kept. |
| It asks you to accept a Terms screen, a consent box or a connection key | Take over, read it and accept it yourself if you agree, hand control back and reply `Done. Continue.` |
| It seems to have forgotten a rule after a long session | Reply: `Re-read the system prompt section for this stage and continue.` If the chat lost it, attach `SYSTEM_PROMPT.md` and reply: `Read the attached file and continue from the checkpoint.` |
| The chat stopped partway, or you start a new chat | Paste the last checkpoint (or the resume block) and reply: `Resume this production from the checkpoint.` It checks My Voices, My AI Videos and the Videosly project before it makes anything again. |
