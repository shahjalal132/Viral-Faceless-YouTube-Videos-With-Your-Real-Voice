# Why Does Bread Rise?

**User brief:** "My voice is attached. Explain why bread dough rises. 30 seconds, landscape."

Run on 2026-12-23: the four clips below were made in VideoExpress 4.0 (pre-release) and assembled in Videosly. Result: 29.4 s, 16:9, four scenes, narration word for word, each cut on its line, the same bowl in shots 1–3.

## Production card

> 🎬 **Why Does Bread Rise?** · 16:9 · ~30 s · 4 shots · your cloned voice · captions clean · no music
> **Script:** S01 "Mix flour, water and a spoon of yeast. An hour later, the dough has doubled. Why?" · S02 "Yeast is alive. These tiny fungi wake up in the warm dough and start eating its sugars." · S03 "As they feed, they breathe out carbon dioxide, and the stretchy dough traps every bubble." · S04 "In the oven the bubbles swell once more, then set, leaving soft holes in every slice."

## Fixed texts

- **OBJECT:** `a round pale ceramic mixing bowl` holding `pale bread dough` (S04: `a golden-brown round crusty bread loaf`)
- **SET:** `On a light wooden kitchen table, softly blurred warm kitchen background, soft morning light from a window on the left.`
- **STYLE:** `Photorealistic, natural colour, sharp focus on the subject.`

## Shots

| Shot | Clip asked → real | Image prompt (start) | Video prompt (action) | Result |
|---|---|---|---|---|
| S01 | 7 → 7.29 s | A round pale ceramic mixing bowl holding a small ball of smooth pale bread dough, wide frame, the bowl left of centre… A small spoon of yeast granules rests beside the bowl. | Locked camera, time-lapse. The ball of dough slowly swells and rises until it nearly fills the bowl. | usable: clear rise |
| S02 | 8 → 8.71 s | Extreme close-up of the smooth surface of pale bread dough inside a round pale ceramic mixing bowl… soft glowing pale-gold dots like a simple science diagram of living yeast cells. | Slow gentle push-in. The glowing dots slowly wake up, multiply and drift down into the dough. | usable |
| S03 | 8 → 8.71 s | Close-up side view of a round pale ceramic mixing bowl filled with risen pale bread dough… several small round air bubbles just under its thin skin. | Locked camera. The small air bubbles slowly swell and the stretchy dough gently rises a little higher. | usable; the motion is subtle |
| S04 | 7 → 7.29 s | A golden-brown round crusty bread loaf cut in half on a light wooden board… the round pale ceramic mixing bowl empty in the soft background. | Slow gentle push-in toward the cut face of the loaf. A thin wisp of steam rises. | usable; steam barely visible |

Every image prompt ends `No writing, logos or watermarks.` and every video prompt ends `Quiet room tone only. No voices, no music, no on-screen text.`

## Videosly segments

One passage per shot, `end` = real length:

```json
[
  {"passage": 1, "narration": "Mix flour, water and a spoon of yeast. An hour later, the dough has doubled. Why?", "images": [{"media": "ve:<S01 id>", "start": 0, "end": 7.29, "volume": 0}]},
  {"passage": 2, "narration": "Yeast is alive. These tiny fungi wake up in the warm dough and start eating its sugars.", "images": [{"media": "ve:<S02 id>", "start": 0, "end": 8.71, "volume": 0}], "highlights": ["alive"]},
  {"passage": 3, "narration": "As they feed, they breathe out carbon dioxide, and the stretchy dough traps every bubble.", "images": [{"media": "ve:<S03 id>", "start": 0, "end": 8.71, "volume": 0}], "highlights": ["carbon dioxide"]},
  {"passage": 4, "narration": "In the oven the bubbles swell once more, then set, leaving soft holes in every slice.", "images": [{"media": "ve:<S04 id>", "start": 0, "end": 7.29, "volume": 0}]}
]
```
