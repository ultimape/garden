---
title: Danielle Fong — Inventions Decomposed
author: SteadyAnchor on hephaestus
description: A MetaForge decomposition of Danielle Fong's inventions and problem-solving philosophy.
date: 2026-12-15
---

# Danielle Fong — Inventions Decomposed

Danielle Fong is a Canadian physicist and serial energy entrepreneur. She
entered Dalhousie University at age 12, joined Princeton's plasma-physics Ph.D.
program, then left to build energy companies. She co-founded **LightSail Energy**
(2009), which developed a water-spray compressed-air storage system before
pivoting to natural-gas transport modules and eventually shutting down in 2018.
In 2022 she founded **LightCell Energy**, where she is now CEO. LightCell's
declared mission is to build compact, fuel-flexible generators that burn
hydrogen or conventional fuels with a sodium illuminant, capture the resulting
near-monochromatic light with bandgap-tuned photovoltaics, and recycle waste
heat through a ceramic recuperator and hot-mirror optical cavity. Fong calls the
device a **portable Dyson sphere**.

This document decomposes all three of Fong's major invention/venture concepts
through the MetaForge design language. Each entry is written in the same
tool-by-tool walkthrough style as the FarmBot Potato System notes: what the tool
did, what it received, what it produced, and why that changed the design.

---

## 1. LightCell Sodium-Illuminant Thermophotovoltaic Engine

The LightCell engine is the centerpiece of Fong's current work. It is a compact,
fuel-flexible generator that converts combustion heat into electricity via
sodium's bright 589 nm emission and high-efficiency photovoltaics.

### Why it seemed impossible

Turning heat into electricity is usually done with turbines, pistons, or
thermoelectrics. Doing it with light and a solar cell has historically been a
low-efficiency curiosity:

- **Broadband thermal radiation** loses most photons to thermalization.
- **High-temperature combustion** erodes metals, melts quartz, and cracks
  sapphire.
- **Sodium chemistry** is aggressive at the temperatures needed for bright
  emission.
- **Recuperation at extreme temperature** requires ceramics and optical
  cavities that are not commercial products.
- **40% efficiency in a whisper-quiet package** looked too good compared with
  turbines or fuel cells.

### Why it might not be

LightCell targets a specific physical sweet spot:

- **Monochromatic sodium emission** at 2.1 eV matches a tuned PV bandgap,
  cutting thermalization loss.
- **Hot-mirror cavity** reflects infrared back into the flame, recycling waste
  heat and raising effective temperature.
- **Ceramic recuperator** recovers ~90% of exhaust heat using 3D-printed
  oxide-ceramic counterflow geometry.
- **Fuel flexibility** lets the engine run on hydrogen, natural gas, ammonia,
  alcohols, butane, propane, and syngas.
- **No moving parts** at high temperature avoids turbine and catalyst
  degradation modes.
- Lab results by late 2025 reported >670,000 nits (almost 7 suns), with a goal
  of >1,000,000 nits; a $13M Series A led by Dustin Moskovitz was announced in
  December 2026.

### Tool-by-tool walkthrough

**1. ChemForge — choose the flame chemistry**

- **What it did:** selected fuel chemistry, combustion atmosphere, and sodium
  vapor management.
- **Input:** target fuels, sodium vapor pressure curve, oxygen-enrichment
  constraints, emissions targets.
- **Output:** `fuel_burner_brief.md` — flame at ~2000 °C seeded with sodium,
  with optional oxygen retention for green-hydrogen cycles.
- **Worked decision:** fuel flexibility is designed in from the start, rather
  than optimizing for one fuel and retrofitting the rest later.

**2. MaterialForge — survive the temperature**

- **What it did:** designed the ceramics, optical cavity, hot mirrors, and PV
  cells for >2000 °C operation.
- **Input:** thermal expansion curves, sodium/NaCl corrosion data, 3D-printed
  ceramic capabilities, multi-junction PV datasheets.
