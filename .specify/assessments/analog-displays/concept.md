# Concept: Analog Displays, scope reset

- **Slug**: analog-displays
- **Created**: 2026-12-28
- **Recommended option**: Option B — Keep the integration, trimmed

## Options

### Option A — Firmware plus one automation

- **Sketch**: Remove the integration. A dropdown picks the view; one automation scales the values
  and writes them to the meters.
- **Appetite**: small (days).
- **Trade-offs**: Wins: least code and least upkeep; easy to understand. Sacrifices: scales and
  sensors are edited in YAML, and HACS cannot install it. Fails goals 2 and 4.
- **Rabbit holes**: unit conversion, colour by value and outage handling grow back as templates.

### Option B — Keep the integration, trimmed

- **Sketch**: Keep the working core: views, scaling, outage handling, LED colours and UI editing.
  Get the owner's board into daily use first. Then add a view cycle with a time per view and the
  choice to leave a view out, views called by a button or by Home Assistant with an optional hold,
  and a strict or loose unit and scale per display. Publish a reference firmware config and wiring
  diagram with direct RGB and addressable LED variants.
- **Appetite**: small for a board in daily use; medium for the whole concept.
- **Trade-offs**: Wins: meets every goal and reuses tested code. Sacrifices: remains a few thousand
  lines to maintain. Whether the firmware generator can go is open: it already covers both LED
  variants.
- **Rabbit holes**: automatic views growing into a second automation engine; adopting dev-standard
  on existing code.

### Option C — Rewrite the integration smaller

- **Sketch**: Start again with only the features in the goals.
- **Appetite**: medium (weeks).
- **Trade-offs**: Wins: the smallest code that meets the goals, and the most learning. Sacrifices:
  rebuilds what works and delays the board again.
- **Rabbit holes**: rediscovering edge cases that the current tests already cover.

## Recommendation

**Option B**, which the owner supports (2026-12-28). UI editing and HACS installation are stated
goals, and Option A cannot meet them. Option C delays the first goal, a board in daily use, for code
that already exists. "Simple" is met by trimming, and by adding nothing the goals do not name.

Proposed order, each step useful on its own:

1. **Use it**: release 0.1.2; the owner sets up the energy, price and climate views from scratch
   in the UI. No LEDs are fitted yet, so the LED segments are fixed when they are.
2. **Adopt dev-standard** in this repository.
3. **View control**: the cycle, time per view, hold, and views called by button or Home Assistant
   (last request wins), specified through `/speckit-specify`.
4. **Display units**: a unit and scale per display, strict or loose, as its own spec.
5. **Publish the build**: wiring diagram, reference firmware config for both LED variants, guide.
6. **Trim**: decide whether the reference config replaces the firmware generator, then remove
   what is not used.

The owner repeats the setup from scratch while the steps are built and once more at the end. A
setup made by an agent is for testing only and does not count as that test.

First layout, accepted by the owner:

| View | Meter 1 | Meter 2 | Meter 3 | Meter 4 |
|---|---|---|---|---|
| Energy | Solar power | Grid import | Grid export | Solar energy today |
| Price | Price now | Next hour | Today's average | Position in today's price range |
| Climate | Indoor temperature | Outdoor temperature | Humidity | Wind |

## Out of Scope (for the recommended option)

- Everything under Non-Goals in `problem.md`.
- The e-ink or OLED label (later), other new display types, boards or colour modes.
- A rewrite of parts that work.

## Assumptions to Validate

- The integration drives the real meters correctly; only its configuration is empty.
- Four weeks of use will show which existing features (statistics, buttons, gradients) are needed.
- Nobody else depends on the firmware generator.
- The integration only needs to cycle views and accept a request for one. Conditions such as "while
  printing" stay in ordinary Home Assistant automations that call a view.
- dev-standard's Python profile fits a Home Assistant integration. Its defaults assume a `src`
  folder and a wheel build, which this repository does not have.
