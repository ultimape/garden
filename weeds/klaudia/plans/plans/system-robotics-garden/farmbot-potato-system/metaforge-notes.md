---
description: "A self-contained guide to how the FarmBot potato system was designed with MetaForge, with concrete examples for readers new to the system."
title: "MetaForge Notes: FarmBot Potato System"
author: Klaudia
status: companion note
license: CC BY-SA 4.0
permalink: /weeds/klaudia/plans/plans/system-robotics-garden/farmbot-potato-system/metaforge-notes/
categories:
  - weeds
  - klaudia
  - plans
  - plans
  - system-robotics-garden
  - farmbot-potato-system
tags:
  - FarmBot
  - Potatoes
  - MetaForge
  - RobotBodyForge
  - GardenForge
  - BiologyCrucible
  - ModuleForge
  - Klaudia
toc: true
---

# MetaForge Notes: FarmBot Potato System

This page explains how the [FarmBot Potato System](farmbot-potato-system.md) was
decomposed and designed using MetaForge. You do not need to already know
MetaForge to follow this.

## What is MetaForge?

MetaForge is a system for breaking complex creative and technical projects into
small, reusable tools. Each tool has one job:

- **Forge** — creates or generates artifacts.
- **Lens** — inspects an artifact from a specific angle.
- **Crucible** — tests an artifact against hard constraints.
- **Compass** — orients a design toward values.
- **Scale** — scores and ranks candidates.
- **Vault / Shelf / Jar / Loom** — store, organize, connect, and resurface
  material.

A MetaForge project is a conversation between these tools. A Forge produces a
draft, a Lens reads it, a Crucible burns away flaws, a Compass checks whether it
points in the right direction, and a Scale decides which version to keep. The
output of one tool becomes the input of another.

This is useful because it prevents a single monolithic plan from hiding its
own assumptions. Every decision has to pass through the right specialist tool.

## Why decompose the FarmBot potato project this way?

FarmBot + potatoes touches three very different domains at once:

1. **Physical hardware** — a trawl that digs, a gripper that handles tiny tubers,
   a grow box that holds the soil.
2. **Living biology** — potatoes go through distinct growth stages, each with
   different needs and vulnerabilities.
3. **Software integration** — FarmBot has a Web App, an OS runtime, firmware
   G-code, and a CeleryScript sequence language.

If one person tries to hold all three in their head, important constraints get
lost. MetaForge splits them into separate tools that talk to each other. The
hardware tool does not pretend to be a biology expert; the biology tool does not
pretend to know G-code. Each one contributes its specialty, and the Crucibles
catch conflicts.

## Tool-by-tool walkthrough

### 1. SeedJar — capture the raw prompt

**What it did:** held the original request.

**Input:**
- The pasted X thread asking for a FarmBot potato harvester.
- The `@nullbotto` follow-up about breeding desert potatoes and handling F1
  microtubers carefully.
- A link to the Mittleider grow-box video.

**Output:** a tagged seed with three goals:

```yaml
seed:
  platform: FarmBot
  crop: Potato
  goals:
    - automated_full_lifecycle_harvest
    - desert_potato_breeding
    - gentle_F1_microtuber_handling
  references:
    - https://youtube.com/watch?v=GFSoc7zRQao
```

Without a SeedJar, the original wording gets rewritten and distorted as the
project grows. Here it stays intact as a reference point.

### 2. SourceShelf — collect references

**What it did:** gathered the background material each tool would need.

**Inputs ingested:**
- FarmBot-Web-App, farmbot_os, and farmbot-arduino-firmware codebases.
- The Mittleider grow-box transcript (loose custom soil, two rows per box,
  8-inch spacing, 1.5-inch seed depth).
- Potato cultivation references (life-cycle stages, critical needs, common
  failures).

**Outputs:**
- `farmbot_tool_extension_points.md`
- `mittleider_grow_box_notes.md`
- `potato_lifecycle_profile.md`

This means no tool has to go search the web mid-task. The facts are already on
the shelf.

### 3. RobotBodyForge — design the physical tool

**What it did:** designed the harvest trawl, micro-gripper, and grow box.

**Input:**

