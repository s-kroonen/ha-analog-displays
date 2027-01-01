# Decision: Analog Displays, scope reset

- **Slug**: analog-displays
- **Decided**: 2026-12-28, by the owner
- **Verdict**: go
- **Artifacts reviewed**: intake.md | research.md | problem.md | concept.md

## Scorecard

| Criterion | Rating | Justification |
|-----------|--------|---------------|
| Problem validity | adequate | The board exists and shows nothing useful; one user, who is also the owner. |
| Evidence strength | adequate | Code, configuration and live state were read directly. External prior art comes from two searches. Demand beyond the owner is unproven, which fits a personal project. |
| Value vs. inaction | adequate | Without this the board stays empty while the integration still needs upkeep. |
| Feasibility / appetite | strong | Most of the core exists with tests; view control and display units are bounded additions. |
| Strategic fit | adequate | Follows the owner's dev-standard process; the repository still has to adopt it. |
| Risk posture | adequate | Main risk is building more before using it; the order in concept.md puts daily use first. The meters' accuracy across their range is not measured. |

## Verdict & Rationale

**Go**, with Option B: keep the integration, trimmed. Editing through the UI and installing through
HACS are goals that firmware plus an automation cannot meet, and a rewrite would delay a working
board for code that already exists. The project is built for the owner first; others may use it.

## If needs-clarification

Not applicable.

## If go — Handoff to `/speckit-specify`

- **Problem**: the owner's four-meter board shows nothing useful, and what it shows must be easy to
  change, follow the situation and be repeatable on another Home Assistant system.
- **Chosen approach**: Option B, in the order set in `concept.md`. View control and display units
  each get their own spec.
- **In scope**:
  - Energy, electricity price and climate views on the owner's board.
  - A view cycle with a time per view and the choice to leave a view out.
  - Views called by a button on the board or by Home Assistant, including one specific view. The
    view stays for its set time, then the cycle resumes, with an optional hold. The last request
    wins.
  - A unit and scale per display. Strict fixes both; loose accepts any value with a scale per view.
  - Indicator LEDs through any Home Assistant light.
  - All of these settings in the UI.
  - Published wiring diagram, reference firmware config for direct RGB and addressable LEDs, guide.
  - Adoption of dev-standard in this repository.
- **Out of scope**: the e-ink or OLED label (later, not to be blocked), features for hypothetical
  users, unowned boards, the default HACS store, Node-RED configuration, flashing from Home
  Assistant, response curves, generic firmware, rewriting working parts. Conditions that call a
  view stay in Home Assistant automations.
- **Success metrics**: 4 of 4 meters live for four weeks; at least 3 views with live data; sensor
  and scale changes through the UI only; the owner's own setup from scratch, during the build and
  as the final test; automatic cycle with a working override; a second system set up from the
  published docs only.
- **Carried-forward open questions**:
  - How a hold is started and released.
  - How many buttons the board gets and what each one does.
  - What gets printed on the meter faces; they are still blank.
  - How a reader knows which view and scale is active.
  - Direct RGB or addressable LEDs on the owner's board, and how many per meter; none are fitted
    yet.
  - Whether the reference config replaces the firmware generator.
