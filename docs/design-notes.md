# Kumona design notes

A summary of the main product and interface decisions behind Kumona 1.0.1, and the places where Kumona departs from the sunshower audio design rules.

## Identity and formats

- VST3 and AU, universal (arm64 and x86_64), macOS 12.0 or later.
- The AU is an effect, so it loads on an audio track.
- Hosts see the name "Kumona" and the company "sunshower audio", all lowercase. 雲・チューナー appears only on the body.
- Latency is 0.

## Controls

- **Tuning** steps forward through ten presets and wraps at the end: Chromatic, Standard, Drop D, Half-step down, Whole-step down, DADGAD, Open G, Open D, Bass 4, Bass 5. In a preset, the screen shows the nearest string.
- **◀ and ▶** beside the tuning name step back and forward, and wrap at both ends.
- **Mute** silences the output with a 10 ms ramp, so it doesn't click. The tuner still reads the input while muted. It can be automated, so it can be mapped to a footswitch.
- **Reference pitch**, on the A440 readout: 390–490 Hz in 0.1 Hz steps, default 440. Drag vertically (0.5 Hz per point, 0.1 Hz with Shift), double-click or press Return to type (Enter commits, Esc cancels, clicking away commits), Option-click to reset to 440. The up and down arrow keys step 1 Hz, or 0.1 Hz with Shift. It can be automated.
- Nothing is ever disabled.

## The screen

- A 150 × 110 pixel screen, drawn at 2× with nearest-neighbour scaling, so every pixel stays square. No blending or gradients.
- Screen text is a pixel font with only the glyphs the screen needs. A test fails if any string the screen can show uses a character without a glyph.
- The note changes only on a confident reading. Without one, the note holds for 2 s, then the screen shows no pitch.
- The cents and Hz digits change at most 15 times a second. A new note shows at once, and so do cents crossing into or out of ±1.5 cents, so pacing never delays the lock.
- A shown digit changes only once the value is a quarter of a display step past its rounding boundary (0.025 cents, 0.0025 Hz), so a held note doesn't flicker between two values.
- With no signal the strobe is hidden, because frozen bands mean in tune.

## The strobe

- Three bands, 1×, 2× and 4×, each 6 px tall, like a hardware strobe's partials. The 1× band moves one 16 px pattern per beat (the played frequency minus the target's).
- Sharp drifts right, flat drifts left. Each band moves at most 4 px a frame, so the direction never looks reversed.
- The bands move down to ±0.1 cents and freeze only inside it, matching the 0.0 readout.
- Each band has a 1 px outline in a darker version of its own hue, so the bands meet WCAG's 3:1 for graphics (at least 3.41:1).

## The cloud

- One still frame per pose in 1.0.1: in tune (the sun behind the cloud) within 1.5 cents; light rain from 1.5 cents, medium rain from 20 and heavy rain from 35; idle after 2 s without signal.
- A pose switches back only once the cents are 0.3 past the boundary it crossed, and every pose holds for at least 300 ms, so it doesn't flicker at a boundary.
- In tune and out of tune are shown by shape as well as colour: the face, the sun or rain, and the signed cents.

## Colour

- Kumona's colours stay in BigCity's summer light family. Each value is copied from BigCity or derived from a BigCity colour.
- In 1.0.1 the screen is lilac.
- Screen ink is at least 8.8:1 on the screen. The Mute LED is a hollow ring when off and a filled red dot when on.
- Kumona has no status colours.

## Performance

- The audio thread does two things: it passes audio through (or mutes it), and while the editor is open it copies a mono mix of the input to the analysis thread through a lock-free queue. If the queue is full it drops samples rather than wait. Nothing allocates, locks or logs on it.
- The analysis thread runs only while the editor is open, so CPU stays near zero with the editor closed.
- Budgets with the editor open, measured in a host: the analysis thread under 0.8% of one core at 48 kHz and under 1.25% at 192 kHz.
- Lock targets, checked end to end on screen: the right note within ±1.5 cents in under 60 ms at E2 and above, and under 120 ms at B0.
- The body is one image drawn once; only the screen and the control whose state changed repaint.

## Accessibility and input

- VoiceOver reads each control's name and role: Tuning, Previous tuning and Next tuning as buttons, Mute as a toggle with its on/off state, and Reference pitch as a slider with its value.
- Tab order follows reading order: Tuning, Previous tuning, Next tuning, Mute, Reference pitch. One click anywhere in the window gives it keyboard focus, so Tab works from then on; Shift-Tab goes back. Focus shows a 2 px ring, but only for keyboard focus: a click on a control focuses it without the ring.
- Every click target is at least 48 × 48, except ▶ for the two longest tuning names (see K9).

## Design exceptions

Kumona follows the Practical UI rules as applied across sunshower audio. These are the places it departs from them, each with its reason.

| # | Rule | Exception and reason |
|---|---|---|
| K1 | Sentence case | Body labels are uppercase (TUNING, MUTE, KM-01), as across the sunshower audio family: a plugin and hardware convention, for short labels. Jost Semi Bold with +2 letter spacing, at least 4.5:1. |
| K2 | Left-aligned text | The header and each key label are centred. The body is symmetric around one centre line, like the hardware it references, and each label belongs to the key above it. |
| K3 | One alignment per component | On the screen the note is left-aligned and the cents and Hz are right-aligned: a two-column readout where right-aligned fixed-width numbers keep their decimal points still. |
| K4 | A 12-column grid | A fixed 987 × 517 instrument panel with one centre line. |
| K5 | One typeface, two weights | The Japanese name uses Zen Kaku Gothic New Medium, because Jost has no Japanese glyphs. It's part of the body image. |
| K7 | One primary button per screen | Tuning and Mute have equal weight: a row of identical keys, each named by its label, as on hardware. The strobe, not a button, is the hero. |
| K8 | Accessible names and values | VoiceOver reads the reference pitch as a bare number without "Hz", because JUCE doesn't let a slider's value text be overridden. |
| K9 | An 8 px screen margin; 48 × 48 targets | ◀ sits in the left margin (x 1) and ▶ one glyph space after the tuning name, so the arrows bracket it and the name keeps its place. ▶'s hit area is trimmed on its right side where it would overlap the reference pitch's: 45 × 48 for "Half-step down" and 33 × 48 for "Whole-step down", still above WCAG 2.5.8's 24 × 24. |
