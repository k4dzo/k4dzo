# @kadzosec — Story-explainer Shorts: style prompt (v3)

Fill in [TOPIC] and use for every video from Day 1 (redo) onward.

Make a vertical animated explainer Reel (1080x1920, 30 fps, 60-75 s) about: [TOPIC]. Format: two recurring stickman characters in a cafe talking, with cut-away "insert" illustrations that visualise each fact. Dialogue in English. Total narration about 150-190 words.

## CHARACTERS
- Flat-colour 2D cartoon stickmen, drawn in code (canvas), no neon, no glow.
- Big round head (peach skin #fde6cc), thick black outline (#1a1a2e, 8-10 px), dot eyes with white sclera, expressive eyebrows (curious, worried, smug, shock, determined, happy), simple mouth that flaps while speaking, blink every 3 s.
- Tall rounded blob body in one flat colour with black outline; thin black bendy arms (10 px) ending in small dot hands; arms gesture while speaking, special poses (chin, shock, key).
- Cast: SAM, the curious viewer stand-in, blue shirt (#2b5fd9), white collar, tuft of hair. KADZO, the expert, green hoodie (#12805a) with drawstrings, cap, green glasses, small beard, title tag "ETHICAL HACKER".
- Small rounded name tags above heads; the speaker's tag is filled.
- Idle motion always on: breathing bob, sway, steam from mugs.

## ENVIRONMENT
- Warm cafe: orange wall gradient (#f2a85e to #d4743c) with faint vertical planks, brown wainscot panel, window with moving clouds, poster with a coin, hanging lamps with warm glow, shelf with coloured jars, wooden counter in front (#8a4b2a, light top edge), two white mugs.
- Light vignette only (warm brown, about 28%).

## INSERT SCENES (infographic cut-aways)
- Each fact gets its own full-screen illustration with its own saturated gradient background (blue, purple, magenta, ice blue, green, orange) and slowly rotating white sunburst rays at 7% opacity.
- Objects: thick black outlines, flat fills, dark navy cards (#12183a) for text, coins, phones, receipts, locks, buttons, code windows, bridges.
- Animated with simple motion: coins flying, typing text, counters counting up, stamps slamming, buttons pressed.
- A small rounded chip label at the top ("MAY 2019", "THE PROOF") and, if needed, one at the bottom.

## CAMERA AND EDITING
- Shots 2-4.5 s maximum; never the same angle twice in a row. Alternate: wide, two-shot, close-up on Sam, close-up on Kadzo, insert.
- Camera always creeping (slow push-in 7%) plus a hard "punch-in" jump of 6-7% every 1.5-2 s to feel like a cut.
- Occasional roll (2-4 degrees), screen shake and a white flash on key beats.
- Open with a cold-open title over a dark band: "A TRUE STORY / $600M+ / STOLEN." in red with a thick dark outline, fading out after about 3 s.
- Closing shot: wide cafe, both smiling, yellow pill button with "Comment "SAFE" for the full guide".

## CAPTIONS
- Word-by-word, centred at about 80% of the height (y = 1560). One to three words at a time, switched on the exact word timings from the voice API.
- Font: very heavy rounded sans (Nunito 900), 124 px (auto-shrink to fit 940 px), white fill, thick near-black outline (17% of the size), a small pop-in scale (1.16 to 1) on every new chunk.
- Emphasis words (numbers, money, key terms) in yellow #ffe14d.
- Break a chunk at punctuation.

## VOICE AND SOUND
- ElevenLabs eleven_v4, one voice per character (Sam: Jack John, Kadzo: Jarnathan), a 1.12x tempo, 0.2 s gaps, equalised loudness.
- Music: lo-fi minor loop (Am-F-C-G, 92 bpm), about 10 dB under the voice, stops dead on the twist line and leaves a low drone.
- SFX at about 50% (tings on reveals, thunks on cuts, a whoosh on transitions). The final mix is -14 LUFS, true peak under -1 dB.

## STORY STRUCTURE
1. Hook in the first 3 s (a shocking number and a question from Sam).
2. Plain-language explanation in short exchanges, Sam asking the questions the viewer has.
3. Each fact is visualised in an insert; never more than two sentences without a visual change.
4. A twist or lesson line near the end ("Attackers rarely break the lock. They fake the key.").
5. A call to action with a comment keyword.

## TECHNICAL
- Deterministic renderFrame(f) on an HTML canvas, Chromium over CDP to MJPEG pipe, ffmpeg libx264 crf 18, yuv420p, AAC 192k.
- QA: freezedetect and blackdetect must find nothing; check a contact sheet before delivery.

## Project rules (added by Claude)
- Instagram handle: @kadzosec. Voices: Kadzo = Jarnathan (c6SfcYrb2t09NHXiT80T), Sam = Jack John (7EzWGsX10sAS4c9m9cPf).
- Only verified, safe, practical facts; no scare tactics. Any "true story" claim (figures, dates) must be checked against a source before it goes on screen; otherwise label it fictional.
- Never ask for or use account passwords; user posts manually unless an approved official connector exists.