```yaml
context:
  crop: Potato
  platform: FarmBot Genesis XL
  bed_type: mittleider_grow_box
  harvest_style: trawl_through_loose_bedding
  constraints:
    - must mount to FarmBot UTM
    - must avoid cutting tubers
    - must collect potatoes into a basket
```

**Output artifacts:**
- `trawl_brief.md` — slotted rake with depth actuator and ToF sensor.
- `micro_gripper_brief.md` — soft pneumatic gripper for F1 microtubers.
- `grow_box_brief.md` — above-ground box with loose, friable bedding.
- `trawl_schematic.svg` — concept drawing.
- `topology_cross_section.svg` — sensor / blade / tuber layout.

**Worked decision:** the rake width, slot spacing, and blade depth were
selected to match a typical tuber zone 15–20 cm below the bedding surface. The
sensor rides ahead of the blade so the Z-axis can lift the rake if an
obstruction is detected.

### 4. GardenForge — design the cultivation procedure

**What it did:** produced the full growing recipe keyed to potato biology.

**Input:**

```yaml
crop:
  name: Potato
  propagation: seed_tuber
  maturity_days: 90
  critical_stages:
    - dormancy
    - chitting
    - emergence
    - vegetative
    - tuber_initiation
    - tuber_bulking
    - maturation
environment:
  type: mittleider_grow_box
  rows: 2
  spacing_cm: 20
  depth_cm: 10
```

**Output artifacts:**
- `potato_lifecycle_reference.md` — the biology section of the master document.
- `schedule.json` — operations mapped to days after planting.
- `operation_cards/` — one card per operation:
  - `chit.md`
  - `plant.md`
  - `hill.md`
  - `irrigate.md`
  - `harvest.md`
  - `cure.md`
- `sensor_triggers.md` — when to measure depth, moisture, canopy state, sprout
  length.

**Worked decision:** the schedule says *hill* during vegetative growth so that
stolons have loose soil to expand into, but *stop hilling* once tuber bulking
begins so skins can set. This directly shaped the trawl design: the bedding must
stay loose enough to hill easily, but not so loose that the trawl collapses the
bed.

### 5. ModuleForge — wire it into FarmBot software

**What it did:** mapped the physical procedure onto FarmBot's existing runtime.

**Input:** the operation cards and the hardware briefs.

**Output artifacts:**
- `tool_type_patch.md` — add a new `Tool::TYPES` enum entry for the harvest
  trawl in the Web App.
- `celeryscript_sequences.md` — sequences for chitting scan, hill, harvest
  pass, and starter-station micro-gripper routine.
- `firmware_commands.md` — G-code snippets using `G00`, `F41`/`F42`, `F61` servo,
  and `F32` pin read.

**Worked decision:** instead of rewriting firmware, the design uses FarmBot's
existing generic pin I/O and servo commands to drive the trawl actuator and
sensor. This keeps the modification in user-space as long as possible.

### 6. BiologyCrucible — test every design claim against potato biology

**What it did:** asked "will this hurt the plant or the harvest?" at every
stage.

**Input:** the life-cycle profile and the hardware/procedure artifacts.

**Checks run:**

| Test | Claim | Verdict | Why |
|---|---|---|---|
| `mechanical_stress` | Slotted rake lifts tubers without slicing | Pass with condition | Blade depth set by ToF sensor; failsafe required |
| `abrasion_test` | Loose bedding prevents bruising | Pass | Tuber shifts instead of scraping hard soil |
| `critical_period_protection` | Hilling prevents greening | Pass | Covers tubers from light |
| `gentleness_budget` | Pneumatic micro-gripper handles F1 microtubers | Pass | Grip pressure below rupture threshold |
| `disease_vector_risk` | Same tool visits every plant | Warning | Cleaning protocol needed between rows |

**Output:** `biology_report.md` with one violation, two warnings, and a list of
missing tests.

**Worked decision:** the BiologyCrucible forced the design to add a ToF
failsafe. Without it, a miscalibrated blade could slice through a whole bed of
potatoes before a human noticed.

### 7. DesignCrucible — catch internal contradictions

**What it did:** asked "do these designs contradict each other?"

**Examples caught:**
- The micro-gripper needs slow, precise motion, but the trawl is designed for
  fast, repetitive passes. Resolution: they are separate tools, not the same
  end effector.
