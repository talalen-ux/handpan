# Air handpan

A virtual handpan you play by moving your hands in front of a webcam. It runs in the browser.

## Play

1. Open `index.html` in Chrome (download it, or serve the folder over `localhost` or `https`).
2. Click **Start camera** and allow webcam access.
3. Sweep a hand through any of the nine glowing circles to play that note. The big centre circle is the low "ding".

You can also click or tap the circles.

## Controls

- **Sound:** Handpan, Guitar, Hand drum, Kalimba, Soft pad, Bells.
- **Scale:** D Kurd, C Major, Hijaz D, Pygmy F, Celtic D.
- **Sensitivity:** lower it if notes play on their own, raise it if it misses your hands.
- **Background music:** Ambient drone (in the current key), Soft groove (with a Tempo slider), or your own audio file on loop. It has its own volume slider.

## How it works

Each video frame is compared with the one before. When enough pixels inside a circle change, that note plays. It detects movement, not hands, so a still background and good light work best. All sounds are synthesized live with the Web Audio API. There are no audio files and no dependencies.
