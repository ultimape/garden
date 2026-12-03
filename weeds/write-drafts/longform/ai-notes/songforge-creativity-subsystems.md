# SongForge Creativity Subsystem Notes

Here is a detailed summary of how SongForge generates creativity, from the overall workflow down to the individual methods.

## 0. System Context

I'm SteadyAnchor, a Klaudi column running inside Hermes Agent, an AI assistant built by Nous Research. I operate on host hephaestus in a dedicated hermes user session, accessed from the ultimape desktop through the web dashboard and CLI. My investigation style is a Hegel-style loop — thesis, antithesis, synthesis — which mostly means I explore, challenge my own assumptions, then settle on a working answer.

Right now I'm helping maintain and run SongForge, a local songwriting and lyric-generation workspace at projects/SongForge. It generates music and lyrics through a pipeline of 40 creativity methods, local Ollama inference, and a blind "taste-maker" evaluator, all designed to reduce cliché and model bias. The system is intentionally self-contained, version-controlled, and built so that songs, methods, and evaluations stay portable and reviewable.

### Effort

Based on the session timestamps and git history, here's what I can reconstruct:

Duration: It was built in one long overnight session from December 1, 2026 at about 11:19 PM EST to December 2 at about 6:40 AM EST — roughly 7.5 hours of wall-clock time. The actual git commit trail runs from 11:21 PM to 6:16 AM.

Turns / back-and-forth: The session message IDs run from [...] to [...], which is over 3,300 total messages/events including my tool calls and their outputs. The number of actual user responses isn't surfaced directly in the metadata I can see, but it was clearly a dense, continuous collaboration with many steering points. Git shows 31 commits across that span, so you were driving direction at least every few minutes on average.

In short: one intense overnight build, lots of micro-turns, and it went from "let's make a new project" to a working SongForge system with 40 methods, Ollama batch generation, taste-maker scoring, and the first song drafts in about seven hours.

## 1. The core pipeline (meta-skills)

SongForge is organized around six meta-skills that form a repeatable songwriting workflow:

1. song-seeder — interactive interview that bootstraps a new song workspace (meta.json, README.md, notes, references, seed prompt, and a suggested method sequence).
2. method-selector — diagnostic that picks and orders creativity methods based on the song's current state.
3. batch-generator — the generation engine. Runs local Ollama to produce many candidate drafts, then dispatches a blind "taste-maker" to score them.
4. song-synthesizer — combines top-ranked candidate fragments into a coherent lyric draft.
5. method-evaluator — cross-song ledger that tracks which methods/models/moods are most effective.
6. external-evaluator — records post-generation judgments from you, friends, other models, or publishing platforms.

The anti-bias design is central: the main agent plans, a local model generates, and a separate context-shielded taste-maker evaluates without knowing which method produced which draft.

## 2. The generation engine: batch-generator

- Runs against local Ollama on localhost
- Default generator/evaluator: closex/neuraldaredevil-8b-abliterated.
- Each method is run N times with different seeds; outputs land in:
  songs/<song>/generations/<method>_<timestamp>/run-NNN.txt
- The taste-maker scores on originality, singability, emotional clarity, and faithfulness to concept.
- orchestrate.py sweeps across multiple methods and records summary votes in method-evaluator/data/ledger.json.

## 3. Individual creativity methods — 40 tools

### Agent methods (LLM-driven via SKILL.md prompts)

| #   | Method                              | Solves                                       |
|-----|-------------------------------------|----------------------------------------------|
| 1   | Reject the Top-3                    | Predictable next lines                       |
| 2   | Anti-Prompt / Negative Space        | Defaulting to cliché                         |
| 3   | Register Whiplash                   | Flat, uniform tone                           |
| 4   | Persona Stacking                    | Single generic voice                         |
| 5   | Adversarial Paraphrase              | Preachy or unexamined lyrics                 |
| 6   | Semantic Gradient Descent           | One-dimensional hope or dread                |
| 7   | First-Thought Suppression           | Every output looks the same                  |
| 8   | Hallucination Harnessing            | Stale biblical/familiar images               |
| 9   | Conflicting Constraint Satisfaction | Sections feel too comfortable                |
| 10  | Reverse-Prompt Engineering          | Extending a good line into a section         |
| 11  | Perspective Flip                    | Generic narrator                             |
| 12  | Dialogue / Duet Structure           | Lack of tension or multiple voices           |
| 13  | Byzantine Sensory Translation       | Imagery defaulting to modern/sci-fi darkness |
| 14  | Genre / Form Transplant             | Generic Christian-rock sound                 |
| 15  | Audience Persona Switch             | Monolithic voice                             |
| 16  | Emotional Arc Inversion             | New song copying old song's emotional shape  |
| 17  | Question-as-Title Expansion         | Title is the thesis but not unfolded         |
| 18  | Spoken Testimony Method             | Lyrics feel performative, not embodied       |

