# Dark Psychology Clown Theatre — TikTok Pack

A two-version cinematic TikTok concept built around a tragic abandoned-theatre clown under a single overhead spotlight. Vertical 9:16, IMAX-grade, silent and emotionally heavy. The clown is the dying old self witnessed by the future self.

Raw machine-readable source: [`pack.json`](./pack.json).

---

## Core Visual DNA

| Lock | Spec |
|---|---|
| **Summary** | Tragic abandoned-theatre clown under a single overhead spotlight. Gothic, masculine, silent. Mood: ego death, discipline, private grief. |
| **Subject** | Adult male clown, slim, weathered. Cracked black-and-white face paint, smudged red mouth, vertical black eye streaks. Hollow sunken eyes. Wild dark-brown unkempt hair. Torn ruffled white neck collar. Frayed burgundy ringmaster coat with tarnished brass buttons and gold filigree. Dark trousers, scuffed leather boots. Rusted iron shepherd's hook in right hand as symbolic prop only, tip near floor. Head bowed, shoulders slack, no theatrical performance left. |
| **Environment** | Abandoned 19th-century theatre interior. Decayed wooden stage with dust and leaves. Rotted burgundy velvet curtains in vertical tatters framing both sides. Broken red-upholstered audience seats in foreground flanking a center aisle. Peeling gilded molding. No audience, no life, no modern objects. |
| **Lighting** | Single hard overhead spotlight (≈5500K) cutting a sharp circular pool around the clown. Strong volumetric beam through dust haze. Steep top-down key, near-zero fill. Frame edges collapse to near-black. |
| **Camera** | Vertical 9:16. Locked-off dread or 3–8% slow dolly. Micro tilt only. 35mm anamorphic feel, subtle vertical flare on spotlight. No handheld, no whip, no shake. |
| **Color grade** | Crushed blacks, shadows tinted teal-green, sepia midtones, dirty gold highlights, faded oxblood burgundy accents. Saturation ≈ -25. Heavy 35mm grain, subtle halation on spotlight, soft vignette. |
| **Symbolism** | Clown = old performer-self. Empty theatre = inner world after ego death. Spotlight = self-witnessing / judgment. Hook = weight of the past, dragged but never swung. Silence = the new discipline. |

---

## Text Contamination Rules

1. **Never** instruct Kling 3.0 or VEO 3 to render readable typography. AI video models hallucinate letters, kerning, and spelling, which destroys cinematic credibility.
2. **Version 1**: the hanging signboard is described as a weathered, aged, blank-or-illegible theatrical sign — a physical prop with no legible lettering. All quote copy is burned in during editing.
3. **Version 2**: zero signage, zero text, zero letters, zero symbols anywhere in the generated footage. Upper-third negative space is preserved for editor-added typography only.

**Safe workflow**: Generate clean cinematic footage in Kling/VEO → import to CapCut or Premiere → add all typography, quote lines, and CTAs as overlay text tracks with proper font, kerning, fades, and timing.

---

## Version 1 — *The Sign That Watches You*

**Theme**: Ego death through rejecting applause. The future self kills the performer.

**Caption**: Your old self wants applause. Your future self wants silence. 🎭 `#darkpsychology #egodeath #discipline #masculinity #silence`

### Voiceover (20s)

> Your old self needs them to clap. Needs the noise. Needs the proof. *(pause)* But your future self is already gone from that room. He doesn't perform. He doesn't explain. He doesn't ask. He just builds — in silence. The day the applause stopped mattering, the man started becoming.

### Editing Timeline

| Time | Visual | Camera | Overlay (in editor) | Audio | Transition |
|---|---|---|---|---|---|
| 0.0 – 1.5s | Cold open. Spotlight ignites. Aged blank signboard hangs above. Clown frozen, head bowed. | Locked-off wide, dust falling | *(none — let the visual hit)* | Sub-bass impact on light strike, distant theatre creak | Hard cut from black |
| 1.5 – 5.0s | Slow push-in toward the hanging signboard. Dust drifts through beam. | 4% dolly-in centered on sign | `YOUR OLD SELF.` | Low cello sustain, faint under-stage wind | Match cut on light |
| 5.0 – 9.0s | Camera tilts down from sign to clown's bowed head. Hook visible at side. | Slow vertical tilt-down | `WANTS APPLAUSE.` | 60bpm heartbeat, distant phantom clapping decaying into silence | 15-frame cross dissolve |
| 9.0 – 14.0s | Static on clown. Dust continues. Spotlight flickers once at 11s. | Locked-off medium, imperceptible breath | `YOUR FUTURE SELF.` | Total silence except low room tone | Hold |
| 14.0 – 18.0s | Slow pull-back revealing empty theatre, broken seats, dark void. | 8% dolly-out | `WANTS SILENCE.` | Drone swells then collapses to nothing | Fade to near-black |
| 18.0 – 20.0s | Near-black frame. Spotlight fades. | Hold | `Choose silence.` | Single low piano note, silence | End / loop |