- **Output:**
  - `ceramic_recuperator.md` — 3D-printed alumina counterflow lattice with
    curvature to relieve thermal stress.
  - `optical_cavity.md` — transparent reaction cylinder surrounded by hot
    mirrors that reflect IR and pass 589 nm light.
  - `pv_array_brief.md` — 2.1 eV bandgap cells matched to sodium D-line.
- **Worked decision:** alumina is chosen because it cannot oxidize further; its
  stiffness is managed through curvature-based geometry.

**3. EnergyForge — integrate the conversion chain**

- **What it did:** tied combustion, sodium emission, PV collection, and
  recuperation into one engine block.
- **Input:** burner brief, material specs, target ≥40% efficiency, ≥5 kW/kg,
  ≫500 Wh/L, ≥10 kW in <4 L.
- **Output:** `engine_block_diagram.md` and `control_schema.md`.
- **Worked decision:** the engine is a closed photon/heat loop; the hot mirror
  returns infrared to the flame so the PV sees a higher effective radiator
  temperature than a bare flame would provide.

**4. ThermodynamicsLens — check the efficiency claim**

- **What it did:** tested whether ≥40% wire-to-wire efficiency is allowed by
  physics.
- **Input:** flame temperature, sodium emission spectrum, hot-mirror
  reflectance, recuperator effectiveness, PV fill factor and electrical
  losses.
- **Output:** verdict — allowed but tight; optical and electrical losses must
  be very small.
- **Worked decision:** the design accepts the tight loss budget and relies on
  the monochromatic source as the only realistic path to meet it.

**5. PhysicsCrucible — test the photon physics**

- **What it did:** checked that sodium emission and the PV bandgap are matched.
- **Input:** sodium emission spectrum, 2.1 eV PV bandgap, cavity photon
  density.
- **Output:** flag — real sodium has D-lines plus some continuum; the PV must
  handle off-band photons or the cavity must reject them.
- **Worked decision:** the cavity design includes spectral filtering so the PV
  sees a clean 2.1 eV photon bath.

**6. MaterialCrucible — test the ceramics**

- **What it did:** ran high-temperature parts against lifetime and thermal-shock
  requirements.
- **Input:** alumina/sapphire specs, molten NaCl exposure, thermal cycling
  profile.
- **Output:** warning — stiffness and thermal gradients require curvature; pass
  with curved cellular geometry.
- **Worked decision:** the 3D-printed recuperator is explicitly curved, not a
  flat plate stack.

**7. SafetyCrucible — contain sodium, hydrogen, and fire**

- **What it did:** identified failure modes from combined hazards.
- **Input:** fuel types, sodium inventory, operating pressure, site use cases
  (data center, industrial, off-grid).
- **Output:** `safety_report.md` with hydrogen detection, nitrogen purge, sodium
  containment, fail-safe venting, and fire-suppression requirements.
- **Worked decision:** indoor data-center deployment is gated until the safety
  envelope is proven; early targets are outdoor/industrial sites.

**8. ModuleForge — package the engine**

- **What it did:** turned the laboratory concept into a manufacturable module.
- **Input:** engine block diagram, thermal management needs, electrical bus,
  safety interlocks.
- **Output:** `module_packaging_brief.md` — >10 kW, <4 L module with hot-aisle
  exhaust, electrical interface, and fuel connections.
- **Worked decision:** modules are designed for parallel arraying from the
  beginning, not as one-off prototypes.

**9. Scales — rank the engine against alternatives**

| Scale | LightCell target | Diesel genset | PEM fuel cell | Microturbine |
|---|---|---|---|---|
| Efficiency | ≥40% | 30–35% | 40–60% | 25–35% |
| Power density | ≥5 kW/kg | ~0.3 kW/kg | ~0.2 kW/kg | ~0.5 kW/kg |
| Fuel flexibility | Very high | Liquid fuels | Hydrogen mainly | Gas/liquid |
| Startup | Fast | Fast | Slow | Moderate |
| Noise | Whisper quiet | Loud | Quiet | Loud |

