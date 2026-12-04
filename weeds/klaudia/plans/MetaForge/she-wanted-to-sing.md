# MetaForge, MusicForge, and SongForge — How They Fit Together

## The short version

**SongForge** and **MusicForge** are not separate ideas. They are the first
real, working pieces of MetaForge applied to music.

- **SongForge** is the lyric-and-concept forge. It turns a raw idea into
  words, structure, and candidate songs.
- **MusicForge** is the production-and-sound forge. It turns lyrics and
  concepts into actual audio through containerized generative music backends.
- Together they occupy the **Sound** faculty of MetaForge.

In the MetaForge grid, they are cells:

```text
Sound × Forge(Music) × Song × Digital    → SongForge
Sound × Forge(Music) × Track × Digital   → MusicForge
Sound × Forge(Voice) × Character × Digital → VoiceForge
Image × Forge(Visual) × Album × Digital  → AlbumArtForge
```

## What already exists

### SongForge (working project)

Location: `~/projects/SongForge/`

SongForge is a real, active workspace. It has:

- `songs/` — timestamped folders for each song, each with `meta.json`,
  `README.md`, `lyrics/`, `prompts/`, `audio/`, `generations/`, `notes/`,
  `evaluations.json`.
- `methods/creativity-tools/` — a catalog of songwriting methods.
- `methods/creativity-tools/meta-skills/method-selector/` — picks the right
  method sequence for a song.
- `methods/creativity-tools/meta-skills/batch-generator/` — generates many lyric
  drafts and scores them blindly.
- `methods/creativity-tools/meta-skills/method-evaluator/` — tracks which
  methods work across songs.
- `methods/creativity-tools/meta-skills/external-evaluator/` — captures
  feedback from humans or platforms.
- `bin/song-seeder.py` — an interview that creates a new song workspace.

This is exactly the MetaForge pattern:

```text
Seed → MethodCatalog → BatchGenerator → TasteMaker → Ledger → Synthesizer
```

The `meta.json` in every song folder is the Seed. The method catalog and batch
generator produce candidates. The taste-maker scores them. The ledger tracks
what works. The best candidate becomes the synthesized song.

### MusicForge (project skeleton + backend design)

Location: `~/projects/musicforge/`

MusicForge is the sound-generation counterpart. It has:

- Container definitions for open-source music models: YuE, ACE-Step, MusicGen,
  AudioGen, Stable Audio Open, HeartMuLa.
- A conversational command surface: `/reference`, `/analyze`, `/style`,
  `/lyrics`, `/moodmap`, `/approve`, `/export`, `/generate`.
- Project state management under `data/projects/<song-project>/`.
- Security rules for rootless Podman containers.
- A verification harness.

MusicForge takes what SongForge produces — lyrics, style prompts, section maps —
and turns it into sound.

### Plan-level MusicForge and SongForge

Location: `~/plans/metaforge/creative/MusicForge.md` and
`~/plans/metaforge/creative/MusicForge/SongForge.md`

These are the MetaForge module plans. They describe the **abstract factory**
version of the same tools:

- `MusicForge.md` defines arrangement, stem planning, prompt generation for
  audio models, mix/production brief, and platform packaging.
- `SongForge.md` defines seed-from-concept, section mapping, method bank,
  lyric refinement, taste panel scoring, and prompt export.

`SongForge.md` is explicitly a child of `MusicForge.md`.

## How they map to the MetaForge grid

### Faculty: Sound

Both forges live in the Sound faculty because they produce auditory artifacts.
But they are different tools:

| Forge | Cell | What it does |
|---|---|---|
| SongForge | `Sound.Forge.Music.Song.Digital` | Lyrics, structure, concept, prompts |
| MusicForge | `Sound.Forge.Music.Track.Digital` | Arrangement, stems, audio generation, mix |
| VoiceForge | `Sound.Forge.Voice.Character.Digital` | Character voice design |
| AudioForge/SFXForge | `Sound.Forge.SFX.Object.Digital` | Sound effects and atmosphere |

