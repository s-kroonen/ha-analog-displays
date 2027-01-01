# Problem Definition: Analog Displays, scope reset

- **Slug**: analog-displays
- **Created**: 2026-12-28
- **Inputs used**: intake.md, research.md, owner answers and additions (2026-12-28)

## Problem Statement

The owner has a board with four analog meters that should show the state of the home at a glance,
and it shows nothing useful. What the meters show must be easy to change often and must follow the
situation, and the result must be repeatable on another Home Assistant system.

## Affected Users & Stakeholders

- **Users**:
  - **Owner at home**: reads the board and changes what it shows.
  - **Owner on another installation**: installs the same thing again without copying files by hand.
  - **Other makers**: may use it as published. Welcome, but the project is not designed around them.
- **Stakeholders**:
  - **Owner**: decides scope, merges every change, maintains it alone and wants to learn from it.

## Goals

In order of priority; a lower goal never delays a higher one.

1. The owner's board shows energy, electricity price and climate, and is in daily use.
2. Sensors, scales and colours change through the Home Assistant UI.
3. The view changes by itself, and a button on the board or Home Assistant can change it too,
   including to one specific view. The user sets how long each view stays and which views take part
   in the automatic cycle. A requested view stays for its set time and then the cycle resumes,
   unless the user chooses to hold it. When requests compete, the last one wins.
4. It installs through HACS on another Home Assistant system.
5. Everything needed to build the board again is published: wiring diagram, firmware config, docs.
6. Each display has its own unit, and the user chooses whether it is strict or loose. Strict
   fixes both the unit and the scale printed on the face, because the face cannot change. Loose
   accepts any value with a scale per view; a face with two units is loose.
7. Indicator LEDs can be wired the way the builder wants: direct RGB pins, addressable, or anything
   else Home Assistant sees as a light.
8. It stays small enough for one person to understand and maintain.

## Non-Goals

- Features for hypothetical users, or support for boards the owner does not have.
- Entry in the default HACS store; installing as a custom repository is enough.
- Response curves and generic firmware (from the backlog in `spec.md`).
- For now: an e-ink or OLED label that shows each display's unit and scale. The owner may add it
  later, so today's choices should not block it.
- Compiling or flashing firmware from Home Assistant.
- Node-RED flows as a way to configure the board.

## Success Metrics

- Meters showing live data: 4 of 4 for four weeks in a row (baseline: 0 of 4).
- Views configured with live data: at least 3, energy, price and climate (baseline: 0).
- Changing a sensor or scale: UI only, no YAML edit and no flashing (baseline: possible in 0.1.1).
- Automatic view changes with a working manual override: yes (baseline: no).
- A second Home Assistant system set up from the published docs only: yes (baseline: not tried).
- The owner sets up the board from scratch through the UI, during the build and again as the final
  test, to find what automated UI tests miss: no blocking problem left (baseline: not done).
- Qualitative: the owner can explain every part of the code.

## Cost of Inaction

The board stays on the wall without information, and the integration still needs upkeep with each
Home Assistant release.

## Open Questions

- [NEEDS CLARIFICATION: how a hold is started and released: a setting per view, a button action, a
  Home Assistant action, or a combination]
- [NEEDS CLARIFICATION: how many buttons the board gets and what each one does]
- [NEEDS CLARIFICATION: how a reader knows which view and scale is active: LED colour, printed
  scales or both]
- [NEEDS CLARIFICATION: what gets printed on the meter faces; they are still blank]
- [NEEDS CLARIFICATION: direct RGB or addressable LEDs on the owner's board, and how many per meter;
  no LEDs are fitted yet]