### Kling 3.0 prompt (10s)

> 10-second vertical 9:16 cinematic shot, loopable. Abandoned gothic theatre interior. A large weathered theatrical wooden signboard hangs from the rafters above the stage — the sign is aged, dusty, paint-peeled, and intentionally illegible with no readable letters, just abstract worn marks on tarnished brass-edged wood (text will be added in post). Below the sign, a lone slim adult male clown stands center-stage under a single hard overhead spotlight, head bowed, motionless. Cracked black-and-white face paint, hollow eyes, wild dark hair, torn ruffled white collar, frayed burgundy ringmaster coat with tarnished brass buttons and gold filigree, dark trousers, scuffed boots. He holds a rusted iron shepherd's hook at his right side, tip resting on the floor, as a symbolic prop. Camera performs a slow 4% dolly-in for the first 5 seconds, then at second 5 tilts down 8 degrees from the sign to the clown's bowed head, holding locked-off for the final 4 seconds. Dust particles drift continuously through the volumetric beam. Rotted burgundy velvet curtains hang in vertical tatters framing the stage. Broken red theatre seats in the foreground. Spotlight flickers once subtly at second 8. Subject motion limited to one shallow chest breath. Deep chiaroscuro, sepia-burgundy-black color grade, dirty gold highlights, crushed teal shadows, 35mm film grain, anamorphic lens, IMAX cinematic quality, tragic gothic atmosphere, total silent dread. Loop end frame matches start frame.

### VEO 3 prompt (8s)

> 8-second vertical 9:16 IMAX-grade cinematic shot, loopable. Locked-off wide of an abandoned gothic theatre interior. A single hard overhead spotlight is already lit, revealing a large weathered theatrical signboard hanging from the rafters — the sign is aged, paint-peeled, and intentionally blank/illegible with no readable lettering (post-production will add text). Below the sign, a lone slim adult male clown stands center-stage, head bowed, motionless, cracked black-and-white face paint with smudged red mouth and dark vertical eye streaks, wild dark-brown hair, torn ruffled white collar, frayed burgundy ringmaster coat with tarnished brass buttons and gold filigree, dark trousers, scuffed leather boots, holding a rusted iron shepherd's hook at his right side as a symbolic prop. Dust particles suspended and drifting in the volumetric beam. Camera performs a slow 3% dolly-in across all 8 seconds. Rotted burgundy velvet curtains in vertical tatters frame the stage. Broken red-upholstered audience seats in the foreground. Subject barely moves — one shallow chest rise. Audio direction: deep sub-bass drone, distant phantom applause decaying into silence, faint theatre wood creak, no music drop. Deep chiaroscuro, sepia-burgundy-black color grade, dirty gold highlights, crushed teal shadows, 35mm film grain, anamorphic lens, tragic gothic theatrical silence. Loop end frame matches start frame.

### CapCut / Premiere notes

Cut on breath, not on beat. Burn quote in 4 staggered overlay segments (`YOUR OLD SELF` / `WANTS APPLAUSE` / `YOUR FUTURE SELF` / `WANTS SILENCE`) using a condensed serif (Cinzel, Trajan), wide letter-spacing, color `#C9B27A` tarnished gold, 30% soft drop shadow, 12-frame fade in / 18-frame fade out. Pin overlays inside the bounds of the visible signboard for lines 1–2, then over upper-third negative space for lines 3–4 after the tilt-down. VO mixed -8 LUFS under -16 LUFS drone. Add one 0.3% camera shake on the 11s spotlight flicker. Hold final `Choose silence.` card until last frame before fade.

### Music direction

Hans Zimmer / Max Richter / Trent Reznor minimalist territory. Sub-bass drone in C minor, sustained cello, sparse piano. 55–60 BPM. No drops, no buildup. Decay-based mix. Silence is an instrument.

### Negative prompt