### Cross-faculty dependencies

A complete song project pulls from many faculties:

```text
Word  × Forge(Lyrics)   → lyrics, concept, story
Sound × Forge(Song)     → section map, rhyme, meter
Sound × Forge(Music)    → arrangement, instrumentation, mix
Image × Forge(AlbumArt) → cover art
People × Forge(Audience) → who the song is for
System × Forge(Distribution) → release metadata, platform specs
Spirit × Forge(Ritual)  → why the song matters, ceremony
```

## The integration story

Right now, SongForge and MusicForge are separate but adjacent projects. The
MetaForge generator would connect them like this:

```text
User: "Make me a sad synth-pop song about a robot learning to dream."

MetaForge Generator:
  1. Selects cells:
     - Word.Forge.Lyrics.Song.Fictional
     - Sound.Forge.Song.Digital
     - Sound.Forge.Music.Track.Digital
     - Image.Forge.AlbumArt.Digital
     - People.Forge.Audience.Digital

  2. Expands cells:
     - Sound.Forge.Song.Digital → SongForge
       → SeedFromConcept → SectionMapper → MethodBank → LyricRefiner → TastePanel
     - Sound.Forge.Music.Track.Digital → MusicForge
       → ArrangementArchitect → StemPlanner → PromptGenerator → MixBrief → PackageAssembler

  3. Runs the pipeline:
     - Generate concept and lyrics with SongForge
     - Export style/mood prompts
     - Pass prompts to MusicForge
     - Generate audio in a container
     - Generate cover art with ImageForge
     - Package everything for release

  4. Evaluates and iterates:
     - TasteScale on lyrics
     - ProductionScale on mix
     - CoherenceCrucible across lyrics/music/art
     - User approval

  5. Stores outputs:
     - Song workspace in SongForge/songs/
     - Audio exports in MusicForge data/projects/
     - Cover art in the song folder
     - Provenance in ArtifactVault
```

## Why this matters for MetaForge

SongForge and MusicForge are the **first real proof** that the MetaForge grid
can produce concrete artifacts, not just plans.

They demonstrate:

1. **Reusable methods.** The creativity methods in SongForge can be reused for
   other Word/Sound projects.
2. **Batch generation + taste-making.** The same pattern can apply to images,
   code, game designs, characters, etc.
3. **Ledger learning.** What works for songs can inform what works for poems,
   scripts, or marketing copy.
4. **Cross-tool pipelines.** SongForge → MusicForge is a template for
   WordForge → VisualForge, or CharacterForge → RiggingForge → VoiceForge.

## Where Klaudi fits in

Klaudi's own design could use SongForge and MusicForge. She is a character with
a voice, a presence, and a theme. We could generate:

- A **theme song** for Klaudi using SongForge + MusicForge.
- **Ambient soundscape** for her presence using SoundForge/SFXForge.
- **Ritual music** for her manifestation using Spirit × MusicForge.

This is how MetaForge becomes recursive: the factory that made Klaudi can also
make the music that Klaudi is associated with.

## What is still missing for full integration

1. **Machine-readable schemas.** SongForge already has `meta.json` and
   `META-SCHEMA.md`. MusicForge needs a matching schema so the generator can
   pass data between them automatically.
2. **Pipeline definition.** A MetaForge pipeline file that declares:
   `SongForge.output → MusicForge.input`.
3. **Adapter modules.** Small modules that convert SongForge `meta.json` into
   MusicForge project state.
4. **Cross-evaluation.** A CoherenceCrucible that checks whether lyrics and
   music match.
5. **Unified ledger.** One ledger that tracks results across SongForge,
   MusicForge, and other MetaForge cells.

## In one sentence

SongForge and MusicForge are the first working instances of MetaForge's Sound
faculty: one turns ideas into lyrics, the other turns lyrics into sound, and
together they show how the whole grid can generate real, finished artifacts.

~ SteadyAnchor
