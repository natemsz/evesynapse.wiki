# Roadmap

The general direction, version by version. Themes only: no dates
are promised, and plans can move as the work teaches us more.

## The goal

EveSynapse is being built into the most complete EVE Online
companion we know how to make. Full feature parity with the
established companion apps is the floor, not the ceiling, and on
top of that an intelligence dashboard that turns raw reports
into a picture you can act on. One integrated system, never a
patchwork of disconnected tools.

## The 0.7 line (current)

The 0.7 line is breadth: most of the planned feature set has
landed in it. Many characters under one account, the widget
home, mail and calendar, industry and PI, corporation tools,
the profit pages, the intel system with the Axon companion app,
the swarm cache, and signed releases with one-command updates.

* **0.7.1.0** is the current release: a reorganized navigation for
  the market and finance pages, demo profit charts that render in
  full, and LP store requirements shown as item icons with price
  tooltips.

Still ahead in this line: a fitting shakedown ahead of the
Fractured Skies expansion; intel completion, meaning deeper
correlation and synthesis, the local residue tagger, and the
pass that folds every intel component back into the map as
layers; the freshness program, keeping warming cycles on the
one-minute schedule with the viewed-data promise intact; market
history and alerts finished out; more home widgets; and the
signup starting layout.

## 0.8: Advanced Market Tools

Version 0.8.0.0 completes the Advanced Market Tools set, all of
it reading one stored stat pack: trend surfaces and volatility
screens, the dynamic tree market browser, baskets as tracked
positions, profit tracking with source attribution and
corporation rollups, a change feed with price alerts, the LP
store browser with ISK-per-LP, and the repricer. A versioned
public read API over the stored aggregates may follow.

## 0.9: Advanced Management Toolset

The corporation and alliance counterpart to the market update:
a complete management suite built to replace the aging
self-hosted corp platforms, and to eclipse them.

* Corporation and alliance management refined end to end:
  doctrines, SRP, groups, fleet operations, alliance-facing
  pages, and Discord role automation.
* Upwell structure fitting in the workbench.
* A migration importer from the incumbent corp platform. It
  carries only what ESI cannot re-supply: which characters
  belong to which member, groups and roles, Discord user
  mappings, op calendar entries, and member notes, with refresh
  tokens carried on the self-host path only. Doctrines, fits,
  and SRP history follow as adapters. Passwords and ESI-synced
  data are never migrated; ESI re-supplies them.
* A module builder for self-hosters: pick modules from a
  checklist and the tool resolves the dependency closure and
  produces a build with only what your group runs.

## Local Data Relay / Privacy Mode

For pilots who want the companion without handing custody of
their data to a server, a privacy mode built around a local
relay is on the roadmap. The shape of it is still being settled.

## 0.8.5: Notifications, and the recorded backlog

Version 0.8.5 is the notifications pass: richer kinds, better
grouping, and finer control over what reaches you and when,
across in-app, Discord, email digests, and desktop
notifications. The briefing deck gains more sources, among them
trending fits, doctrine changes, and wallet milestones.

The rest of the recorded backlog rides the same release:

* Skill-plan optimizer: remap, implant, and accelerator search
  over real stored attributes and clone sets.
* The route planner and threat map finished as one drawn
  surface.
* Item compare, an item browser list view, abyssal contract
  search sliders, moon mining tax, and a mining and gas
  operation dashboard.
* A browsable, categorized public fits page with ratings.

## Recorded, not yet assigned to an update

* A general AI agent over stored data.
* Russian and Chinese localization, each translated by a top
  model and verified by a different top model.

## 1.0

Version 1.0 is the first full public release: a feature-complete
companion built around the customizable widget home for many
characters under one account, with the full personal and
corporation feature set in place.

Self-hosting stays a first-class path at every step: signed
releases, one-command updates, and the swarm cache for instances
that want to share public data.

## Beyond 1.0

* **1.2** brings wormhole chain mapping.
