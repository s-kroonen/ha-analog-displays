# Idea Research: Analog Displays, scope reset

- **Slug**: analog-displays
- **Created**: 2026-12-28
- **Evidence confidence (overall)**: medium

## Users & Demand

- One known user: the owner, with one board. Stated wants: UI editing, HACS installation on other
  systems, published diagrams and configs. [source: intake.md] (confidence: high)
- Observed use is low. The owner's installation has one preset with four 3D-printer temperatures,
  all unavailable, and no buttons, so the meters show nothing. It has been in that state since
  setup on 2026-09-09. [source: the owner's Home Assistant, read 2026-12-28] (confidence: high)
- Demand from others is unproven: releases 0.1.0 and 0.1.1 have 2 and 1 downloads.
  [source: GitHub releases API] (confidence: high)

## Prior Art

- Internal: version 0.1.1 is released and installed; 0.1.2 is on `main`, not released. It adds
  per-meter trim and pre-filled edit forms. [source: `CHANGELOG.md`, GitHub releases]
- External: people build one-off physical gauges for Home Assistant with an ammeter on ESP32 PWM, a
  stepper, a servo or a DAC. [source: search results for the threads and articles under Sources]
- No integration was found that drives physical gauges from any sensor with switchable views. HACS
  results for "gauge" were almost all dashboard cards. [source: two web searches, not exhaustive]
  (confidence: medium)

## Market & Context

- The logic is small without an integration: a dropdown helper and one automation can hold several
  views, scale the values and write four numbers. Unit conversion, colour by value and outage
  warnings would be extra templates. [ASSUMPTION: sketched, not built] (confidence: medium)
- HACS lists AppDaemon apps, dashboards, integrations, Python scripts, templates and themes as
  repository types. Blueprints are not in the list, so an automation cannot be the HACS deliverable.
  [source: HACS docs, via search result] (confidence: medium)

## Data & Constraints

- Hardware: ESP32 DevKit V1, four 10 mA meters on PWM through 330 ohm resistors, one addressable
  LED strip. [source: `spec.md` section 10; the owner's ESPHome config]
- The current firmware already exposes what the integration needs: four numbers and four lights.
  [source: the owner's ESPHome config]
- Firmware defect: the four LED segments are 0-1, 1-2, 2-3 and 3-4. ESPHome counts both ends, so
  neighbouring segments share an LED. [source: ESPHome partition docs, via search result]
- The firmware has no button inputs. A manual override on the board itself needs new wiring.
  [source: the owner's ESPHome config]
- Live data exists for energy, electricity price and climate. The 3D printer is offline.
  [source: the owner's Home Assistant, read 2026-12-28]
- Size on `main`: 5,138 lines of Python and 4,978 lines of tests (237 test functions). The optional
  firmware generator and its wizard helper are 725 lines, plus their steps in the 1,465-line
  configuration flow. [source: `wc -l`; the tests were not run for this research]
- Views switch by a select entity, services or bound buttons. Nothing switches them automatically;
  a user automation could, but no rule exists for how long a manual choice holds.
  [source: `select.py`, `services.yaml`, `buttons.py`]
- Buttons can already cycle views or jump to one, bound to any `binary_sensor` or `event` entity.
  [source: `buttons.py`]
- Views do not rotate by time: there is no duration per view and no setting to leave a view out.
  [source: `controller.py`, `const.py`]
- A unit belongs to a view's use of a display, not to the display itself. A value that cannot be
  converted holds the needle; with no unit set, any value is accepted as it is. There is no strict
  or loose setting per display. [source: `models.py`, `units.py`, `controller.py`]
- Indicator LEDs already work through any `light` entity, so the LED type is a firmware choice. The
  firmware generator can produce direct RGB pins and addressable LEDs. [source: `models.py`,
  `yaml_gen/spec.py`]
- The README describes the wiring in text; there is no diagram. [source: `README.md`]
- The repository has its own CI but not dev-standard, which the owner requires for publishing.
  [source: `.github/workflows/`; intake.md]

## Evidence Against the Idea

- For one board with fixed views, an integration is far more code than the problem needs: about
  5,100 lines against an automation of tens of lines.
- The code outran its use. Statistics, buttons, a firmware generator and colour gradients exist,
  while no preset with working data does.
- Each Home Assistant release can break a custom integration, and one person maintains it.
- The owner asks for "simple"; the original brief aimed for a general product with a backlog of
  LCD output, more boards and generic firmware.

## Gaps & Open Questions

- [NEEDS CLARIFICATION: how many LEDs sit behind each meter]
- [NEEDS CLARIFICATION: whether the meters read correctly across their range; not measured]
- [NEEDS CLARIFICATION: what is printed on the meter faces, and how one face serves several views]

## Sources

Forum and article pages were read as search results only, not fetched
([UNVERIFIED — fetch skipped]).

- https://github.com/s-kroonen/ha-analog-displays (host: github.com, policy: allowlisted)
- https://github.com/s-kroonen/dev-standard (host: github.com, policy: allowlisted)
- https://www.hacs.xyz/docs/use/repositories/type/ (host: www.hacs.xyz, search result only)
- https://esphome.io/components/light/partition/ (host: esphome.io, search result only)
- https://community.home-assistant.io/t/analog-gauge-dashboard/986446 (search result only)
- https://community.home-assistant.io/t/old-barometer-converted-to-car-battery-indicator/571530
  (search result only)
- https://hackaday.io/project/195835-solar-power-gauge (search result only)
- https://hackaday.com/2024/11/25/e-ink-screen-combined-with-analog-dial-is-epic-win (search result
  only)
