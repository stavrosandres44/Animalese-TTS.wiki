# Animalese TTS - Synthesis Details

## How Synthesis Works

The synthesis system in Animalese TTS replicates the iconic Animalese speech style from *Animal Crossing: New Horizons* using a custom method that plays pre-ripped audio files.

Instead of generating speech dynamically using phonemes or AI models, this system assembles speech by playing back audio files for individual letters.

### Process Overview

1. **User Input**: The user types a sentence into the textbox.

2. **Text Parsing**: The input string is split into lowercase letters.

3. **Audio Matching**:

   * Each letter from `a` to `z` maps to a specific `.aac` file (e.g., `h.aac`).
   * These files were extracted directly from the game to ensure authenticity.

4. **Playback Engine**:

   * Each audio file is fetched and played sequentially using `AudioContext`.
   * There are fixed delays:

     * `DELAY_MS` between letters (default 125ms).
     * `WORD_DELAY_MS` between words (default 55ms).

5. **Commands Support**:

   * The system detects in-line commands like `[angry]`, triggering a specific sound (`angry.mp3`) when encountered.
   * This sound is played *after* the word before the command finishes.

6. **Pitch Control**:

   * Pitch and pitch variation are configurable by the user via sliders.
   * The pitch is applied using `detune` in semitones.
   * Variation adds a randomized natural feel by altering the playback rate per letter.

### Voice Personalities

Each voice (Sweet, Peppy, Big Sister, Snooty) uses a different folder of ripped audio files to simulate the personality from the game:

```
animalese/female/voice_1/   --> Sweet
animalese/female/voice_2/   --> Peppy
animalese/female/voice_3/   --> Big Sister
animalese/female/voice_4/   --> Snooty
```

These folders affect tone, rhythm, and accent of the Animalese speech.

### Authenticity

Unlike many recreations that attempt to mimic Animalese through synthesis or pitch-bending, this project uses **real audio data** extracted from the game for 100% authentic voice output.

### Limitations

* It does not support punctuation handling or tone inflection.
* Since it plays one letter at a time, sentence intonation is linear and not semantic.
* It runs entirely client-side, so browser restrictions (like CORS) may affect local use.

---

This synthesis engine powers the demo at: [https://stavrosandres44.github.io/Animalese-TTS/](https://stavrosandres44.github.io/Animalese-TTS/)

Free to use. Unlimited. No character limits.
