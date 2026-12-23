# VideoExpress 4.0: Create Video From Prompt (silent clips)

Path: https://app.videoexpress.ai/ → **Create with AI** → **Create Video From Prompt**.

| Control | Set to | Note |
|---|---|---|
| Landscape 16:9 / Vertical 9:16 | the video's ratio | top right |
| Image Type | Photorealistic (Cinematic) | default on open is Human |
| Automatically enhance my image prompt | off | ticks itself again after every Image Prompt edit: untick right before Create Image |
| Use Creative mode, Use Consistent Character | off | |
| Lipsync HD Video, Narration Video | off | Lipsync HD hides the Advanced options |
| Share this in the public gallery | off | ticked every time the dialog opens |
| Advanced Mode | on | shows the three options below |
| Automatically enhance my video prompt | off | |
| Video Only (No Sound) | on | clips come out with no sound track |
| Manual Video Length, sec | the shot's length (3–10) | keeps its last value; use Arrow keys if dragging misses |

Per shot: paste the image prompt → untick the image enhancer → **Create Image** once (one picture, shown in the slider at the top) → picture check → paste the video prompt → set the length → check gallery off and Video Only on → **Create Video** once → record **Video: <id>** from the bottom of the dialog. Wait about 9 s before typing the next prompt: the dialog ignores input while the Create Video spinner runs.

Picture check: hero matches the OBJECT text and shot 1; ratio and framing right, one continuous picture with no black bars or panels (start the prompt with `One single continuous image,`; never "upper half / lower half"); no writing, logo, watermark or face.

Clips: **Media Library → My AI Videos**, newest first; the thumbnail is the start picture; the label is a rewritten prompt ("Starting from the opening frame…"). Match by start picture, order and Video ID (right-click → **Details**). Real length runs about 0.3–0.7 s over the asked length: 7 → ~7.3 s, 8 → ~8.7 s. Three or four jobs at a time were accepted in testing; "Please wait until your existing videos are generated…" means nothing was created: wait and try once more.

Prompt endings: image `No writing, logos or watermarks.`; video `Quiet room tone only. No voices, no music, no on-screen text.` Keep one small, slow action per shot; no narration, tags or quotes in prompts.