`readable text, legible letters, words, typography, spelling, signage with words, watermark, logo, signature, garbled letters, text glitch, blood, gore, wound, injury, attack, chasing, lunging, slasher action, smiling clown, laughing, grinning, audience, crowd, applause visible, modern clothing, modern objects, phone, neon, bright saturated colors, low contrast, flat lighting, jump scare, cartoon, anime, extra limbs, deformed face, distorted hands, blurry, low resolution, oversaturated, HDR look, fish-eye, dutch angle, shaky cam, whip pan, fast motion`

---

## Version 2 — *The Empty House*

**Theme**: The old self dies on stage with no one watching — and that is the point.

**Caption**: He performed his whole life. Nobody came. That's when he finally became real. 🤍 `#darkpsychology #lonelinessera #masculinity #silentdiscipline #egodeath`

### Voiceover (20s)

> He waited his whole life for the applause. He painted the smile. He wore the coat. He stood in the light. *(pause)* Nobody came. And in that silence — for the first time — he heard himself. The man you become alone, in the dark, with no one watching… that's the only one that was ever real.

### Editing Timeline

| Time | Visual | Camera | Overlay (in editor) | Audio | Transition |
|---|---|---|---|---|---|
| 0.0 – 1.5s | Pure black. Spotlight slams on. Clown revealed center-stage, head bowed. | Locked-off wide, static | *(none — let the image hit)* | Hard sub-bass hit on light strike, then dead silence | Hard cut from black |
| 1.5 – 5.0s | Clown unmoving. Dust drifts. Empty negative space dominates upper frame. | Imperceptible 2% push-in | `He waited his whole life` | Low drone enters, faint wind | Soft dissolve |
| 5.0 – 9.0s | Slow vertical pan up his body — boots, hook, coat, collar — landing on bowed head. | Slow tilt-up | `for someone to clap.` | Single distant clap echo decaying. 60bpm heartbeat enters. | Hold |
| 9.0 – 13.0s | Clown slowly lifts head. Hollow eyes meet the lens for the first time. | Static, subject motion only | `Nobody came.` | Drone drops out. 2 full seconds of true silence at 10–12s. | Hold the silence |
| 13.0 – 17.0s | Camera pulls back revealing the empty theatre. Seats. Aisle. Void. | Slow 10% dolly-out | `That's when he finally heard himself.` | Low cello sustain swells | Cross fade |
| 17.0 – 20.0s | Spotlight slowly dims. He lowers head. Frame collapses to near-black. | Hold | `Become him in private.` | Single low piano note, silence | Fade to black / loop |

### Kling 3.0 prompt (10s)

> 10-second vertical 9:16 cinematic shot, loopable. Open on pitch black for 0.3 seconds, then a single hard overhead spotlight slams on revealing a lone slim adult male clown standing dead-center on the decayed wooden stage of an abandoned gothic theatre, head bowed, motionless. Cracked black-and-white face paint with smudged red mouth and dark vertical eye streaks, hollow sunken eyes, wild dark-brown hair, torn ruffled white collar, frayed burgundy ringmaster coat with tarnished brass buttons and gold filigree, dark trousers, scuffed leather boots. He holds a rusted iron shepherd's hook at his right side, tip resting on the floor, as a symbolic prop only. From seconds 1–6 the camera performs an imperceptible 3% push-in. At second 6 the clown slowly lifts his head and his hollow eyes meet the lens. From seconds 7–10 the camera slowly pulls back 8% revealing rotted burgundy velvet curtains in vertical tatters, broken red theatre seats in the foreground, and a vast empty dark void around him. Dust particles drift continuously through the volumetric beam. Spotlight is constant. The entire upper third of the frame is clean dark negative space — completely empty, no signage, no text, no letters, no symbols, no objects of any kind. Deep chiaroscuro, sepia-burgundy-black color grade, dirty gold highlights, crushed teal shadows, 35mm film grain, anamorphic cinematic lens, IMAX quality, tragic gothic silence. Loop end frame matches start frame.

### VEO 3 prompt (8s)

