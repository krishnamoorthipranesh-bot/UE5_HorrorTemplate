# PARANORMAL: THE UNKNOWN — Game Development Plan

> Original horror-investigation game concept built on the UE5 horror-template foundation. This document defines the first implementation milestones; it does not claim that playable features are already implemented.

## Core direction

- **Genre:** First-person paranormal investigation and atmospheric survival horror.
- **Platforms:** Windows first; mobile is a later adaptation target, not a promise of a direct UE5 mobile port.
- **Presentation:** Night-time hospital compound, realistic materials, restrained lighting, rain, distant ambience, and environmental storytelling.
- **Player fantasy:** Explore, observe, collect evidence, solve environmental puzzles, and make choices that affect the outcome.
- **Horror style:** Suspense, sound, lighting, uncertainty, and a mysterious humanoid presence. Avoid graphic violence.

## Opening sequence — The Hospital

1. The player arrives outside an isolated hospital at night.
2. The hospital is visible beyond a secure perimeter wall and metal fence.
3. A single entrance gate is the clear route into the compound.
4. Exterior lights flicker intermittently; rain, wind, and distant building sounds establish the atmosphere.
5. A parked investigation van acts as the starting point for equipment and mission briefings.
6. The player approaches the gate, opens it, and enters the courtyard.

## Environment requirements

- Enclosed compound with clean white boundary walls and a white-tiled entry/courtyard area.
- Weathered hospital facade with believable concrete, glass, paint, and damp surface materials.
- Metal gate built around real hinge pivots, with a visible handle and smooth open/close interaction.
- Hospital doors with side-mounted hinges, handles, collision, and usable interaction prompts.
- Flickering streetlights with controlled timing; avoid excessive flashing.
- Rain, puddles, wet-surface reflections, fog used sparingly, and distant ambience.
- Investigation van with a readable silhouette, doors, interior equipment area, and practical lighting.

## Investigation gameplay

The first playable investigation loop should support:
- Pick up, inspect, and store investigation equipment.
- Use a flashlight, camera, audio recorder, EMF-style reader, and temperature reader.
- Record observations in a journal and connect clues to objectives.
- Interact with doors, switches, notes, and environmental objects.
- Receive clear interaction feedback without covering the environment with large UI panels.
- Save progress at safe checkpoints.

## Entity and tension design

- A mysterious humanoid entity is introduced through distant silhouettes, audio cues, environmental changes, and brief appearances.
- Its behaviour should be readable and fair: investigate sounds, move between designated areas, and create opportunities for the player to hide or leave.
- Keep encounters suspenseful rather than graphic.
- Difficulty should increase through level design and clue complexity, not unavoidable surprise events.

## Story structure and endings

- Build the story as chapters so the overall 10+ hour target can be developed and tested incrementally.
- Player discoveries and major decisions update a persistent evidence/choice record.
- Plan multiple endings based on evidence gathered and important decisions.
- Do not lock an ending based on a single easily missed clue; provide understandable feedback through the journal.

## First implementation milestones

### Milestone 1 — Project foundation
- Confirm the Unreal Engine version and restore/open the actual Unreal project descriptor.
- Identify the existing player character, interaction system, AI, maps, and input setup.
- Preserve working template systems and document any changes before modifying them.

### Milestone 2 — Exterior vertical slice
- Create the hospital approach, perimeter wall, tiled courtyard, fence, and gate.
- Implement correctly pivoted gate and door interactions with handles and collision.
- Add the van blockout, lighting, rain, and a performance-scalable atmosphere.

### Milestone 3 — Investigation loop
- Add equipment interaction, evidence recording, objective tracking, and a first short investigation.
- Add save/checkpoint behaviour and basic accessibility settings.

### Milestone 4 — Entity encounter
- Add a non-graphic, suspense-focused entity state machine with patrol, investigation, pursuit, and disengage states.
- Tune its perception and movement so encounters are fair and testable.

### Milestone 5 — Story expansion
- Add chapter progression, persistent choices, evidence gates, and multiple endings.
- Expand environments only after the vertical slice is stable.

## Performance and quality gates

- Profile on the intended minimum PC before adding expensive effects.
- Provide scalable shadows, reflections, post-processing, fog, and texture settings.
- Keep collision and interaction logic reliable before polishing visual effects.
- Test keyboard/mouse and controller on Windows; evaluate touch controls separately for any future mobile build.
- A feature is complete only after it is implemented in the project and tested in a playable build.

## Current repository limitation

The repository currently exposes documentation and demo screenshots, but no Unreal project descriptor, Content assets, or Config directory in its visible Git tree. The actual Unreal project source is required before Blueprint/C++ gameplay systems or maps can be safely modified. This plan is the first project-specific development artifact, not a playable build.
