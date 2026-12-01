# Kumona

Kumona (雲・チューナー, model KM-01) is a strobe tuner plugin for macOS by sunshower audio.
A pixel cloud lives on its screen and reacts to how in tune you are: sun when you're in tune, rain the further off you are.

Version 1.0.0 · VST3 and AU · Apple silicon and Intel · macOS 12 or later

Get it on Gumroad: https://sunshoweraudio.gumroad.com/l/kumona

<img src="images/in-tune.png" width="640" alt="Kumona in tune: the screen shows E2, 0.0 cents and 82.41 Hz above three still strobe bands, and the cloud smiles with the sun behind it">

28 cents sharp: the strobe bands drift right and the cloud rains.

<img src="images/off-tune.png" width="640" alt="Kumona 28 cents sharp: the screen shows E2, +28.0 cents and 83.75 Hz, and the cloud is grey, frowning and raining">

Muted: the LED beside MUTE is lit. Kumona keeps tuning while the output is silent.

<img src="images/muted.png" width="640" alt="Kumona muted with no input: the screen shows Chromatic, A440.0 and dashes in place of a note, the idle cloud, and a red LED beside MUTE">

## How it's built

- Native C++20 with JUCE 8 and CMake. No web view.
- The pitch detector runs in four stages: an input gate at −50 dBFS, decimation to 11,025 Hz, MPM (an FFT-based normalized square difference function with parabolic interpolation) on a 30 ms and an 80 ms window, and phase tracking of the fundamental for the fine cents. Tests check that settled readings on generated sine and sawtooth tones from 30 Hz to 2 kHz, at 44.1, 48 and 96 kHz, are within ±0.1 cents.
- The strobe is driven by the measured beat frequency: the played frequency minus the target's. The 1× band moves one 16 px pattern per beat, and the 2× and 4× bands move twice and four times as fast. Sharp drifts right and flat drifts left. The bands freeze only within ±0.1 cents.
- The screen redraws only when a pixel would change. Each screen element reports when its next pixel change is due; the editor redraws then, at most 60 times a second, and does nothing while nothing is due.
- The audio thread only passes audio through (or ramps it to silence over 10 ms for Mute) and, while the editor is open, copies the input to the analysis thread. Nothing allocates, locks or logs on it. Latency is 0.

## CPU

Measured on 2026-12-01 with the 1.0.0 code, on an M4 Max, inside a test host playing a held E2 sawtooth, 128-sample buffer, 20 s per run. Each figure is a share of one core.

| Setting | Analysis thread | Audio thread |
|---|---|---|
| 48 kHz, editor open, in tune | 0.60% | 0.15% |
| 48 kHz, editor open, 28 cents sharp | 0.57% | 0.15% |
| 192 kHz, editor open, in tune | 0.79% | 0.35% |
| 192 kHz, editor open, 28 cents sharp | 0.84% | 0.36% |
| 48 kHz, editor closed | 0.00% | 0.13% |
| 192 kHz, editor closed | 0.00% | 0.29% |

The analysis thread runs only while the editor is open.

## Validation

- pluginval at strictness level 10 passes on the VST3 and the AU.
- auval passes.
- The installer is signed with a Developer ID and notarized by Apple.

## Accessibility

- VoiceOver names: Tuning and Mute (the printed key labels), Previous tuning and Next tuning (the arrows beside the tuning name), and Reference pitch (the A440 readout, a slider with its value). Mute also reports whether it's on.
- Tab order: Tuning, Previous tuning, Next tuning, Mute, Reference pitch.
- When Tab starts working: Tab moves between the controls only once one of them has keyboard focus, and a click doesn't give a control focus. In 1.0.0 the way in is to double-click the A440 readout, then press Return or Esc to leave text entry; from there, Tab moves through the controls. Pressing Space or Return on a focused key presses it.

More: [design notes](docs/design-notes.md).
