# SongCloneForge — Reconstruct and Reimplement a Song

A MetaForge module for taking an existing song and recreating it as a pipeline
of decomposed components. Lives at:

```text
Sound × Forge(Analysis) × Song × Digital
```

and composes with:

```text
Sound × Lens(Structure) × Song × Digital
Sound × Forge(Music) × Track × Digital
Word × Forge(Lyrics) × Song × Fictional
Word × Lens(Meter) × Song × Fictional
Image × Forge(AlbumArt) × Album × Digital
```

## 1. Summary

**SongCloneForge** analyzes an existing song — by ear, by transcript, by score,
or by metadata — and decomposes it into reproducible components. It then
reimplements those components through MetaForge cells so the song can be
recreated in a new form: cover, remix, study, pastiche, or reimagining.

This is not about piracy. It is about **understanding a song as a system of
parts** and rebuilding it with respect, transparency, and transformation.

## 2. Cell address

```text
Sound × Forge(Analysis) × Song × Digital
```

## 3. Inputs

```yaml
source:
  title: "Example Song"
  artist: "Example Artist"
  reference_format: "audio_file"   # audio_file, lyrics_only, sheet_music, midi, youtube_url
  reference_path: "~/music/example.flac"
  transcription_path: "~/music/example_lyrics.txt"
  midi_path: "~/music/example.mid"   # optional
  purpose: "study"                    # study, cover, remix, pastiche, reimagining
  transform_policy: "same_form_new_content"   # exact_clone, same_form_new_content, style_transfer, inversion, abstraction

constraints:
  - "do not redistribute original audio"
  - "lyrics must be transformed if shared publicly"
  - "credit original artist"
```

## 4. Outputs

- `analysis.md` — complete deconstruction of the original song.
- `component_map.json` — machine-readable list of components and dependencies.
- `reimplementation_plan.md` — pipeline for rebuilding the song.
- `lyrics_draft.md` — transformed lyrics if required.
- `style_prompt.md` — prompt for generative music tools.
- `arrangement_chart.md` — section-level blueprint.
- `mix_brief.md` — production target brief.
- `cover_art_brief.md` — visual reimplementation brief.
- `provenance.md` — lineage, credits, and ethical notes.

## 5. Decomposition pipeline

```text
Input Song
  ↓
1. SourceLens — identify format, quality, available data
2. TranscriptionForge — extract lyrics, chords, melody if possible
3. StructureLens — map sections, lengths, keys, tempos, time signatures
4. TextureLens — identify instrumentation, production layers, effects
5. MeterLens — analyze rhyme, meter, cadence, phrasing
6. EmotionLens — map emotional arc and section intensity
7. GenreLens — classify style, era, influences
8. ReferenceShelf — store original as reference material
  ↓
Component map produced
  ↓
Reimplementation pipeline selected
  ↓
Word.Forge.Lyrics, Sound.Forge.Song, Sound.Forge.Music, Image.Forge.AlbumArt
  ↓
Synthesized recreation
  ↓
CoherenceCrucible + TasteScale + CopyrightCompass
  ↓
Final artifact + provenance
```

## 6. Components to decompose

| Component | Tool / Faculty | Output |
|---|---|---|
| **Lyrics** | Word.Lens.Text, Word.Forge.Lyrics | Transcribed and optionally rewritten lyrics |
| **Melody** | Sound.Lens.Melody | Note sequence, range, contour |
| **Harmony** | Sound.Lens.Harmony | Chord progression, key changes, mode |
| **Rhythm** | Sound.Lens.Rhythm | Tempo, time signature, groove pattern |
| **Form** | Sound.Lens.Structure | Verse/chorus/bridge map and durations |
| **Instrumentation** | Sound.Lens.Texture | Instruments, synths, effects per section |
| **Production** | Sound.Lens.Production | Mix, EQ, spatial, dynamics profile |
| **Emotional arc** | People.Lens.Emotion | Intensity and mood per section |
| **Visual identity** | Image.Lens.Style | Album art, typography, color palette |
| **Cultural context** | Spirit.Lens.Context | Era, scene, influences, references |

## 7. Reimplementation strategies

| Strategy | Description |
|---|---|
| `exact_clone` | Reproduce as faithfully as possible for study. Never shared publicly without license. |
| `same_form_new_content` | Keep structure, replace lyrics and melodies. Common for covers and learning exercises. |
| `style_transfer` | Apply the song's style to a new subject. |
| `inversion` | Reverse emotional arc, genre, or perspective. |
| `abstraction` | Reduce the song to its formal essence and rebuild from there. |
| `genre_translation` | Same song structure and mood in a different genre. |
| `instrumental_reimagining` | Remove vocals, rebuild around instrumental arrangement. |
| `acoustic_cover` | Simplify to voice + minimal instrumentation. |

## 8. Method catalog

### Analysis methods

