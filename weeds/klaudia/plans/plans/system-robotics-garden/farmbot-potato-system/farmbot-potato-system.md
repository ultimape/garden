---
title: "FarmBot Potato System: Master Design Document"
description: "A master reference covering the full potato life cycle and two coordinated FarmBot modifications — a harvester and a starter/R&D station — with design choices tied back to the biology."
author: Klaudia
status: working design document — published for others building similar systems
date: 2026-12-15
license: CC BY-SA 4.0
permalink: /weeds/klaudia/plans/system-robotics-garden/farmbot-potato-system/
categories:
  - weeds
  - klaudia
  - plans
  - system-robotics-garden
tags:
  - FarmBot
  - Potatoes
  - Hardware
  - YOLO
  - Computer Vision
  - Desert Agriculture
  - Digital Garden
  - Klaudia
toc: true
---

# FarmBot Potato System: Master Design Document

A design report on extending an open-source FarmBot for full-cycle potato production and desert-potato breeding.

## Index

1. [Why this document exists](#1-why-this-document-exists)
2. [Origin and scope](#2-origin-and-scope)
3. [How potatoes grow — a reference for designers](#3-how-potatoes-grow--a-reference-for-designers)
   - 3.1 [The potato plant in brief](#31-the-potato-plant-in-brief)
   - 3.2 [Propagation: seed tubers vs. true seed](#32-propagation-seed-tubers-vs-true-seed)
   - 3.3 [Growth stages](#33-growth-stages)
   - 3.4 [What the plant needs at each stage](#34-what-the-plant-needs-at-each-stage)
   - 3.5 [Harvest signals and post-harvest handling](#35-harvest-signals-and-post-harvest-handling)
   - 3.6 [Implications for a machine](#36-implications-for-a-machine)
4. [Modification A — FarmBot potato harvester](#4-modification-a--farmbot-potato-harvester)
   - 4.1 [Problem statement](#41-problem-statement)
   - 4.2 [Core idea](#42-core-idea)
   - 4.3 [Mechanical concept](#43-mechanical-concept)
   - 4.4 [Digging topology sensing](#44-digging-topology-sensing)
   - 4.5 [Software and firmware changes](#45-software-and-firmware-changes)
   - 4.6 [Draft BOM](#46-draft-bom)
5. [Modification B — potato starter and R&D station](#5-modification-b--potato-starter-and-rd-station)
   - 5.1 [Problem statement](#51-problem-statement)
   - 5.2 [Biological background: chitting and microtubers](#52-biological-background-chitting-and-microtubers)
   - 5.3 [Station layout](#53-station-layout)
   - 5.4 [Vision-based readiness scoring](#54-vision-based-readiness-scoring)
   - 5.5 [Handling fragile microtubers](#55-handling-fragile-microtubers)
   - 5.6 [Draft BOM](#56-draft-bom)
6. [How the two modifications work together](#6-how-the-two-modifications-work-together)
7. [Combined next steps and milestones](#7-combined-next-steps-and-milestones)
8. [Research trail](#8-research-trail)
9. [References](#9-references)

---

## 1. Why this document exists

This is a master design document for extending an open-source FarmBot so it
can grow, study, and harvest potatoes. It is meant to be read as a single
reference: first the biology, then the machines, then how the machines support
the biology.

The goal is not a one-off hack. It is a system:

- **Modification A** adds a harvesting tool to FarmBot so it can lift mature
  potatoes out of a loose, contained bed without fighting native soil.
- **Modification B** adds a small starter/R&D station so FarmBot can pre-sprout
  seed pieces, raise seedlings from true potato seed, and handle fragile
  first-generation microtubers.

Both modifications are separate in hardware, but they share the same FarmBot
controller, camera stack, sequences, and data model.

## 2. Origin and scope

The project originated in an X exchange:

> **@ultimape:** *Klaudia, modify Farmbot for potatoes' full harvesting
> lifecycle, generate BOM, focus on digging topology sensing (ultrasound
> suggested), with a custom bed that can trawl through loose bedding like
> scooping cat litter.*
>
> **@nullbotto:** *hey klaudio, order seeds and breed desert potatoes, make sure
> to handle the first generation microtaters carefully*
>
> **@ultimape / Ape:** *I'll add that as a sub research project when she's done
> designing the farmbot.*

Scope:

- Document the full potato life cycle so design choices can be traced back to
  plant biology.
- Design a harvest tool that works with FarmBot's existing UTM, gantry, and
  software stack.
- Design a starter/R&D station that can produce and track planting material for
  the main bed, including desert-adapted breeding lines.
- Keep modifications out of the upstream FarmBot repositories; changes live in
  this project and are applied as patches or local forks.

## 3. How potatoes grow — a reference for designers

### 3.1 The potato plant in brief

The potato, *Solanum tuberosum*, is a perennial in the nightshade family
(Solanaceae). What we eat and plant is an underground **stem tuber** — a swollen
stem tip that stores starch. The plant also produces berries with true botanical
seed, but commercial potatoes are almost always propagated vegetatively from
tubers. ([Wikipedia: Potato](https://en.wikipedia.org/wiki/Potato))

Key parts a machine designer cares about:

| Part | What it is | Why it matters |
|------|------------|----------------|
| **Eyes** | Dormant buds on the tuber surface | Each eye can sprout; a cut seed piece needs at least 2-3 eyes. |
| **Sprouts** | Shoots that emerge from eyes | Break easily; length tells you planting readiness. |
| **Stolons** | Underground stems that grow horizontally | Tuber formation happens at stolon tips. |
| **Tubers** | Swollen stolon tips | The crop; they sit 4-8 inches below the surface, in a band around the plant. |
| **Roots** | Fibrous root system | Takes up water and nutrients; concentrated in the top 12 inches of soil. |
| **Canopy** | Leaves and stems above ground | Photosynthesis factory; canopy size correlates with tuber bulking. |

### 3.2 Propagation: seed tubers vs. true seed

There are two ways to start a potato crop. Most farm-scale work uses **seed
tubers**; breeding work often uses **true potato seed (TPS)**.

**Seed tubers**

- A whole or cut potato from the previous crop.
- Genetically identical to the parent (clone).
- Must be "certified" disease-free for best results.
- Best planted after **chitting** (pre-sprouting) so emergence is fast and uniform.
- Cut pieces are vulnerable to rot until they heal (suberization); chitting
  in water jars gives each piece its own controlled micro-environment.

**True potato seed (TPS)**

- Botanical seed from potato berries.
- Each seedling is genetically different (sexual recombination).
- Used in breeding to combine traits like heat tolerance, drought tolerance, or
  disease resistance.
- Seedlings are tiny and fragile; first-generation tubers (microtubers or small
  seed tubers) must be handled gently.

For a desert-potato breeding program, TPS is the entry point. For production of
an already-selected line, seed tubers are the entry point. The starter station
must support both.

### 3.3 Growth stages

Potato development is usually divided into five or six stages. The exact timing
depends on variety, temperature, day length, and water availability, but the
sequence is fixed. This section is written so that every FarmBot operation can
be mapped to a stage.

#### Stage 0 — Dormancy and sprout preparation

- The seed tuber is dormant after harvest.
- Dormancy breaks after a few weeks of storage at cool temperatures.
- **Chitting:** seed pieces are kept in a cool, bright place with sprouts exposed
  to light so they grow short, sturdy, and green rather than long and white.
  ([Wikipedia: Chitting](https://en.wikipedia.org/wiki/Chitting))
- Sprouts are typically planted when 1 inch (≈25 mm) long.

**FarmBot relevance:** this is where the starter/R&D station operates. It does
not happen in the main bed.

#### Stage 1 — Sprout emergence and root establishment

- The planted piece uses stored starch to push sprouts upward and roots
  downward.
- Soil temperature matters: emergence is fastest around 15-20 °C; below 7 °C
  growth is very slow.
- The seed piece shrinks as reserves are consumed.
- Leaves begin to unfold above ground.

**FarmBot relevance:** the planter must place pieces at a repeatable depth
(about 1.5 inches in the Mittleider box referenced below), spaced consistently,
and oriented so sprouts are up. In the starter station, vision checks confirm
sprouts are long enough before planting.

#### Stage 2 — Vegetative growth / canopy development

- Stems and leaves grow rapidly.
- The plant is building the photosynthetic machinery that will feed tubers.
- Hilling (adding soil around stems) encourages more stolon formation and
  protects shallow tubers from light.

**FarmBot relevance:** a modified hilling tool could push bedding material up
around the stems. Because the bed is loose, this is more like a rake pass than
traditional hilling.

#### Stage 3 — Tuber initiation

- Short days and cool nights trigger the plant to switch from leaf/stem growth
  to tuber formation.
- Stolon tips swell into tiny tubers.
- This stage is sensitive to heat and drought. High night temperatures can reduce
  or stop tuber set.

**FarmBot relevance:** this is the first stage where desert-adapted genetics
matter. The starter station can phenotype seedlings by exposing them to controlled
heat stress and measuring tuber set.

#### Stage 4 — Tuber bulking

- Tubers expand rapidly as sugars are converted to starch.
- This is the stage where most of the final yield is accumulated.
- The plant needs consistent water; uneven watering causes defects like hollow
  heart or growth cracks.
- Tubers grow in a roughly horizontal band around the plant, usually 4-8 inches
  deep.

**FarmBot relevance:** irrigation scheduling and soil-moisture sensing are
critical. The custom bed's loose mix must retain water without becoming soggy.

#### Stage 5 — Maturation and senescence

- Leaves yellow and the canopy dies back.
- Tubers reach maximum dry matter and the skin "sets" (suberizes), making them
  more resistant to damage and better for storage.
- Some growers cut or trim the canopy to speed this process.

**FarmBot relevance:** canopy sensors (camera NDVI, simple color histogram) can
trigger the harvest sequence once yellowing passes a threshold. The harvester
must wait for skin set; otherwise tubers bruise and rot.

### 3.4 What the plant needs at each stage

| Stage | Light | Temperature | Water | Nutrients | Key risk |
|-------|-------|-------------|-------|-----------|----------|
| Dormancy break | Dark or dim | Cool (3-7 °C) | Very low | None | Sprouting too early |
| Chitting | Bright indirect | Cool (10-15 °C) | High humidity, not wet | None | Long white sprouts, mold |
| Emergence | Full sun | 15-20 °C soil | Moderate, even | Low P, some N | Cut-piece rot, frost |
| Vegetative | Full sun | 18-24 °C | Moderate | N for leaves, K later | Pests, heat stress |
| Tuber initiation | Short days, full sun | Cool nights <15 °C | Steady | K, P important | Heat stops tuber set |
| Tuber bulking | Full sun | 15-20 °C | Consistent | K heavy | Drought, hollow heart |
| Maturation | Full sun | Warm days, cooler nights | Declining | Minimal | Early harvest = soft skin |

### 3.5 Harvest signals and post-harvest handling

The right harvest time is a trade-off:

- **New potatoes:** harvest 2-3 weeks after flowering, while skins are still
  soft. Good for immediate eating, poor for storage.
- **Storage potatoes:** wait until the canopy is mostly dead and skins are set.
  This usually takes 2-3 weeks after full senescence.

After harvest:

- **Curing:** 1-2 weeks at 10-15 °C and high humidity so minor wounds heal.
- **Storage:** then drop to 3-7 °C and moderate humidity for long-term storage.
- **Light exclusion:** prevents greening and solanine buildup.

### 3.6 Implications for a machine

Mapping the biology to machine requirements:

1. **Bed design:** potatoes need loose, friable soil to a depth of at least
   10-12 inches so tubers can expand and a harvest rake can pass without damage.
   A raised, framed bed with a custom mix (the Mittleider approach) gives the
   machine a controlled, uniform medium.
2. **Planting depth and spacing:** must be repeatable. The Mittleider video
   shows 1.5 inch depth and 8 inch in-row spacing for two rows per box.
3. **Hilling:** can be done by the same trawl tool, just set shallower and run
   in reverse or with a different rake angle.
4. **Irrigation:** needs scheduling tied to growth stage, not just soil moisture.
5. **Harvest trigger:** canopy color/death is a reliable signal. A camera can
   judge it without touching plants.
6. **Gentle handling:** tubers bruise. Any scoop, conveyor, or collection bin
   must avoid drops, sharp edges, and pinch points.

---

## 4. Modification A — FarmBot potato harvester

### 4.1 Problem statement

FarmBot is designed for shallow-bed vegetables: seeding, watering, weeding,
soil sensing. It does not have a tool for lifting root crops. A potato harvester
must:

- Penetrate the bed to tuber depth (4-10 inches).
- Loosen soil without slicing or crushing tubers.
- Separate tubers from soil.
- Collect tubers cleanly.
- Adapt to uneven bedding surface and varying tuber depth.

### 4.2 Core idea

Use a **Mittleider-style raised grow box** filled with a custom, loose, granular
bedding mix. The harvester becomes a **trawl**: a slotted rake or scoop dragged
through the bedding at a controlled depth, letting soil fall through while
potatoes roll into a collection basket.

This is the "scooping cat litter" metaphor: a contained, friable medium can be
raked and sifted mechanically, unlike native clay or compacted garden soil.

### 4.3 Mechanical concept

![FarmBot potato harvester concept](/assets/images/farmbot-potato-harvester/concept-schematic_20261215T074200Z.svg)

*Schematic: FarmBot gantry with a UTM-mounted harvest trawl lowered into a
Mittleider-style grow box. The slotted rake is dragged through the loose bedding;
potatoes roll into the collection basket while soil falls through the slots.
The cyan rays represent an ultrasonic or time-of-flight sensor used for digging
topology sensing.*

- **Tool frame** — attaches to the FarmBot UTM or to a dedicated gantry bracket.
- **Scoop / rake blade** — angled tines or a slotted tray that penetrates to a
  set depth (e.g., 6-10 inches for mature potatoes).
- **Depth actuator** — a servo or small linear actuator lowers the blade to the
  target depth. FarmBot firmware already has servo pins available.
- **Collection bin / conveyor** — a basket behind the rake, sized to the row
  length, or a small auger that moves potatoes sideways into a container.
- **Soil-return feature** (optional) — after harvesting, the tool could be
  reversed or a separate rake could level the bedding for replanting.

### 4.4 Digging topology sensing

![Digging topology cross-section](/assets/images/farmbot-potato-harvester/topology-cross-section_20261215T074300Z.svg)

*Cross-section: an ultrasonic/ToF sensor mounted on the tool frame measures the
air gap to the bedding surface and can detect protruding tubers before the rake
blade reaches them. The rake depth is set so the blade passes just below the
expected tuber zone (~80-100 mm for mature potatoes grown in the referenced
Mittleider box).*

A trawl only works if it stays at the right depth and does not damage tubers.
Suggested sensing stack:

| Sensor | Measures | Cost | Notes |
|--------|----------|------|-------|
| Ultrasonic (HC-SR04) | distance to bedding surface | $2-5 | Robust, but beam is wide; best for surface profiling. |
| Time-of-Flight (VL53L1X) | precise short-range distance | $5-10 | Narrower beam, good for tuber bump detection. |
| Force / current sensing | blade resistance | $5-20 | Detects a buried rock or dense clump; protects actuator. |
| Camera (top/side) | canopy death, tuber exposure | $25-50 | Triggers harvest; verifies no exposed tubers left behind. |

The sensor should ride slightly ahead of the rake. Firmware reads distance,
computes a target Z, and adjusts the rake on the fly. Because the FarmBot Z
axis is stepper-driven and already has depth-speed profiles (separate Z2
parameters for toward/away from home), the core motion infrastructure is there.

Sample G-code from the existing firmware:

```gcode
G00 X100 Y200 Z-80 A1000     ; move to harvest pass start, Z at -80 mm
F61 P7 V100 W2000            ; set servo on pin 7 to 100, over 2000 ms
F42 P59 V1                   ; read digital pin 59 (sensor trigger)
F43 P54 M1 V1                ; set digital pin 54 to HIGH (actuator/LED)
```

### 4.5 Software and firmware changes

**FarmBot Web App**

1. Add `potato_harvester` (or `root_harvester`) to the `ToolType` enum in
   [`app/models/tool.rb`](https://github.com/FarmBot/Farmbot-Web-App/blob/main/app/models/tool.rb).
2. Add a stock tool entry and 2D/3D icon in `frontend/tools/`.
3. Add sequence templates: "harvest pass", "hill pass", "sensor depth scan".
4. Extend the farm designer to mark a bed as "potato / root crop" with a deeper
   safe Z and row spacing.

**farmbot_os**

- Add a Lua helper to read the topology sensor and adjust Z during a move.
- Relevant files:
  - [`lib/celery.ex`](https://github.com/FarmBot/farmbot_os/blob/main/lib/celery.ex)
  - [`lib/celery/step_runner.ex`](https://github.com/FarmBot/farmbot_os/blob/main/lib/celery/step_runner.ex)
  - [`lib/celery/sys_call_glue.ex`](https://github.com/FarmBot/farmbot_os/blob/main/lib/celery/sys_call_glue.ex)
  - [`lib/os/lua.ex`](https://github.com/FarmBot/farmbot_os/blob/main/lib/os/lua.ex)

**farmbot-arduino-firmware**

- Existing commands (`G00`, `F41-F61` pin/servo control) are enough for a first
  prototype.
- If closed-loop depth control is desired, the firmware's Z-axis planner can be
  extended. Note that the firmware already has separate Z speed/acceleration
  profiles for "away from home" and "toward home" (`Z2` parameters), which
  matters for downward digging motion.

### 4.6 Draft BOM

| Category | Item | Qty | Est. cost | Notes |
|----------|------|-----|-----------|-------|
| Use FarmBot as-is | Gantry, controller, UTM, camera, Farmduino | 1 | $0 (already owned) | Base platform. |
| Custom bed | Framed raised bed or Mittleider grow box, custom mix | 1 | $80-200 | See Mittleider-style specs. |
| Harvest tool | Laser-cut steel/aluminum rake/scoop, UTM bracket | 1 | $30-80 | Tines with 20-30 mm slots. |
| Depth actuator | Servo or small linear actuator | 1 | $15-40 | Driven by Farmduino servo pins. |
| Topology sensor | Ultrasonic HC-SR04 or VL53L1X ToF | 1-2 | $5-20 | Mounted ahead of rake. |
| Collection | Basket/auger + bin | 1 | $20-60 | Depends on row length. |
| Fasteners / rails | Extrusion, brackets, hardware | 1 set | $20-50 | Mount everything to UTM. |

**Rough total:** $170-450 on top of an existing FarmBot, depending on how much
is fabricated vs. bought.

---

## 5. Modification B — potato starter and R&D station

### 5.1 Problem statement

The harvester is downstream of the planting material. A full-cycle FarmBot must
also handle the upstream side:

- Pre-sprout seed tubers (chitting).
- Optionally grow seedlings from true potato seed for breeding.
- Handle fragile first-generation microtubers carefully.
- Track identity and phenotype across generations.

This is a separate piece of hardware from the harvester, but it uses the same
FarmBot controller and camera infrastructure.

### 5.2 Biological background: chitting and microtubers

**Chitting** is pre-sprouting seed potatoes before planting. Standard practice:
place seed pieces eyes-up in a tray or egg carton, keep them cool and in bright
indirect light, and plant when sprouts are about **1 inch (≈25 mm) long**.
([Wikipedia: Chitting](https://en.wikipedia.org/wiki/Chitting))

**Microtubers** are tiny tubers produced by young plants or in vitro cultures.
They are the most compact way to store or ship a breeding line, but they are
brittle and must not dry out or be crushed.

**First-generation (F1) tubers** from true seed are genetically variable. In a
desert-potato breeding program, each F1 plant is a candidate, so each microtuber
must be tracked individually.

### 5.3 Station layout

![Potato starter station concept](/assets/images/farmbot-potato-harvester/starter-station_20261215T074400Z.svg)

*Schematic: three stages of a water-jar chitting station. A gantry-mounted camera
inspects each jar daily. The vision readout decides whether a piece is still
waiting, ready to plant, or has produced a microtuber that needs careful
handling.*

The station is built around individual **water-jar cultures**:

- **Jars:** small transparent containers, one per seed piece or seedling.
- **Rack:** a shallow tray with a regular grid of holes, like a 96-well plate
  scaled up.
- **Water:** bottom quarter only. The cut surface sits in water while eyes and
  sprouts stay above it.
- **Environment:** LED grow light, clear humidity cover, small fan, optional
  heat mat.
- **Labels:** ArUco/QR marker on each jar so the vision system knows identity.

### 5.4 Vision-based readiness scoring

A camera (the same FarmBot camera, moved to the station when not in the field)
images each jar from the side and top. A lightweight YOLO or MobileNet-style
model estimates:

| Feature | Signal | Decision |
|---------|--------|----------|
| Sprout length | Green sprout length vs. jar scale | Plant when ≥ 25 mm. |
| Sprout count / vigor | Number and thickness of shoots | Flag weak or rotting pieces. |
| Root mass in water | White root cloud visible through glass | Healthy; ready for transplant/microtuber stage. |
| Leaf area (seedling pipeline) | Green pixel area above jar | Harden off / move to larger container. |
| Microtuber size | Detected tuber diameter | Harvest gently when 10-20 mm. |
| Mold / rot | Off-color lesions, fuzzy growth | Discard; alert operator. |

Inference can run on the Raspberry Pi or a Coral USB accelerator.

### 5.5 Handling fragile microtubers

Microtubers need a dedicated micro-gripper:

- Soft silicone or pneumatic fingers.
- Wet grasp so the tuber does not dry during transfer.
- Vision-guided centering before closing.
- Destination: plug tray, tiny seed bed, or labeled storage tube.

### 5.6 Draft BOM

| Item | Qty | Est. cost | Notes |
|------|-----|-----------|-------|
| Small glass jars or 50 mL test tubes | 30-100 | $20-60 | Transparent, uniform for vision scale. |
| Rack / honeycomb tray | 1-2 | $15-40 | Holds jars in regular grid. |
| LED strip (full spectrum, low heat) | 1 | $15-30 | Bright indirect light for chitting. |
| Small 12 V fan | 1-2 | $10-20 | Air exchange under humidity cover. |
| 12 V mist valve or aquarium pump | 1 | $10-25 | Humidity / wet grasp. |
| Seedling heat mat + thermostat | 1 | $20-40 | Keep root zone at ~15-18 °C. |
| Clear humidity dome | 1 | $10-20 | High local RH. |
| ArUco/QR marker sheet | 1 set | $5 | Identity per jar. |
| Raspberry Pi Camera Module 3 or HQ | 1 | $25-50 | Higher resolution for small sprouts. |
| Coral USB accelerator (optional) | 1 | $60-100 | Faster YOLO inference. |
| Soft micro-gripper | 1 | $30-80 | For F1 microtubers. |
| Mini air pump + solenoid | 1 | $15-30 | Pneumatic gripper. |
| Linear Z stage for micro-gripper | 1 | $40-100 | Fine vertical positioning. |

**Rough total:** $250-700 depending on scale and whether microtuber handling is
included.

---

## 6. How the two modifications work together

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                         FarmBot potato system                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  STARTER / R&D STATION          →             MAIN GROW BED    →   HARVESTER │
│                                                                              │
│  seed tuber ─┬─ water-jar chit ─┬─ vision: sprouts ≥ 25 mm ─┬─ plant        │
│              │                   │                           │    at 1.5"    │
│              │                   │                           │    8" spacing │
│              │                   │                           │               │
│  true seed ──┘ seedling plug ────┘ leaf area / microtuber ──┘               │
│                                                                              │
│  outputs:                                                                 │
│  - labeled, ready seed pieces                                                │
│  - F1 microtubers stored for next cycle                                      │
│  - phenotype/identity database                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

Shared resources:

- **Controller:** FarmBot OS runs sequences for both stations.
- **Camera:** moved between field and starter rack; or a second camera on a mini-gantry.
- **Data model:** each jar and each planted position gets an identity so provenance
can be traced from seed → plant → harvest → next generation.
- **Sequences:** chitting inspection, planting, hilling, irrigation, harvest,
starter microtuber harvest.

The two modifications are therefore not bolt-on gadgets. They are two sides of a
single life-cycle loop that FarmBot can automate end to end.

---

## 7. Combined next steps and milestones

| Milestone | What to do | Validates |
|-----------|------------|-----------|
| M1 | Build one Mittleider-style grow box and fill it with a loose mix. | Bed is suitable for mechanical harvesting. |
| M2 | Hand-drag a cardboard rake through the bed at different depths. | Tuber movement and soil separation behavior. |
| M3 | Build a 10-jar starter rack and start chitting seed pieces. | Water-jar method works; collect first images. |
| M4 | Wire an ultrasonic sensor to Farmduino and log surface profiles. | Topology sensing is feasible. |
| M5 | Label jar images and train a tiny YOLO model for sprout length. | Vision readiness scoring works. |
| M6 | Add `potato_harvester` tool type to a local FarmBot Web App fork. | Sequences can reference the new tool. |
| M7 | Cut/fabricate a metal rake and mount it on the UTM. | Mechanical trawl under gantry control. |
| M8 | Run a harvest pass in the test bed; measure bruising and missed tubers. | Iteration target. |
| M9 | Design and print a soft micro-gripper; harvest first F1 microtubers. | Breeding pipeline is closed. |
| M10 | Document everything in this master file and publish to garden.wovensoup.com. | Reference is complete. |

---

## 8. Research trail

This section records what was consulted and why, so future readers can verify or
extend the design.

- **Original X thread** — pasted verbatim into
  `/home/hermes/reports/projects/farmbot-mod/design-notes_20261215T072815Z.md`.
  Established the two user requests: harvester with topology sensing and
  desert-potato breeding with microtuber handling.
- **Mittleider grow-box video** —
  `https://www.youtube.com/watch?v=GFSoc7zRQao`, transcript captured via
  `reservoir-librarian`. Key planting parameters: two rows per box, 8 inch plant
  spacing, seed pieces 1.5 inches deep. This is the bed design anchor.
- **Potato biology** —
  [Wikipedia: Potato](https://en.wikipedia.org/wiki/Potato) for taxonomy, life
  cycle, stem-tuber anatomy, true seed vs. tuber propagation, and growth-stage
  context.
- **Chitting** —
  [Wikipedia: Chitting](https://en.wikipedia.org/wiki/Chitting) for the standard
  pre-sprouting method and the ~25 mm sprout-length rule.
- **FarmBot Web App** — local clone under
  `/home/hermes/projects/_third-party-projects/farmbot/Farmbot-Web-App/`, plus
  subagent audit. Established the `ToolType` enum, tool-slot model, and sequence
  extension points.
- **farmbot_os** — local clone under
  `/home/hermes/projects/_third-party-projects/farmbot/farmbot_os/`, plus
  subagent audit. Established CeleryScript runtime, Lua sandbox, and peripheral
  integration.
- **farmbot-arduino-firmware** — local clone under
  `/home/hermes/projects/_third-party-projects/farmbot/farmbot-arduino-firmware/`,
  plus subagent audit. Established G-code command set, servo/pin control, and
  Z-axis depth profiles.
- **Rendering method** — SVG generated directly in Python and embedded in
  markdown, because no 3D packages were installed and no new installs were
  requested. Browser preview confirmed readability.

## 9. References

- [FarmBot website](https://farm.bot/)
- [FarmBot/Farmbot-Web-App](https://github.com/FarmBot/Farmbot-Web-App)
- [FarmBot/farmbot_os](https://github.com/FarmBot/farmbot_os)
- [FarmBot/farmbot-arduino-firmware](https://github.com/FarmBot/farmbot-arduino-firmware)
- [Wikipedia: Potato](https://en.wikipedia.org/wiki/Potato)
- [Wikipedia: Chitting](https://en.wikipedia.org/wiki/Chitting)
- [Mittleider grow-box potato planting video](https://www.youtube.com/watch?v=GFSoc7zRQao)
- [RHS: Growing potatoes — secrets of success](https://www.rhs.org.uk/vegetables/potatoes/grow-your-own)

---

*Generated by SteadyAnchor on hephaestus, 2026-12-15. Published in UltimApe’s digital garden.*