> 8-second vertical 9:16 IMAX-grade cinematic shot, loopable. Open on pitch black for 0.2 seconds. A single hard overhead spotlight ignites with a deep sub-bass impact, revealing a lone slim adult male clown standing dead-center on the decayed wooden stage of an abandoned gothic theatre, head bowed, motionless. Cracked black-and-white face paint with smudged red mouth and vertical black eye streaks like dried tears, hollow sunken eyes, wild dark-brown unkempt hair, torn ruffled white neck collar, frayed burgundy ringmaster coat with tarnished brass buttons and gold filigree, dark trousers, scuffed leather boots. He holds a rusted iron shepherd's hook at his right side, tip resting on the floorboards, as a symbolic prop only. Rotted burgundy velvet curtains hang in vertical tatters framing the stage. Broken red-upholstered audience seats sit in the foreground flanking a center aisle. Dust particles suspended and drifting in the volumetric beam. The entire upper third of the frame is clean dark negative space — completely empty, no signage, no text, no letters, no symbols. Camera performs a slow 3% push-in across the first 5 seconds, then at second 5 the clown slowly lifts his head and his hollow eyes meet the lens, camera holding locked-off for the remaining 3 seconds. Audio direction: deep sub-bass impact on light strike, low sustained drone, 2 seconds of dead silence after head lift, faint theatre wood creak. Deep chiaroscuro, sepia-burgundy-black color grade, dirty gold highlights, crushed teal shadows, 35mm film grain, anamorphic lens, tragic gothic silence, IMAX cinematic. Loop end frame matches start frame.

### CapCut / Premiere notes

Protect the 2-second silence at 10–12s — no music, no SFX, only dead room tone. Text overlays appear typewriter-style at 30ms per character, lowercase serif (Cormorant Garamond or EB Garamond Italic), color `#E6DDC4`, 40% drop shadow, 18-frame fade in / 24-frame fade out. All overlays pin to upper-third negative space above the clown's head. Hold final `Become him in private.` overlay until the very last frame before the fade. Audio mix: VO -10 LUFS, music -16 LUFS, ambience -22 LUFS. No music bleeding across the silence break.

### Music direction

Ólafur Arnalds / Nils Frahm / minimalist neoclassical. Single sustained cello in D minor, occasional sub-bass pulse, sparse felt piano notes. 50 BPM. Score must feel like grief, not horror. Negative space and silence are part of the composition.

### Negative prompt

`text, letters, words, typography, signage, signboard, posters, banners, symbols, watermark, logo, signature, garbled text, hallucinated text, blood, gore, wound, injury, attack, chasing, lunging, slasher action, smiling clown, laughing, grinning, audience, crowd, applause visible, modern clothing, modern objects, phone, neon, bright saturated colors, low contrast, flat lighting, jump scare, cartoon, anime, extra limbs, deformed face, distorted hands, blurry, low resolution, oversaturated, HDR look, fish-eye, dutch angle, shaky cam, whip pan, fast motion, double exposure ghost`

---

## Editor Overlay Pack

| | Version 1 | Version 2 |
|---|---|---|
| **Font** | Condensed serif (Cinzel / Trajan Pro), uppercase, wide letter-spacing | Soft serif italic (Cormorant Garamond / EB Garamond Italic), lowercase, normal spacing |
| **Color** | `#C9B27A` tarnished gold | `#E6DDC4` aged ivory |
| **Shadow** | 30% drop, 4px offset, 8px blur | 40% drop, 3px offset, 10px blur |
| **Placement** | Lines 1–2 inside signboard bounds, lines 3–4 in upper-third after tilt-down | All overlays pinned to upper-third negative space above the clown's head, centered |

**V1 overlay lines**

1. `YOUR OLD SELF.`
2. `WANTS APPLAUSE.`
3. `YOUR FUTURE SELF.`
4. `WANTS SILENCE.`
5. `Choose silence.`

**V2 overlay lines**

1. `He waited his whole life`
2. `for someone to clap.`
3. `Nobody came.`
4. `That's when he finally heard himself.`
5. `Become him in private.`

---

## Export Settings

| Setting | Value |
|---|---|
| Aspect ratio | 9:16 |
| Resolution | 1080×1920 |
| Duration | 20 seconds per version |
| Frame rate | 24fps cinematic master, export 30fps for TikTok compatibility |
| Audio mix | VO -8 to -10 LUFS · music bed -16 LUFS · ambience -22 LUFS · integrated -14 LUFS · true peak -1 dBTP |

**Posting note**: Post between 7–10pm local time. First 1.5 seconds must contain the visual hook (spotlight ignition + clown reveal). Caption goes in first comment if it exceeds the TikTok front-card limit. Pin a comment with the quote line to drive saves and shares. Reuse the same audio across both versions to seed a sound trend.