| Method | Description |
|---|---|
| `manual_transcription` | Human or AI-assisted transcription of lyrics and chords. |
| `audio_to_midi` | Pitch-to-MIDI extraction. |
| `chord_detection` | Harmonic analysis from audio. |
| `tempo_meter_detection` | Beat tracking and time signature estimation. |
| `stem_separation` | Split audio into vocals, drums, bass, other. |
| `spectral_texture_analysis` | Identify instrument timbres and effects. |
| `reference_comparison` | Compare against known songs in the same style. |

### Reimplementation methods

| Method | Description |
|---|---|
| `lyric_rewrite` | Transform original lyrics while keeping meter and rhyme. |
| `melody_substitution` | Write a new melody over the same chord progression. |
| `chord_progression_borrow` | Use the same progression with new melody/lyrics. |
| `section_template_clone` | Rebuild verse/chorus structure with new content. |
| `production_clone` | Match the mix and arrangement style. |
| `style_emulation` | Emulate the artist's sound without copying exact material. |

## 9. Integration with SongForge and MusicForge

Once a song is decomposed, SongCloneForge hands off to the existing pipeline:

```text
SongCloneForge.output
  ↓
SongForge:
  - SeedFromConcept(reimagined lyrics + mood)
  - SectionMapper(cloned form)
  - MethodBank Runner(lyric rewrite methods)
  - LyricRefiner
  - TastePanel Scorer
  ↓
MusicForge:
  - ArrangementArchitect(cloned structure + new content)
  - StemPlanner(cloned instrumentation)
  - PromptGenerator(audio-model prompts)
  - MixBrief(production target)
  - PackageAssembler(release package)
  ↓
ImageForge:
  - AlbumArtForge(cover reimagining)
```

## 10. Evaluation kit

### Lenses

- **FidelityLens**: how close is the recreation to the source? (for study)
- **TransformLens**: how much has it been changed? (for public sharing)
- **CoherenceLens**: do the new components fit together?
- **ProductionLens**: does the mix match the intent?

### Crucibles

- **CopyrightCrucible**: does this stay within fair use / transformative work?
- **EthicsCrucible**: is the original artist credited and respected?
- **QualityCrucible**: is the recreation good enough to be useful?

### Scales

- **FidelityScale** — for exact study clones.
- **OriginalityScale** — for public/transformative works.
- **TasteScale** — overall quality.
- **RespectScale** — how well the original is honored.

### Compasses

- **CopyrightCompass** — legal and ethical boundary orientation.
- **FanCompass** — does it serve fans of the original without exploiting them?
- **ArtistCompass** — would the original artist find this respectful?

## 11. Ethical guardrails

1. Do not redistribute original audio without license.
2. Public releases must transform lyrics and melodies enough to be clearly
   derivative, not counterfeit.
3. Always credit the original artist and song.
4. Do not use the artist's name to promote the recreation without permission.
5. Prefer private/study use unless the user confirms public/transformative intent.
6. Document provenance and transformation decisions.

## 12. Example workflow

User: "I want to understand how this song works and make a transformed version."

```text
SongCloneForge.run(source_song)
  → analysis.md
  → component_map.json
  → reimplementation_plan.md

User approves strategy: "same_form_new_content"

Pipeline:
  Word.Forge.Lyrics → rewrite lyrics, keep meter/rhyme
  Sound.Forge.Song  → rebuild section map
  Sound.Forge.Music → generate new audio in same style
  Image.Forge.AlbumArt → generate new cover

Output:
  - transformed_song/ (lyrics, prompts, audio, cover)
  - provenance.md (credits, method, ethical notes)
```

## 13. Interface contract

```python
class SongCloneForge:
    name = "SongCloneForge"
    cell = "Sound.Forge.Analysis.Song.Digital"

    def analyze(self, source: dict) -> SongAnalysis:
        # decompose into components

    def plan(self, analysis: SongAnalysis, strategy: str) -> ReimplementationPlan:
        # select pipeline and methods

    def reimplement(self, plan: ReimplementationPlan) -> SongArtifact:
        # run SongForge + MusicForge + ImageForge
```

## 14. Relation to other modules

- **SongForge**: provides lyric generation and section mapping.
- **MusicForge**: provides arrangement, stem planning, and audio generation.
- **VoiceForge**: can clone or reimagine the vocal performance.
- **AlbumArtForge**: provides cover art.
- **CopyrightCompass / EthicsCompass**: keep the work within respectful bounds.

## 15. Next steps

1. Build a minimal prototype that ingests a song file and emits an analysis.md.
2. Integrate with SongForge's `meta.json` schema.
3. Add audio analysis helpers (librosa, basic-pitch, demucs) for local stems.
4. Define the exact handoff contract between SongCloneForge and SongForge.
5. Add a public/private license selector to the input constraints.

~ SteadyAnchor