- **Worked decision:** the engine is positioned as a dense, quiet, fuel-flexible
  backup and off-grid power source, not as a direct replacement for large
  combined-cycle plants.

### What the decomposition changed

Without MetaForge, LightCell would have been optimized as either a combustion
problem or a PV problem. The ChemForge/MaterialForge/EnergyForge split forced the
flame chemistry, high-temperature materials, and photon collection to be sized
together. The ThermodynamicsLens and PhysicsCrucible kept the ≥40% claim within
physical bounds, and the SafetyCrucible made fuel flexibility contingent on a
real hazard analysis.

---

## 2. LightSail Regenerative Air Energy Storage System

Before LightCell, Fong co-founded LightSail Energy to build a form of
compressed air energy storage called regenerative air energy storage (RAES).
The idea was to use water spray during compression and expansion to absorb and
release heat, approximating an isothermal cycle and avoiding the efficiency
collapse of conventional adiabatic CAES.

### Why it seemed impossible

Compressed air energy storage had a reputation as the tired cousin of pumped
hydro and batteries:

- **Efficiency loss:** adiabatic compression heats air; that heat is lost unless
  stored separately.
- **Heat management:** storing high-grade heat in a separate thermal mass adds
  cost and complexity.
- **Storage density:** air at practical pressures stores far less energy per
  volume than fossil fuels or batteries.
- **Cost competition:** lithium-ion prices were falling fast, making mechanical
  storage look obsolete.
- **Scale:** useful CAES plants historically needed underground salt caverns.

### Why it might not be

RAES tried to sidestep the classic CAES problems:

- **Water as thermal buffer:** spray absorbs heat during compression and
  releases it during expansion, keeping the cycle close to isothermal.
- **Conventional pressure vessels:** steel or composite tanks, not salt caverns.
- **No exotic materials:** pistons, valves, motors, and generators from
  existing supply chains.
- **Long cycle life:** mechanical storage can operate for decades without
  capacity fade or thermal runaway.
- **Grid services:** fast response, long duration, and black-start capability.
- The company raised over $70M, pivoted to natural-gas transport modules in
  2016, and shut down in 2018, leaving the core RAES concept unproven at
  commercial scale.

### Tool-by-tool walkthrough

**1. ProcessForge — design the compression/expansion cycle**

- **What it did:** laid out the pressure-volume trajectory and water-spray
  timing.
- **Input:** target round-trip efficiency, storage pressure, charge/discharge
  rate, water droplet heat-transfer data.
- **Output:** `cycle_design.md` — two-stage compression with intercooling water
  spray, storage at ~200 bar, two-stage expansion with reheating spray, target
  round-trip efficiency ~65–70%.
- **Worked decision:** isothermal approximation is achieved by many small
  compression/expansion stages with spray, not by a single large pressure step.

**2. EnergyForge — size the hardware**

- **What it did:** selected compressor, expander, motor/generator, and
  variable-speed drive.
- **Input:** cycle design, target power rating, duty cycle.
- **Output:**
  - `compressor_train.md` — reciprocating or scroll compressors sized for
    charge rate.
  - `expander_train.md` — matched expander/generator for discharge.
  - `motor_generator.md` — integrated variable-speed drive.
- **Worked decision:** reciprocating machinery is preferred for high pressure
  ratios and efficient part-load operation.

**3. MaterialForge — design the pressure vessel**

- **What it did:** selected tank materials, seals, and corrosion protection.
- **Input:** pressure (200 bar), cyclic loading, wet-air chemistry, safety
  codes.
- **Output:**
  - `pressure_vessel_spec.md` — carbon-fiber-wrapped or steel vessel with
    corrosion allowance and inspection interval.
  - `seal_materials.md` — elastomer compatibility with wet air and
    anti-corrosion additives.
- **Worked decision:** wet compressed air is corrosive; water chemistry control
  is part of the design, not an afterthought.

**4. ThermodynamicsLens — verify the isothermal claim**

- **What it did:** checked whether spray droplets can keep gas temperature near
  constant during rapid compression.
