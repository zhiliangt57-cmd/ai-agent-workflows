# Prompt Brief Template — 6 Parts

A task brief I use before handing work to an AI agent (or to another model in a multi-model setup). One brief per task. If a section does not apply, write `None` — do not delete the section, so a missing section is never mistaken for a forgotten one.

---

## Template

### 1. Task

What is to be produced, in one or two sentences. Name the deliverable and its format.

> _Example: …_

### 2. Goal

Why this is being made, and what it will be used for. One short paragraph. This is what the agent should optimise for when the instructions leave a choice open.

> _Example: …_

### 3. Context

Background the agent needs and cannot guess: source material, references, prior decisions, and where to find them. Link or name each source.

> _Example: …_

### 4. Constraints

Hard limits: what must not change, what must not be included, length / format / tool limits, and anything that needs approval before it happens.

> _Example: …_

### 5. Tone

Voice, language, reading level, and length feel. Name a reference ("like a plain-language explainer, short sentences") rather than an adjective alone.

> _Example: …_

### 6. Done Criteria

How completion will be checked, in terms a human can verify. List the checks. If any check cannot be run, the agent must report that instead of claiming completion.

> _Example: …_

---

## Filled Example — A Video from a One-Sentence Topic

### 1. Task

Produce a complete video task brief (not the video itself) for a short explainer video on the topic: *"Why a city bus is harder to electrify than a family car."* Deliverable: one Markdown brief containing a shot list, one prompt per shot, a voice choice, and a delivery checklist.

### 2. Goal

The brief will be handed to a video generation tool / editor to produce the video without further questions. It succeeds if the person executing it never has to invent a shot, a line of narration, or a visual style.

### 3. Context

- Target length: about 60–90 seconds, 16:9.
- Narration is required; on-screen text alone is not enough.
- Reference style: clean documentary explainer — real-looking footage, no cartoon characters.
- No brand, product, or sponsor is being promoted.

### 4. Constraints

- Aspect ratio is locked at 16:9 for every shot and every reference image — do not mix ratios.
- Adjacent shots must share a keyframe where they cut directly into each other (match-cut), so the subject does not jump.
- Do not invent statistics. Any number used in narration must have a source named in the brief, or be removed.
- No copyrighted music; use royalty-free or generated audio only, and name the source.

### 5. Tone

Plain, factual, curious. Short narration sentences a general viewer can follow on first hearing. No hype words, no sales language.

### 6. Done Criteria

- [ ] Every shot in the shot list has: duration, visual description, prompt, and narration line.
- [ ] Total narration, read aloud, fits 60–90 seconds.
- [ ] Aspect-ratio lock and match-cut pairs are explicitly marked in the brief.
- [ ] Every statistic in the narration has a named source, or has been removed.
- [ ] A frame-verification step is included: after generation, extract frames and compare them against this brief before calling the video finished.
