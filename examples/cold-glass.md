# Why a Cold Glass Gets Wet

**User brief:** "The attached MP3 is my voice. Make a 30-second vertical faceless explainer about why the outside of a cold glass gets wet."

IDs below are placeholders. Lines are planned at about 2.2 words per second.

## Production card

> 🎬 **Why a Cold Glass Gets Wet** · 9:16 · ~30 s · 4 shots · your cloned voice · captions clean · no music
> **Script:** S01 "You fill a glass with ice water. Moments later, drops appear on the outside. Where from?" · S02 "The air in your kitchen looks clear, but it holds water as an invisible gas: water vapor." · S03 "When that air touches the cold glass, it cools, and some vapor turns into liquid droplets." · S04 "Wipe the glass dry and watch. While it stays cold, fresh drops keep forming."
> Producing now. Say "change S02 to …" any time before the clips finish and I'll use the new line.

## Fixed texts

- **OBJECT:** `a clear straight-sided tall drinking glass of ice water`
- **SET:** `on a dark blue kitchen counter, softly blurred kitchen background, soft side light from the left`
- **STYLE:** `Photorealistic, natural colour, sharp focus on the subject.`

## Shots

| Shot | Words | Clip | Action |
|---|---|---|---|
| S01 | 16 | 7 s | beads appear on a dry glass |
| S02 | 17 | 8 s | vapor dots drift in the air beside the glass |
| S03 | 16 | 8 s | dots touch the glass and become droplets |
| S04 | 14 | 7 s | a cloth wipes a band; new drops form |

### S01 · 7 s
- **Image:** `A clear straight-sided tall drinking glass of ice water, its outside completely dry, vertical frame, the glass in the upper two thirds, the lower quarter plain empty counter. On a dark blue kitchen counter, softly blurred kitchen background, soft side light from the left. Photorealistic, natural colour, sharp focus on the subject. No writing, logos or watermarks.`
- **Video:** `Use the supplied image as the opening frame. Locked camera. Tiny water beads slowly appear on the outside of the glass above the waterline and catch the light, while the ice shifts slightly. The shot ends with the glass lightly beaded. Quiet room tone only. No voices, no music, no on-screen text.`

### S02 · 8 s
- **Image:** `Side view of a clear straight-sided tall drinking glass of ice water, vertical frame, the glass in the right third and empty air on the left. In that empty air, a few widely spaced small glowing blue dots float like a simple science diagram of water vapor. On a dark blue kitchen counter, softly blurred kitchen background, soft side light from the left. Photorealistic, natural colour, sharp focus on the subject. No writing, logos or watermarks.`
- **Video:** `Use the supplied image as the opening frame. Slow gentle push-in toward the empty air beside the glass. The small blue dots drift slowly and independently, like invisible vapor shown as a diagram. The glass stays still. Quiet room tone only. No voices, no music, no on-screen text.`

### S03 · 8 s
- **Image:** `Close-up side view of the outside wall of a clear straight-sided tall drinking glass of ice water, vertical frame, ice visible through the glass. In the air just outside the glass wall float a few sparse small glowing blue dots like a science diagram of water vapor; the glass surface is still dry. On a dark blue kitchen counter, soft side light from the left. Photorealistic, natural colour, sharp focus on the subject. No writing, logos or watermarks.`
- **Video:** `Use the supplied image as the opening frame. Locked camera. The small blue dots drift to the cold glass wall and, where they touch it, become tiny clear water droplets on the glass. The shot ends with a few small droplets on the glass. Quiet room tone only. No voices, no music, no on-screen text.`
  *(Tested with a bigger "droplets grow" action: an unreal liquid stream appeared after 4.5 s. Keep it small; trim to the good part if needed.)*

### S04 · 7 s
- **Image:** `A clear straight-sided tall drinking glass of ice water, its outside covered in small water droplets, vertical frame, the glass centred. A folded light-grey cotton cloth held by one hand enters from the right edge and just touches the side of the glass; only the hand and cloth are visible, no face. On a dark blue kitchen counter, softly blurred kitchen background, soft side light from the left. Photorealistic, natural colour, sharp focus on the subject. No writing, logos or watermarks.`
- **Video:** `Use the supplied image as the opening frame. Locked camera. The hand wipes one band of the glass dry with the cloth, then the hand and cloth leave the frame. The camera holds on the cleared band as new tiny droplets slowly appear on it. Quiet room tone only. No voices, no music, no on-screen text.`

## Videosly request

```json
{
  "title": "Why a Cold Glass Gets Wet",
  "description": "A dry glass of ice water beads up on the outside. Follow the water from the kitchen air to the cold glass, then watch it come back after a wipe.",
  "hashtags": ["condensation", "everydayscience"],
  "aspectRatio": "9:16",
  "composition": {
    "language": "en",
    "segments": [
      {"passage": 1, "narration": "You fill a glass with ice water. Moments later, drops appear on the outside. Where from?", "images": [{"media": "ve:<S01 id>", "start": 0, "end": 7.29, "volume": 0}]},
      {"passage": 2, "narration": "The air in your kitchen looks clear, but it holds water as an invisible gas: water vapor.", "images": [{"media": "ve:<S02 id>", "start": 0, "end": 8.71, "volume": 0}]},
      {"passage": 3, "narration": "When that air touches the cold glass, it cools, and some vapor turns into liquid droplets.", "images": [{"media": "ve:<S03 id>", "start": 0, "end": 8.71, "volume": 0}]},
      {"passage": 4, "narration": "Wipe the glass dry and watch. While it stays cold, fresh drops keep forming.", "images": [{"media": "ve:<S04 id>", "start": 0, "end": 7.29, "volume": 0}]}
    ]
  },
  "look": {
    "voice": "clonevoice:<numeric voice id>",
    "captions": {"preset": "<returned clean preset id>", "position": 80},
    "music": {"track": "none"}
  },
  "idempotencyKey": "why-a-cold-glass-gets-wet-<YYYYMMDD-HHMM>-v1"
}
```

## Result (2026-12-23 test)

Assembled in Videosly from these four clips with a built-in narrator (the clips were added through the Videosly library because the test clips came from a pre-release server): 29.2 s, narration word for word, each cut on its line, captions correct with "water vapor" highlighted. That run used one shared passage, so all four shots became one scene; the request above uses one passage per shot.

## Review

Check that "invisible gas" lands on the dots, "liquid droplets" on the droplets, and the last word finishes over the wiped band; read the captions for "water vapor"; note the real duration against the 30 s target.