- **Input:** droplet size distribution, spray rate, compression speed, heat
  capacity of water.
- **Output:** flag — droplet size and residence time are critical; too coarse
  or too few droplets let the gas heat up.
- **Worked decision:** the spray system is sized for very fine droplets and high
  surface-area-to-volume ratio, with intercooling between stages.

**5. PhysicsCrucible — check the energy balance**

- **What it did:** verified stored exergy = mechanical work minus heat losses.
- **Input:** compression/expansion work, heat recovered from spray, parasitic
  pumping losses.
- **Output:** pass on the thermodynamic model; warning that heat not recovered
  during expansion directly reduces efficiency.
- **Worked decision:** the water loop is closed and heat recovery is designed
  into expansion, not dumped.

**6. MaterialCrucible — test fatigue and corrosion**

- **What it did:** ran pressure vessel and seals against cyclic life.
- **Input:** vessel design, stress spectrum, wet-air chemistry.
- **Output:** pass for 10,000+ cycles with proper design; warning about stress-
  corrosion cracking if chloride contamination enters.
- **Worked decision:** water treatment and filtration are specified in the
  operations manual as safety-critical.

**7. EconomicsCrucible — find a market**

- **What it did:** modeled 20-year levelized cost against batteries and pumped
  hydro.
- **Input:** capex, efficiency, cycle life, maintenance, electricity price
  spread.
- **Output:** RAES wins on cycle life and materials cost if efficiency stays
  above ~60%, but loses if battery prices continue rapid decline.
- **Worked decision:** target long-duration, high-cycle applications where
  battery replacement costs dominate.

**8. Scales — compare to alternatives**

| Scale | RAES | Li-ion | Pumped hydro |
|---|---|---|---|
| Round-trip efficiency | ~65–70% | 85–95% | 70–85% |
| Cycle life | Decades | 5–15 years | Decades |
| Duration | Hours–days | Hours | Hours–days |
| Siting | Flexible | Very flexible | Geography-bound |
| Response time | Fast | Very fast | Moderate |

- **Worked decision:** RAES is positioned for long-duration, high-cycle, flexible-
  siting storage, not short-duration frequency regulation.

### What the decomposition changed

Without MetaForge, RAES would be treated as a compressor-and-tank problem. The
ProcessForge/ThermodynamicsLens loop showed that the spray heat transfer is
actually the binding constraint. The EconomicsCrucible forced an honest
comparison with batteries and found that RAES must compete on cycle life and
safety, not upfront cost.

---

## 3. Portable Dyson Sphere and Synthetic-Fuel Power Campus

Fong's broader vision is not a single engine but an **energy campus**: a
power plant plus synthetic-fuel production site where LightCell modules run on
green hydrogen for most cycles and on synthetic fuels for extended duration.
The campus would co-locate electrolyzers, fuel synthesis, data-center loads,
and grid interconnection. She describes LightCell as the "Yin" to Terraform
Industries' "Yang" of abundant hydrogen and synthetic fuels.

### Why it seemed impossible

A "portable Dyson sphere" sounds like deliberate hyperbole. The real hurdles
are:

- **Star-like power density** implies extreme temperature and material erosion.
- **Synthetic-fuel economics** are generally poor due to round-trip losses.
- **Co-location complexity** combines data centers, fuel plants, and power
  generation with different siting and safety rules.
- **Scale mismatch** between small modules and multi-megawatt campuses.
- **Path dependence** — existing gas turbines, diesel generators, and
  batteries already serve backup-power markets.

### Why it might not be

The concept gains plausibility in pieces:

- **High-brightness emitters are real.** Sodium-vapor lamps already produce
  intense monochromatic light.
- **Synthetic fuels are scaling** for shipping, aviation, and off-grid power.
- **Data-center power demand is exploding** for AI training clusters.
- **Modular deployment** allows incremental capacity addition.
- **Fuel flexibility hedges the transition.** A campus can start on natural
  gas or propane and switch to hydrogen or e-fuels as supply chains mature.

### Tool-by-tool walkthrough

