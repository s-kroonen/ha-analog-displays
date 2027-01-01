# Idea Intake: Analog Displays, scope reset

- **Slug**: analog-displays
- **Created**: 2026-12-28
- **Source**: repo paths `spec.md` and `README.md`; pasted text (owner's messages, 2026-12-28)
- **Type**: exploration

## Idea (as captured)

The owner's opening question:

> i want to continue with the display board intergration but lets start be deciding if it stays a
> intergration or just a esphome config and automations

On the lighter alternative:

> even then i could make a automation or node red config where we get multiple outputs on the
> displays

On how to proceed:

> we need more research first and record the actual goal of this project the scope and everything

On the goal:

> kind of all because i want to learn but keep it simple, have my own board and publish the
> diagrams the configs and everything to my repos and want to be able to install it via hacs on
> other homeassistant installs. its not made for others but i do want others to be able to use it.
> also note we need to use our spec kit if we want to publish our things

Answers to set questions:

- What the meters show: energy now, electricity price, climate; "other data too but these mainly".
- How the view changes: automatic, with manual override.
- How often sensors, scales or colours change, and where: often, through the UI.

The owner's additions after reading the first assessment (2026-12-28):

> views get triggered by either buttons on the displayboard or by homeassistant including for a
> specific view. all these settings are in the config so a user can change how long each view stays
> and also if views appear at all in automatic. each display has their own unit these are either
> hard limits if the user only wants to display what the unit can or loose where a value can be sent
> to the display regardless of what unit. in the future i might add a e ink display or oled that
> shows the units and scale of each display so it becomes fully dynamic. again settings in a config a
> uses can choose to setup their leds any way they want a single rgb direct pins an addressable or
> something completely different, for me ill go with either rgbs direct or addressable. then i think
> a intergration still fits best right, record all this and i have some more things for the scope
> and configuration

The owner's answers on holding a view, competing requests and hard limits (2026-12-28):

> 1. hold option 2. last request wins 3. yes both face cant change. but a face could have two units
> for instance that would mean a loose unit

## Restated

A board with four moving-coil meters and an indicator LED strip shows Home Assistant data. The
owner wants to settle what the project is for and how far it goes before continuing, including
whether a custom integration is still the right form.

## Origin & Context

- **Raised by**: the owner, who is also the only developer.
- **Trigger**: resuming the project after the last code change on 2026-09-10. A first version was
  built from `spec.md` between 2026-09-06 and 2026-09-10, before the dev-standard process was used
  in this repository.

## First-Glance Unknowns

- Is a custom integration justified over firmware plus one automation?
- Which parts of the existing code serve the goal, and which do not?
- What decides the view automatically, and how long does a manual choice hold?
