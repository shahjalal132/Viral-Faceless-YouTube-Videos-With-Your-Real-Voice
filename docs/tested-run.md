# What was tested

## VideoExpress 4.0 pre-release test (2026-12-23), v4.0.0-rc1

Scope: the clip steps on VideoExpress 4.0 before its release, and the Videosly assembly through the connector, for two films. Because the clips came from a pre-release server that the Videosly VideoExpress connection cannot reach, they were added through the Videosly library (`lib:` IDs); a built-in narrator was used, so the cloned voice inside Videosly was not re-tested this round.

- **Voice:** an existing completed clone was reused from CloneVoice **My Voices**. The card showed name, language, gender, created date and status with play, favourite, default, download and delete icons; no voice result block or numeric ID was visible on the card. Clicking the name opens an inline rename.
- **Clips:** "Why a cold glass gets wet", 9:16, four shots, Photorealistic (Cinematic), Video Only, manual lengths 7/8/8/7 s.

| Shot | Asked | Real length | Sound | Result |
|---|---|---|---|---|
| S01 dry glass beads up | 7 s | 7.29 s | none | usable |
| S02 vapor dots beside the glass | 8 s | 8.71 s | none | usable |
| S03 macro, dots become droplets | 8 s | 8.71 s | none | usable for 0–4.5 s; an unreal liquid stream appears later |
| S04 a cloth wipes a band | 7 s | 7.29 s | none | usable; the glass is a wider tumbler than in S01 |

Findings that changed the prompt:
- **Share this in the public gallery** is ticked every time the dialog opens.
- **Automatically enhance my image prompt** ticks itself again after every edit of the Image Prompt.
- Create Image gives one picture; the Video ID appears at the bottom of the dialog after Create Video; library cards are labelled with a rewritten prompt.
- Video Only gives files with no sound track at all.
- Clips come out about 0.3–0.7 s longer than asked.
- Pictures are made one by one, so the hero object can change shape: a fixed OBJECT text and a picture check against shot 1 were added.
- Four clip jobs were accepted back to back and finished in about 4–5 minutes.

### Videosly assembly

| Film | Ratio | Segments | Result |
|---|---|---|---|
| Why Does a Cold Glass Get Wet? | 9:16 | 4, one shared passage | ready in about 2 min; 29.2 s; narration word for word; each cut on its line; captions right with the highlight; all four shots became **one scene** |
| Why Does Bread Rise? | 16:9 | 4, one passage each | ready in about 2 min; 29.4 s; four scenes (6.9 / 7.6 / 7.6 / 7.3 s) each shorter than its clip; narration word for word; captions and highlights right |

Findings that changed the prompt: give each shot its own passage so it is its own scene; set `end` to the clip's real length; a built-in narrator reads about 2.9 words a second (the clone about 2.2), so lines planned for the clone fit their clips; if the connected VideoExpress account can't list the clips, the library route works the same way. An MP4 rendered on its own once each video was ready.

### 3D emotional films (2026-12-23)

Clips with Image Type 3D, two fixed character texts per film typed into every prompt (Consistent Character off), built-in narrators.

| Film | Ratio | Shots | Result |
|---|---|---|---|
| The 3 Signs He's Already Gone | 9:16 | 4 | 29.8 s; narration word for word; clean captions, no music |
| Why the Person Who Cheated Feels Guilty Too | 9:16 | 6 | 29.2 s from 48.1 s of clips; narration word for word; white captions, soft music |
| Why Jealousy Feels Like Love (But Isn't) | 16:9 | 6 | 39.8 s from 46.6 s of clips; narration word for word; orange captions, piano music; the last shot's payoff (a bird flying out) was cut |

All 16 clips usable; the characters stayed the same across shots from the fixed texts alone. Findings that changed the prompt: a scene ends when its line ends, so lines fill about 90% of their clip and the key moment goes early; ask for one continuous picture and never describe halves (two 9:16 pictures came back with black bars, one as two panels); wait about 9 s after Create Video before typing; coloured captions can fade on bright scenes.

## End-to-end test of the previous version (2026-12-04), 0.3.1

Cloned voice in CloneVoice, private silent VideoExpress clips, and Videosly generation with connected `ve:` clips and `look.voice: "clonevoice:<numeric id>"`: one narrated, captioned project in the cloned voice, polling with `videosly_get_video`, and an MP4 that rendered on its own when the video was ready. The same tests found the `uuid` failure, the milliseconds `durationSec`, the two stall patterns and the 404 retry that the stall guard covers.
