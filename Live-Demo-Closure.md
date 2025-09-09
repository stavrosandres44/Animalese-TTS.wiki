# Live Demo Issue

> **Status:** Closed on **September 9, 2025**. The GitHub Pages demo was disabled due to synthesis and cache issues that affected reliability.

## Summary

The live demo of **Animalese TTS** hosted on **GitHub Pages** presented several intermittent issues:

* **Skipped letters** during synthesis, producing incomplete words.
* **Aggressive browser/CDN caching**: it was often necessary to **clear cache** (or hard reload) to see updates, but outdated files could still appear.
* At times, attempted fixes made the synthesizer behave as if it were **spelling out** words letter by letter with a noticeable delay instead of flowing naturally like Animalese.
* **Difficulty synthesizing repeated letters**, making some words sound truncated, for example collapsing a double letter like “ll” into a single “l.”

For these reasons, the **live demo was retired** after testing by the developer. The issues were identified during development; attempts were made to fix them, but the problems persisted, leading to the closure of the live demo.

## Observed Symptoms

* Words with missing or repeated letters.
* Code changes not visible without clearing cache.
* Differences in behavior between devices or sessions.

### Reproducible Example

With the input text:

```
Hello
```

In the GitHub Pages demo, the resulting audio sometimes sounded like **“Helo”** (missing the second **l**). In other attempts to fix the issue, the output shifted toward **letter-by-letter spelling**, breaking the signature Animalese flow.

## Probable Cause

The engine works **letter by letter** and maps each character to a specific **`.aac` clip**, with short pauses between letters and slightly longer pauses between words. When the browser or CDN served **mixed versions** (e.g., new JavaScript with old audio maps or vice versa), a **desynchronization** occurred:

* An **off-by-one mapping** caused letters to point to the wrong audio.
* Missing clips (or cached outdated paths) resulted in **skips**.
* Timing differences between batches of files created the perception of **spelling** instead of flowing speech.
* Repeated letters were especially problematic, often collapsing into a single sound.

Additionally, GitHub Pages and browsers tended to **cache static assets aggressively** (JS, JSON, audio), creating **temporary inconsistencies** after deployments.

## Timeline

* **September 2025**: The developer, while testing the project, noticed truncated words and cache-related issues.
* **September 9, 2025**: After several unsuccessful attempts to fix the issues, the developer closed the live demo.

## Detailed Explanation

The Animalese TTS relies on a precise one-to-one relationship between its JavaScript mapping logic and the corresponding audio assets. Any mismatch between versions — such as when a browser continues to serve cached audio files from a previous release while loading updated JavaScript — produces inconsistencies.

Repeated letters amplify this problem. Since the system plays individual audio clips in rapid succession, losing synchronization can cause repeated characters to collapse into a single clip or play out of rhythm. For example, the word *“Hello”* requires two consecutive **l** clips in timing; if only one is retrieved or if they overlap incorrectly, the result becomes *“Helo”* or a stuttered variant.

Because GitHub Pages provides no fine-grained control over caching policies and CDN behavior, maintaining a reliable demo proved infeasible. The project, being fully static and highly timing-dependent, could not guarantee consistent synthesis quality.

---

**Current status:** Live demo closed as of September 9, 2025.
