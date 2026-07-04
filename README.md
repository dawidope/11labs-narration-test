# 11labs-narration-test

A small comparison of ElevenLabs narration approaches for an early-reader children's story
(narrator + three characters): single narrator vs full-cast, library voices vs designed voices
(Voice Design v3), and dialogue tags dramatized vs narrated.

`index.html` is a self-contained bilingual (EN/PL) page listing 7 audio variants with their
model, cast, and ElevenLabs voice IDs.

## Files
- `index.html` — the comparison page (EN/PL toggle + light/dark; `?lang=en` / `?lang=pl`)
- `*.mp3` — the 7 audio variants

## Run
Open `index.html` in a browser, or serve the folder statically (e.g. `python -m http.server`).
