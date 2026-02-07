# MattPack 1.21 — Politicraft Edition

## Overview
- Fork of MattPack tailored for multiplayer servers with a primary focus on redstone debugging clarity.
- Intentional design choice: ores (stone/deepslate variants) remain visually muted and unobtrusive. Mining readability is not a goal.
- Emphasis is on unambiguous identification of redstone components, states, and utility blocks used in contraptions.

## Guiding principles
- Prioritize quick scanning and state recognition for redstone circuits in survival/creative multiplayer.
- Maintain MattPack’s clean, minimal aesthetic—avoid noisy textures or heavy outlines except where they explicitly aid clarity.
- Preserve vanilla semantics: do not change block behavior or model shapes beyond readability improvements.

## Current features (from this fork)
- Redstone
  - Distinct redstone dust visuals (dot/line), dedicated models for power levels (0–15).
  - Custom comparator/repeater, lamp, torch, and redstone glyph font support.
- Utility blocks
  - Clearer cauldron contents/levels (water, lava, powder snow), composter level textures.
  - Directional cues for dispensers/droppers and visible hopper internals.
- Blocks
  - Clean wool palette; glass clarity maintained.
- UI/Font
  - Bitmap font mapping for a redstone glyph at U+EFF5 (misc/redstone.png) used in item names (e.g., music discs).

## Non-goals
- Mining assist: Ore visibility vs stone/deepslate is intentionally muted to reduce noise in redstone work.

## Planned refinements (safe for multiplayer)
- Comparator vs Repeater differentiation
  - Reinforce texture shapes/symbols to make them unmistakable at a glance (powered/unpowered).
- Redstone wire state readability
  - Ensure crossings, dots, and edge connections remain legible; numerals or distinct tone per power level are already present via models.
- Directionality on interactives
  - Subtle side markers for observer/dispensers/droppers/hoppers without clutter (keep within MattPack style).
- Glass/ice family
  - Keep glass minimal; ensure tinted glass and ice/packed/blue ice aren’t misread in contraptions.
- Stone family micro-patterns (optional)
  - Maintain muted ores; only adjust base stones minimally if they cause redstone layout confusion in certain builds.

## Language overrides (optional)
- Add short, subtle clarifiers for high-confusion components in tooltips, e.g.:
  - Repeater [Delay], Comparator [Compare]
  - Glass [Transparent], Tinted Glass [Tinted]
  - Piston [Push], Sticky Piston [Sticky]
- These are non-invasive and can help teammates communicate blocks in multiplayer.

## Repository structure (key paths)
- assets/minecraft/textures/block/*
- assets/minecraft/models/block/*
- assets/minecraft/blockstates/*
- assets/minecraft/lang/en_*.json
- assets/minecraft/font/default.json

## Install
Just do this
## Changelog
- Initial documentation added for Politicraft Edition priorities and constraints.
