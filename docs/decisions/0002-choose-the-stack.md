# 0002: Choose the stack

- **Status**: proposed
- **Date**: 2027-01-01
- **Deciders**: s-kroonen
- **Issue**: AD-1

## Context and problem

Analog Displays exists as a Home Assistant custom integration in
`custom_components/analog_displays`. This record states the stack in use, as dev-standard asks. The
owner's assessment chooses to keep the integration, trimmed.

## Decision drivers

- Principles in `CONSTITUTION.md` (tests, security, small and simple).
- Editing through the Home Assistant UI and installation through HACS.
- The installation links to `custom_components/analog_displays`, and HACS expects that path.

## Options considered

- Firmware plus one automation: the least code, without UI editing or HACS installation.
- Keep the integration, trimmed: meets the goals and reuses tested code.
- Rewrite the integration: delays a board in daily use.

## Decision

Python and Home Assistant: a custom integration, installed through HACS.

- Dependencies: uv with `uv.lock`; development tools in `[dependency-groups]`.
- Home Assistant comes in through `pytest-homeassistant-custom-component`, which pins it. The
  package `homeassistant` is never listed.
- Development tools: `ruff`, `mypy`, `pytest`, `syrupy`, `pre-commit`.
- Python 3.13 for local work; the test matrix also covers Python 3.14.
- Build output: a zip of the integration folder, not a wheel.

## Reversibility

- **Door**: one-way.
- **How to undo it**: another form (firmware and automations) means removing the integration and
  rebuilding the configuration of each installation.

## Evidence

- [Assessment research](../../.specify/assessments/analog-displays/research.md)
- [Assessment decision](../../.specify/assessments/analog-displays/decision.md)

## Consequences

When accepted: update `CONSTITUTION.md` (Project Constraints) and `AGENTS.md` (sections 7 and 8).