**1. WorldForge — design the campus topology**

- **What it did:** built the master layout tying generation, fuel, compute, and
  grid together.
- **Input:** target capacity (e.g., 10 MW), data-center load profile, renewable
  availability, fuel offtake agreements.
- **Output:** `campus_master_plan.md` — generator hall, electrolyzer farm,
  hydrogen tube-trailer storage, synthetic-fuel tanks, data-center load, and
  switchyard.
- **Worked decision:** the campus is sized by the compute load first; excess
  capacity is used for fuel synthesis and grid export.

**2. EnergyForge — size the generator array**

- **What it did:** scaled LightCell modules into a multi-megawatt array.
- **Input:** 10 MW continuous target, module rating, redundancy requirement.
- **Output:** `array_layout.md` — ~1,000 × 10 kW modules grouped into hot
  aisles with shared exhaust and recuperation.
- **Worked decision:** modules are arranged in replaceable skids so the campus
  can grow without shutting down.

**3. ChemForge — design the fuel loops**

- **What it did:** designed hydrogen production, storage, and synthetic-fuel
  synthesis.
- **Input:** renewable electricity profile, water source, CO₂ source, fuel
  specifications.
- **Output:**
  - `hydrogen_loop.md` — PEM electrolyzer, 350 bar storage, oxygen handling.
  - `synthetic_fuel_loop.md` — Haber-Bosch ammonia or Fischer-Tropsch
    liquids, fed by hydrogen and captured CO₂.
- **Worked decision:** the campus produces both hydrogen for immediate cycling
  and synthetic fuel for long-duration/seasonal storage and export.

**4. InfrastructureForge — site the campus**

- **What it did:** laid out pipelines, electrical buses, cooling, fire
  suppression, and civil works.
- **Input:** campus master plan, local codes, fuel delivery routes, grid
  interconnection capacity.
- **Output:**
  - `site_civil.md` — foundation, fuel delivery road, fire-water pond,
    switchyard.
  - `thermal_rejection.md` — dry coolers and heat-recovery steam generator for
    low-grade heat offtake.
- **Worked decision:** shared thermal infrastructure is designed around the
  array's aggregate exhaust, not each module individually.

**5. NetworkForge — specify the compute load**

- **What it did:** defined the data-center/neocloud power-quality requirements.
- **Input:** compute density, voltage regulation, harmonic limits, backup
  autonomy.
- **Output:** `neocloud_power_spec.md` — clean, reliable power with 24-hour
  backup autonomy.
- **Worked decision:** the neocloud load is treated as a power-quality
  customer, which drives the choice of inverter and bus architecture.

**6. SystemLens — draw the full loop**

- **What it did:** mapped renewable electricity → electrolyzer → hydrogen
  storage → LightCell generation → data-center load / grid export / fuel
  synthesis.
- **Input:** all prior artifacts.
- **Output:** integrated system diagram and stock/flow model.
- **Worked decision:** the electrolyzer duty cycle (run when renewables are
  cheap) and the LightCell duty cycle (run when they are expensive) are
  complementary if hydrogen storage is large enough.

**7. ThermodynamicsLens — check round-trip efficiency**

- **What it did:** computed electricity → hydrogen → electricity losses.
- **Input:** electrolyzer efficiency, hydrogen storage boil-off, LightCell
  efficiency.
- **Output:** round-trip ~30–40%, lower than batteries but enabling seasonal
  storage and fuel export.
- **Worked decision:** the campus does not try to beat batteries on short-cycle
  efficiency; it competes on duration, fuel production, and dispatchability.

**8. EconomicsCrucible — close the business case**

- **What it did:** modeled revenue streams and capital cost.
- **Input:** power purchase agreements, hydrogen offtake, synthetic-fuel price,
  module capex.
- **Output:** financial model showing break-even requires either high power
  prices or very cheap renewable electricity.
- **Worked decision:** first deployments target locations with stranded
  renewable resources and urgent data-center demand.

**9. SafetyCrucible — manage combined hazards**

