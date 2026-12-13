# Air handpan

A virtual handpan you play by moving your hands in front of a webcam. It runs in the browser.

## Play

1. Open `index.html` in Chrome (download it, or serve the folder over `localhost` or `https`).
2. Click **Start camera** and allow webcam access.
3. Touch a circle with an index fingertip to play that note. Move out and back in to play it again. The big centre circle is the low "ding". Only your index fingertips count, so your palm can pass over other circles without playing them.

You can also click or tap the circles.

## Controls

- **Sound:** Handpan, Guitar, Hand drum, Kalimba, Soft pad, Bells.
- **Scale:** D Kurd, C Major, Hijaz D, Pygmy F, Celtic D.
- **Play with:** *Index fingertip* (default) tracks both hands' index fingertips. *Any movement* plays whenever something moves inside a circle, with a **Sensitivity** slider.
- **Background music:** Ambient drone (in the current key), Soft groove (with a Tempo slider), or your own audio file on loop. It has its own volume slider.

## Autotune your voice

Click **Autotune mic** and allow the microphone, then sing. Your voice comes out snapped to the nearest note of the scale you've picked, so it always fits the handpan and the backing music.

- **Retune:** all the way to *T-Pain* snaps instantly, for the hard, robotic effect. Slide toward *Natural* for gentler, slower correction.
- **Voice volume:** how loud your tuned voice plays.
- The readout shows the note you're singing, how far off it is in cents, and the note it's being corrected to.

Use headphones, or the speakers will feed back into the mic.

## How it works

Fingertip mode runs Google's MediaPipe Hand Landmarker in the browser and follows landmark 8, the index fingertip, of up to two hands. A note plays when a fingertip enters its circle, louder the faster it arrives. The model and library are bundled in `mp/`, so nothing is fetched from other servers. Hand tracking needs the page served over https or localhost; opened as a plain file, it falls back to *Any movement* mode.

Autotune detects your pitch with the YIN algorithm, picks the nearest note in the current scale, and shifts your voice there with a delay-line pitch shifter, all in an AudioWorklet.

All instrument sounds are synthesized live with the Web Audio API, with no audio files.

`mp/` contains MediaPipe Tasks Vision 0.10.21 and its hand landmarker model, © Google, under the Apache License 2.0.
