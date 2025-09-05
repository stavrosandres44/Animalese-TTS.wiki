# Voice Personalities in Animalese TTS

## Overview

Animalese TTS replicates the unique vocal styles of Animal Crossing villagers by assigning different voice types to match various in-game personalities. Each personality in Animal Crossing: New Horizons has a unique speech style defined by its pitch, tempo, and cadence. This section explains how these voices work and how you can switch between them.

## Available Voices

Currently, the following personalities are available:

* **Sweet**: Medium-pitched and cheerful.
* **Peppy**: Fast, excited, and bubbly.
* **Big Sister**: Medium-deep cheerful voice.
* **Snooty**: Calm and sophisticated.

Each voice is stored in a directory like:

```
animalese/female/voice_1/
animalese/female/voice_2/
...
```

These folders contain individual `.aac` audio files for each letter from A to Z.

## How Voice Switching Works

The UI includes a voice dropdown menu. When a user selects a new voice:

1. The JavaScript dynamically changes the `AUDIO_PATH` variable.
2. All subsequent letters are loaded from the new path.
3. The user immediately hears the change upon pressing "Say!".

```js
const selectedVoice = this.dataset.voice;
AUDIO_PATH = `animalese/female/${selectedVoice}/`;
```

This allows for real-time personality switching without reloading the page.

## Personality Styles in Animal Crossing

In Animal Crossing: New Horizons, each villager's personality has a defined vocal trait:

* **Sweet** (Normal): Gentle, calm delivery with steady pitch.
* **Peppy**: Higher-pitched and noticeably faster, mimicking excitable behavior.
* **Big Sister** (Uchi): Medium-deep and cheerful, with a relaxed yet confident rhythm.
* **Snooty**: Deliberate pacing, elegant, with a more mellow and refined tone.

These voice styles were faithfully replicated by adjusting the pitch and playback speed of the original voice samples.

## Pitch & Variation Controls

Animalese TTS adds two sliders to let users fine-tune voice output:

* **Pitch**: Controls the base tone (high or low).
* **Pitch Variation**: Adds subtle fluctuations to prevent robotic-sounding playback.

For example:

* A Peppy voice might use high pitch and low variation.
* A Big Sister voice could use medium-deep pitch and moderate variation.

These allow you to tweak voices beyond the default style of each personality.

## Authenticity

All voice samples are ripped directly from **Animal Crossing: New Horizons**, ensuring 100% authenticity. Unlike remakes or approximations, this project uses the real Animalese phonemes extracted from the game, providing unmatched fidelity.

---

Want to try it out? Visit the [[Live Demo](https://stavrosandres44.github.io/Animalese-TTS/)](https://stavrosandres44.github.io/Animalese-TTS/).