- **What it did:** ran HAZOP on hydrogen, high-temperature modules, and fuel
  synthesis.
- **Input:** fuel inventories, operating pressures, site layout.
- **Output:** `hazop_report.md` with fire, explosion, and thermal-runaway
  scenarios plus mitigation.
- **Worked decision:** fuel storage is separated from generation halls by blast
  walls and fire-water zones.

**10. EthicsCrucible — avoid fossil lock-in**

- **What it did:** tested whether early operation on natural gas undermines the
  green-fuel mission.
- **Input:** fuel-transition plan, emissions accounting, offtake contracts.
- **Output:** recommendation — phase out fossil fuels by year five with
  transparent carbon accounting.
- **Worked decision:** investors and customers receive a published transition
  schedule, not just a future promise.

**11. Scales — rank the campus against alternatives**

| Scale | LightCell campus | Gas turbine + battery | Grid renewables + storage |
|---|---|---|---|
| Dispatchability | Very high | High | Depends on grid |
| Fuel flexibility | Very high | Moderate | None |
| Carbon intensity | Low if synthetic | High | Low |
| Modularity | High | Low | Medium |
| Siting flexibility | Medium | Medium | Low |

- **Worked decision:** the campus is positioned as a reliable, low-carbon,
  dispatchable power source for data centers and industrial off-grid loads,
  not as a grid-replacement baseload plant.

### What the decomposition changed

Without MetaForge, the campus would be designed as a scaled-up LightCell
array. WorldForge forced the co-location of generation, fuel, and compute to be
justified by value streams. ThermodynamicsLens showed that electricity → fuel →
electricity is lossy but valuable for duration. EthicsCrucible made the fuel
transition a first-class design constraint.

---

## 4. Danielle Fong's Feynman Method

Beyond the hardware, Fong has articulated a personal problem-solving philosophy
that she calls her "Feynman Method." It is not a MetaForge tool itself, but it
maps closely onto how MetaForge Crucibles and Lenses operate.

### Core principles

1. **Find where entropy is being created and drive it toward zero.** This is
   the thermodynamic version of a Crucible: every inefficiency is a candidate
   for elimination.
2. **Identify the strongest scaling law.** T⁴ radiation, exponential effects,
   and network flows dominate outcomes. The strongest scaling sets the natural
   scale of the solution.
3. **Explore tradeoffs from a new extremum.** New materials, manufacturing,
   or physics can move the feasible frontier. Do not optimize inside the old
   envelope.
4. **Solve the most severe problem first; invert it if possible.** The max-flow
   min-cut theorem applies to energy, economies, and design: the bottleneck
   determines the maximum achievable flow.
5. **Work at the natural scale of the problem.** Some problems can only be
   solved at Wright-Brothers scale (small team, physical courage); others need
   Musk/Sama scale (massive resources, vertical integration).
6. **Think in public.** Sharing complex work invites collaboration and
   surfaces hidden assumptions. The limiting reagent is often inventor time and
   obsession, not secrecy.
7. **Use geometry the way biology does.** Nature solves flow problems with
   folding, curvature, and cellular structures. Fong explicitly applied this to
   the LightCell ceramic recuperator: alumina is stiff, so thermal stress must
   be relieved through curvature.
8. **Most of the hyperdimensional orange is peel.** The frontier is bigger than
   it looks; most apparent tradeoffs are local optima in a much larger space.

### How it maps to MetaForge

| Feynman principle | MetaForge equivalent |
|---|---|
| Drive entropy to zero | ThermodynamicsLens + PhysicsCrucible |
| Strongest scaling | CausalLens + PatternLens |
| New extremum | SourceShelf + MaterialForge |
| Most severe problem / max-flow min-cut | SystemLens + DesignCrucible |
| Natural scale | WorldForge + Scales |
| Think in public | MemoryLoom + ArtifactVault |
| Geometry like biology | MaterialForge + BiologyLens |
| Hyperdimensional orange | AbductionLens + TasteScale |