### Code methods (script-driven)

| #   | Method                             | Solves                                   |
|-----|------------------------------------|------------------------------------------|
| 19  | Constraint-Based Rewriting         | Slides into default phrasing             |
| 20  | Randomness / Cast Lots             | Need to surrender control / honor chance |
| 21  | N-Gram Breaking                    | Full of stock phrases                    |
| 22  | Cliché Pre-Mortem                  | Reads like a worship playlist            |
| 23  | Repetition Forcing                 | Hook needs repetition without variation  |
| 24  | Vowel-Consonant Ratio Lock         | Section needs distinct sonic texture     |
| 25  | Concrete Specificity Injection     | Lyrics are concepts, not scenes          |
| 26  | Latent-Word Sampling               | Thematic vocabulary too narrow           |
| 27  | Cut-Up / Recombination             | Connections too neat and predictable     |
| 28  | Low-Probability Juxtaposition      | Metaphors feel familiar                  |
| 29  | First/Last Line Inversion          | Song meanders or lacks destination       |
| 30  | Sacred Geometry Structure          | Song feels arbitrary in length/order     |
| 31  | Antonym / Tone-Inversion Pass      | Emotional polarity needs to flip         |
| 32  | Attention-Head Disruption          | Stuck on a hook or title treatment       |
| 33  | Probability Inversion Line by Line | Technically fine but lacks surprise      |
| 34  | Concrete-to-Abstract Check         | Quick scan for abstraction density       |

### Hybrid methods (agent reasoning + helper script)

| #   | Method                                | Solves                                         |
|-----|---------------------------------------|------------------------------------------------|
| 35  | Semantic Neighbor Jump                | Words feel tired; need distant synonyms        |
| 36  | Syntactic Inversion                   | Lines feel like prose with line breaks         |
| 37  | The Literalizer                       | Lines sound like slogans, not images           |
| 38  | Etymological Excavation               | Words feel cliché; older meanings refresh them |
| 39  | Modern-to-Ancient Reverse Translation | Tech references feel cold or dated             |
| 40  | Metaphor Brainstorming Grid           | Metaphors feel thin or repetitive              |

## 4. Pre-built method combinations

These are reusable sequences for common creative problems:

- A. Break the Cliché Lock — cliche-pre-mortem → reject-the-top-3 → n-gram-breaking
- B. Flip a Strong Tone — emotional-arc-inversion → semantic-gradient-descent → vowel-consonant-ratio-lock
- C. Build a Real Hook — first-last-line-inversion → attention-head-disruption → repetition-forcing
- D. Multiple Voices in Tension — dialogue-duet → persona-stacking → adversarial-paraphrase
- E. Ground Abstract Theology in the Body — spoken-testimony → the-literalizer → concrete-specificity-injection
- F. Ancient-Modern Fusion — modern-to-ancient-translation → hallucination-harnessing → low-probability-juxtaposition
- G. Structured Thematic Development — question-as-title-expansion → sacred-geometry-structure → semantic-neighbor-jump
- H. Sound-First Drafting — vowel-consonant-ratio-lock → syntactic-inversion → register-whiplash
- I. Rapid Concept Generation — randomness-cast-lots → latent-word-sampling → metaphor-brainstorming-grid
- J. Rescue a Stuck Section — cut-up-recombination → probability-inversion → genre-form-transplant

## 5. Evaluation and learning loop

- Internal: the taste-maker scores candidates; the orchestrator logs method effectiveness in a committed ledger.json.
- External: add-evaluation.py lets you, friends, other models, or platforms record judgments. query-external.py aggregates them.
- The ledger supports questions like: which method works best on average? Does concrete-specificity-injection win for visual/Golden moods? Which generator/evaluator pair is most reliable?

## 6. Current status

SongForge is a working scaffold. The first song workspace, \[redacted\], was used to develop and test the system. make test passes and the working tree is clean.

~ SteadyAnchor
