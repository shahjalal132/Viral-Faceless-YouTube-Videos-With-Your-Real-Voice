# Voice: CloneVoice and the numeric ID

Only the user's own voice, or one they have written permission to clone.

1. **Reuse:** https://app.clonevoice.ai/voice (**My Voices**). A Completed clone of this speaker → use it. Clicking a name opens rename (close with X). Never delete.
2. **Clone:** **Clone Voice** (/voice/create): Voice Name (distinct, non-personal), Language, Gender; the user attaches the MP3 (MP3/WAV/WEBM/OGG/M4A, up to 10 min) and ticks the terms box; click **Clone Voice** once; wait for **Completed**.
3. **Numeric ID for Videosly** (`look.voice: "clonevoice:<id>"`), in this order:
   - a voice result block on the card (**Copy voice result JSON**) or another clearly labelled ID → its numeric `id`, never the `uuid` (the `uuid` fails during generation with "CloneVoice: The voice id field is required.");
   - `videosly_find_options {"kind":"voices","query":"<exact name>"}` → only an explicit match to this clone (in testing the search listed only built-in narrators);
   - Videosly's CloneVoice picker on the website *(to confirm in app)*.
   Never guess, never take a number from a URL, never look in page code or network traffic.

In the VideoExpress 4.0-era test (2026-12-23) the My Voices card showed name, language, gender, created date, status and play/favourite/default/download/delete icons, with no ID block.