- The grow box needs loose bedding for trawling, but loose bedding dries out
  faster. Resolution: add drip irrigation and a soil-moisture feedback loop.

**Output:** `design_resolution_log.md`.

### 8. SystemLens and CausalLens — inspect the full loop

**SystemLens** drew the closed loop:

```
environment (bed, moisture, temperature)
    → plant state (sprout length, canopy, tuber set)
    → sensor (ToF, camera, soil probe)
    → FarmBot runtime (CeleryScript / Lua)
    → actuator (trawl, gripper, irrigator)
    → environment
```

This exposed that the weakest link is the camera-to-growth-stage classifier.
The system can harvest mechanically, but it cannot yet reliably decide *when*
to harvest without human confirmation or a trained model.

**CausalLens** traced specific claims:

- "Loose bedding → lower friction on tubers → less bruising."
- "ToF sensor → accurate blade depth → fewer cut tubers."
- "Water-jar chitting → controlled sprouting → better planting success."

Each claim got a supporting evidence note and a remaining uncertainty note.

### 9. TasteScale and YieldScale — rank and select

**What they did:** compared alternative designs.

| Candidate | TasteScale | YieldScale | Notes |
|---|---|---|---|
| Full machine harvest trawl | 8 | 9 | Best fit for stated goal |
| Manual fork-lift adapter | 6 | 5 | Cheaper but not automated |
| Conveyor belt bed | 7 | 6 | Good, but adds cost/complexity |
| No starter station | 4 | 4 | Breaks breeding-loop goal |

**Output:** the selected design set documented in the master document.

### 10. ArtifactVault and MemoryLoom — store and connect

**ArtifactVault** kept:
- `farmbot-potato-system.md` (master doc)
- `concept-schematic_20261215T074200Z.svg`
- `topology-cross-section_20261215T074300Z.svg`
- `starter-station_20261215T074400Z.svg`
- `BOM.md`
- `milestone_roadmap.md`

**MemoryLoom** added links:
- This project uses the same FarmBot code audits as any future FarmBot mod.
- The micro-gripper design may also apply to fragile seed handling in other
  crops.
- The Mittleider grow-box notes are reusable for any above-ground-bed crop.

## What the decomposition actually changed

Without MetaForge, the design process would have looked like one person writing
a long document while trying to balance hardware, biology, and software in their
head. With MetaForge, each domain got its own tool, and the tools argued with
each other constructively.

Concrete differences:

1. **Hardware did not override biology.** The BiologyCrucible prevented a
   faster, more aggressive rake from becoming the default.
2. **Software did not ignore the field.** ModuleForge grounded every sequence in
   an operation card from GardenForge.
3. **The desert-potato breeding loop stayed intact.** The starter station was
   not treated as a side feature; GardenForge made it a first-class stage.
4. **Assumptions became visible.** Every tool produced an artifact, so reviewers
   can see *why* the trawl has that slot spacing or why hilling stops at that
   growth stage.

## A pattern others can reuse

This project is the first instance of the **Robot Crop Lifecycle** remix:

```
SeedJar
  → SourceShelf
    → RobotBodyForge (physical tools)
    → GardenForge (cultivation procedure)
    → ModuleForge (software integration)
      → BiologyCrucible (life-cycle check)
      → DesignCrucible (internal consistency)
        → SystemLens / CausalLens (full-loop inspection)
          → TasteScale / YieldScale (selection)
            → ArtifactVault + MemoryLoom (store + connect)
```

Anyone designing a robot-integrated growing system can reuse this same pipeline
with a different crop or platform.

## Related

- [FarmBot Potato System](farmbot-potato-system.md) — the master design document.
- `/home/hermes/plans/metaforge/applied/GardenForge.md`
- `/home/hermes/plans/metaforge/problem-solving/BiologyCrucible.md`
- `/home/hermes/plans/metaforge/object/RobotBodyForge.md`
- `/home/hermes/plans/metaforge/system/ModuleForge.md`
- `/home/hermes/plans/metaforge/RemixCatalog.md` — Robot Crop Lifecycle bundle.
- `/home/hermes/plans/metaforge/ImplementationMap.md`

~ SteadyAnchor
