# Air handpan

A virtual handpan you play by moving your hands in front of a webcam. It runs in the browser.

## Play

1. Open `index.html` in Chrome (download it, or serve the folder over `localhost` or `https`).
2. Click **Start camera** and allow webcam access.
3. Touch a circle with an index fingertip to play that note. Flick down inside it, like tapping a drum, to play it again. The big centre circle is the low "ding". Only your index fingertips count, so your palm can pass over other circles without playing them.

You can also click or tap the circles.

## Controls

- **Sound:** Handpan, Guitar, Hand drum, Kalimba, Soft pad, Bells.
- **Scale:** D Kurd, C Major, Hijaz D, Pygmy F, Celtic D.
- **Play with:** *Index fingertip* (default) tracks both hands' index fingertips. *Any movement* plays whenever something moves inside a circle.
- **Sensitivity:** in fingertip mode, higher makes the hit areas a little bigger and the tap flick lighter. In movement mode, it sets how much movement counts.
- **Background music:** Ambient drone (in the current key), Soft groove (with a Tempo slider), or your own audio file on loop. It has its own volume slider.

## Drop lab

Switch to **Drop lab** at the top (or open `#drop-lab`) to build a DJ drop with your hands. Floating pads sit over the camera:

- **Pink pads (KICK, CLAP, HATS, PERC) and blue pads (BASS, LEAD, CHORDS, VOX):** reach in to bring that loop in on the next bar, and reach in again to take it out. A dashed outline means it's waiting for the bar.
- **BUILD:** two bars of rising noise, an opening filter and a speeding snare roll, then it drops into every loop.
- **DROP:** slams everything in on the next bar, with an impact.
- **STOP:** everything out, with a fall.
- **IMPACT, HORN, RISER:** one-shots.
- **FILTER strip (right edge):** hold your fingertip in it and move up and down to sweep the filter. It springs open when you leave.
- **VOX:** chops your last autotuned line into a rhythm. Sing a line with the autotune mic first.

Everything plays in the key of the scale you've picked, at the **Tempo** you set. Loop and control pads need your fingertip to rest for a moment, so sweeping across them on the way to another pad doesn't toggle them.

## Autotune your voice

Click **Autotune mic**, allow the microphone, and sing a line. When you pause, the page plays your line back, tuned to the scale you've picked. Set **Hear it** to *Live, while singing* to hear yourself as you sing instead.

**Vocal style** picks a production recipe. These copy the sound of the style, not anyone's actual voice.

| Style | What it does |
|---|---|
| Hard tune (T-Pain style) | Instant snap to the note: the robotic effect |
| Moody R&B (Drake style) | Softer tuning, dark tone, doubled vocal, long echo and big reverb |
| Melodic rap (Lil Wayne / Future style) | Near-hard tuning, gritty saturation, quick echo, quiet octave below |
| Stacked harmonies (Bon Iver style) | Third and fifth above plus an octave below, all in key |
| Pop polish | Gentle tuning with a light double |
| Gospel octaves | Octave above and below |
| Deep voice / Chipmunk | Shifts you down or up |
| Old telephone | Narrow, crunchy phone sound |
| Clean | Tuning only |

**Retune** fine-tunes how hard the correction snaps. The readout shows the note you're singing, how far off it is in cents, and the note it's corrected to.

Use headphones in live mode, or the speakers will feed back into the mic.

## How it works

Fingertip mode runs Google's MediaPipe Hand Landmarker in the browser and follows landmark 8, the index fingertip, of up to two hands. Fingertip positions are smoothed with a One Euro filter. A note plays when a fingertip enters its circle (louder the faster it arrives) or flicks down inside it. The model and library are bundled in `mp/`, so nothing is fetched from other servers. Hand tracking needs the page served over https or localhost; opened as a plain file, it falls back to *Any movement* mode.

Autotune detects your pitch with the YIN algorithm, picks the nearest note in the current scale, and shifts up to four voices (lead plus harmonies at scale steps or octaves) with delay-line pitch shifters in an AudioWorklet. Echo, reverb, filters and saturation come after that.

All instrument sounds are synthesized live with the Web Audio API, with no audio files.

`mp/` contains MediaPipe Tasks Vision 0.10.21 and its hand landmarker model, © Google, under the Apache License 2.0.