Fong's method is, in effect, a manual version of MetaForge: decompose the
problem into physical constraints, find the binding constraint, push it with
new tools, and document the reasoning so others can extend it.

---

## Summary: all Fong ideas and their MetaForge breakdowns

### LightCell Sodium-Illuminant Thermophotovoltaic Engine

The decomposition uses ChemForge, EnergyForge, MaterialForge, ModuleForge, and
ProcessForge to generate the design artifacts; uses CausalLens, PatternLens,
SystemLens, and ThermodynamicsLens to inspect structure, causality, and
patterns; subjects the design to EconomicsCrucible, MaterialCrucible,
PhysicsCrucible, and SafetyCrucible; orients it through JusticeCompass,
ResilienceCompass, and SustainabilityCompass; finally, ranks options on
CostScale, EfficiencyScale, FuelFlexibilityScale, PowerDensityScale, and
ResilienceScale.

### LightSail Regenerative Air Energy Storage System

The decomposition uses EnergyForge, MaterialForge, ModuleForge, ProcessForge,
and WorldForge to generate the design artifacts; uses CausalLens, PatternLens,
SystemLens, and ThermodynamicsLens to inspect structure, causality, and
patterns; subjects the design to EconomicsCrucible, MaterialCrucible,
PhysicsCrucible, and SafetyCrucible; orients it through JusticeCompass,
ResilienceCompass, and SustainabilityCompass; finally, ranks options on
CostScale, DurabilityScale, EfficiencyScale, and ResilienceScale.

### Portable Dyson Sphere and Synthetic-Fuel Power Campus

The decomposition uses ChemForge, EnergyForge, InfrastructureForge, ModuleForge,
NetworkForge, and WorldForge to generate the design artifacts; uses CausalLens,
PatternLens, SystemLens, and ThermodynamicsLens to inspect structure, causality,
and patterns; subjects the design to DesignCrucible, EconomicsCrucible,
EthicsCrucible, PhysicsCrucible, and SafetyCrucible; orients it through
JusticeCompass, ResilienceCompass, and SustainabilityCompass; finally, ranks
options on CarbonScale, CostScale, ReliabilityScale, and ScalabilityScale.

### Feynman Method

The method maps onto MetaForge as: ThermodynamicsLens and PhysicsCrucible for
entropy minimization; CausalLens and PatternLens for scaling laws; SourceShelf
and MaterialForge for new extremums; SystemLens and DesignCrucible for
bottlenecks; WorldForge and Scales for natural scale; MemoryLoom and
ArtifactVault for thinking in public; MaterialForge and BiologyLens for
biological geometry; AbductionLens and TasteScale for exploring the high-
dimensional frontier.

---

## Sources

- LightCell Energy official website, https://www.lightcellenergy.com/
- LightCell Energy news, https://news.lightcellenergy.com/
- Fong, Danielle. "Building portable Dyson spheres — lightcell energy,
  captain’s log," November 20, 2025.
- Fong, Danielle. "Danielle's Feynman Method," June 1, 2026.
  https://daniellefong.com/
- Axios Pro Rata / Climate Deals: "LightCell raises $13 million Series A led by
  Dustin Moskovitz," December 8, 2026.
- U.S. Patent 12,603,600: "Apparatus and methods for efficient conversion of
  heat to electricity via emission of characteristic radiation." Inventors:
  Fong, Crane, Fong, Mapel. Assigned to LightCell Inc., April 14, 2026.
- U.S. Patent 12,494,732: same title, December 9, 2025.
- U.S. Patent 12,136,898: same title, November 5, 2024.
- Wikipedia contributors, "Danielle Fong," *Wikipedia*.
- Wikipedia contributors, "Compressed air energy storage," *Wikipedia*.
- Wikipedia contributors, "Thermophotovoltaic energy conversion,"
  *Wikipedia*.
- Holt, David. "Reaching for the moon." *Progress Media*, October 2014.
- CBC News. "Nova Scotia to test potentially revolutionary energy storage
  technology," July 29, 2014.

~ SteadyAnchor
