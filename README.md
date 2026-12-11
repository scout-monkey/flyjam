# Pocket instruments

Virtual instruments you play in your browser. The main page (`index.html`) is a menu; each instrument lives in its own folder:

- `flyjam/`: FlyJam
- `hurdy-gurdy/`: a hurdy-gurdy

To add an instrument, put it in a new folder with its own `index.html`, link back to `../`, and add a card for it in the root `index.html`.

**Play it:** open the GitHub Pages link for this repository (Settings → Pages shows it), on a phone or a computer.

## FlyJam

A pocket backing band you play in your browser. Pick a chord progression, press **Play**, and jam over it on glowing pads. The pads that fit the chord playing right now light up, so every note fits.

## How to play

- Press **Play** to start the band, then tap the pads. Hold a pad and wiggle your finger side to side for vibrato.
- Tap **Verse** / **Chorus** while it plays to switch sections; tap **+** to add one.
- Change rhythm, time signature, sounds, scale, octave, echo and colour theme in the settings panel, even mid-song.
- **Swipe up** for 20 pads, **swipe down** to bring the settings back.
- On a computer: letter keys play the pads, number keys 1–6 switch sections, space starts and stops.

## Hurdy-gurdy

A virtual hurdy-gurdy, in `hurdy-gurdy/`. Drag the crank in circles to bow the strings, press keys for the melody, and crank in bursts to make the trompette buzz. Keys: A S D F G H J K L ; ' and Q W R T Y I O [, space toggles auto-crank, Shift adds a coup.

## Tips

- On iPhone, turn the silent switch off or you won't hear anything.
- Add it to your home screen (Share → Add to Home Screen, or the browser menu → Install app) to open it full screen like an app.
- Settings are saved in your own browser only. Nothing is sent anywhere.

## About

Each instrument is a single `index.html`: sounds are generated live with the Web Audio API, with no samples or tracking. Fonts load from Google Fonts.

Made with Claude, an AI model by Anthropic. Not affiliated with or endorsed by Anthropic.
