# The prompt formula

Every prompt in this repository follows the same six-slot skeleton:

```text
genre, tempo, instruments, texture, mood, vocal
```

A good prompt is a comma-separated list of 8 to 14 short items. It reads like a note to a session musician, not a paragraph.

## The six slots

### 1. Genre: anchor the style

The first item sets the model's direction. Use the most specific name you know: `chillhop` lands better than `chill music`, `bossa nova` better than `latin jazz`.

Good anchors: `lo-fi hip hop`, `synthwave`, `deep house`, `boom bap`, `dream pop`, `neo soul`, `bossa nova`, `drum and bass`, `orchestral trailer`.

### 2. Tempo: set the pace

A number with `bpm` is enough: `82 bpm`. The [BPM cheat sheet](bpm-cheatsheet.md) lists typical ranges per style. Nudge it by 5 to 10 either way to change the feel before changing anything else.

### 3. Instruments: 2 to 4 concrete sounds

Name real instruments, and add an adjective when it matters: `dusty rhodes piano`, `muted jazz drums`, `warm sub bass`, `nylon guitar`, `brushed snare`. Three well-chosen instruments beat ten vague ones.

### 4. Texture: the room and the scene

This is the slot most people forget, and it is what makes a track feel like a place: `vinyl crackle`, `tape hiss`, `rain on window`, `distant thunder`, `espresso machine ambience`, `distant city hum`, `birdsong texture`.

### 5. Mood: one or two words

`calm focused mood`, `smoky intimate`, `hopeful and spacious`, `tense and unsettling`. Two words are plenty; the mood slot steers performance more than arrangement.

### 6. Vocal: be explicit

- `no vocal` for instrumental. If you leave this out, you may get vocals and lyrics you did not ask for.
- Otherwise describe the voice: `breathy female vocal`, `warm male vocal`, `smooth female vocal`, `group vocals`, `choir harmonies`.

## Worked example

Start from the skeleton:

```text
lo-fi hip hop, 82 bpm, dusty rhodes piano, vinyl crackle, muted jazz drums, warm sub bass, rain on window, calm focused mood, no vocal
```

Now change one slot at a time:

| Change | Prompt |
|---|---|
| Scene | `... rain on window ...` becomes `... coffee shop ambience ...` |
| Tempo | `82 bpm` becomes `74 bpm` (sleepier) |
| Instrument | `dusty rhodes piano` becomes `jazzy guitar chords` |
| Mood | `calm focused mood` becomes `gentle nostalgic mood` |
| Vocal | `no vocal` becomes `soft female vocal` |

Each change produces a recognisably different track while keeping the rest of the recipe stable. That is the fastest way to explore a style.

## Common mistakes

- **Too many genres.** `lo-fi jazz trap orchestral pop` pulls in five directions and sounds like none of them. Pick one anchor.
- **Vague adjectives.** `beautiful amazing song` tells the model nothing. Replace with concrete words: `warm`, `spacious`, `dusty`, `driving`.
- **Contradictions.** `fast 60 bpm`, `aggressive calm`, `loud quiet`. Pick a side.
- **Artist names.** Most generators cannot reliably reproduce a named artist, and some tools block the request. Describe the sound instead: `warm analog synths, gated snare, 1980s` instead of a band name.
- **Forgetting the vocal slot.** You wanted an instrumental bed and got a singer.
- **An essay.** Long sentences dilute the list. Keep it to 8 to 14 comma-separated items.

## Word bank

**Instruments:** rhodes piano, grand piano, upright bass, sub bass, filtered bass, acoustic guitar, nylon guitar, slide guitar, jangling guitar, muted jazz drums, brushed snare, boom bap drums, 808 bass, analog pads, synth arpeggio, string pad, brass hits, saxophone, muted trumpet, harmonica, banjo, fiddle, cello, harp, glockenspiel, sleigh bells, timpani, taiko drums, congas, shaker, hand claps, 8-bit square waves

**Texture and scene:** vinyl crackle, tape hiss, rain on window, distant thunder, espresso machine ambience, birdsong texture, distant city hum, gentle conversation ambience, neon night highway, forest birds, gentle stream, rolling tide, snowy evening

**Mood:** calm, focused, introspective, nostalgic, smoky, intimate, hopeful, spacious, bittersweet, tense, unsettling, triumphant, euphoric, driving, laid-back, dreamy, cozy, energetic, elegant, raw

**Vocal:** no vocal, breathy female vocal, warm male vocal, smooth female vocal, confident female vocal, soulful male vocal, group vocals, choir harmonies, close-mic vocals
