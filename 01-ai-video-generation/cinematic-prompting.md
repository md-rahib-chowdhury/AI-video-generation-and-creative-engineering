# Cinematic Prompting

## Prompt structure

A useful video prompt usually specifies:

- **Subject:** The main person, object, or scene.
- **Action:** One primary action.
- **Setting:** Location and background.
- **Composition:** Wide, medium, close-up, centered, off-center, foreground/background.
- **Camera:** Locked, dolly, tracking, pan, tilt, orbit, or handheld.
- **Lighting:** Direction, softness, contrast, practical sources.
- **Look:** Color palette, texture, realism, genre, production design.
- **Continuity constraints:** Details that must remain stable.
- **Exclusions:** Unwanted text, objects, distortions, or scene changes.

## Make prompts controllable

Prefer concrete visual language over strings of vague adjectives. “Slow camera push-in toward the object” is more actionable than “make it epic and cinematic.”

Use one main action per shot. Split a complex sequence into separate shots and assemble them in editing.

## Prompt iteration method

1. Generate a baseline.
2. Identify the largest visible problem.
3. Change only the prompt element related to that problem.
4. Generate again.
5. Compare the results.
6. Keep a record of the best prompt and settings.

## Common prompt problems

| Problem | Improvement |
|---|---|
| Too many actions | Split into separate shots |
| Subject changes shape | Add reference and explicit preservation constraints |
| Camera feels random | Specify one camera movement |
| Generic visual style | Describe lighting, composition, materials, and color |
| Unwanted text | Request no generated text; add typography in editing |
| Weak ending | Design a dedicated closing shot |
