# EveSynapse

EveSynapse is a lightweight and fast, yet comprehensive and powerful
all-in-one EVE Online companion: character sheets, market, fitting,
intel, industry, and more. It is built on CCP's ESI API with EVE SSO
login, and written in Go.

It is a ground-up rewrite of the original 2013 EveSynapse, a project
by natemsz, element, and j0ker. Development is very active.

There is a hosted version at [evesynapse.app](https://evesynapse.app),
with a demo using sample characters so you can look around before
signing in. You are equally welcome to install EveSynapse on your own
machine, or run it as a service for your corporation or alliance,
including restricting who may sign up.

## Guiding principles

- **Depth and variety both.** We don't sacrifice depth for variety. We spend the extra time to do both.
- **Accurate data is the altar.** Prices come from EveSynapse's own
swept orders and stored estimates, with a clearly labeled outside
fallback only where our own data has a gap, and an honest gap where
there is no sound figure. We do our own math.
- **Fresh data, fast pages.** What a user is looking at stays fresh, and
the user experience does not degrade to save calls or CPU. Work is
precomputed at ingest, never at render, and every page reads a bounded
set of rows.
- **Lightweight without compromise.** Lean, fast, efficient, and
scalable, without compromising features, power, or security.
- **Inspired, never copied.** Another tool can inspire a feature.
EveSynapse's version ships only if it is better, faster, smarter, or
more integrated than the one that inspired it.
- **Every instance stands on its own.** The swarm is an accelerator
where present, never a crutch. An instance budgets its own calls and
serves its users by itself.
- **Intel does not guess.** An invented claim filed as fact can move a
fleet; a missed claim is only missing data. Precision comes before
recall.

## What it does

* A customizable home of widgets over every linked character, with a
  briefing of what needs attention.
* Pilot pages: character overview, skills and skill plans, assets,
  wallet, orders, contracts, mail, calendar, contacts, killmails,
  and profit tracking with per-item and per-blueprint figures.
* The fitting workbench, saved loadouts, and a public loadouts
  browser.
* Industry: blueprints, jobs, the build planner, mining ledger, and
  planetary industry with a PI planner.
* Market tools over EveSynapse's own swept data: the market browser,
  spread scanner, trends, LP store browser, baskets, trade ideas,
  tradefinder, top stations, restock planner, appraisal, and the
  item browser.
* Corporation pages, doctrines, ship replacement, and a Discord bot
  that gives roles from in-game standing.
* Intel: a killboard, battle reports from your combat logs
  matched to their killmails, a d-scan parser, intel channels whose reports
  are parsed and synthesized into a feed, pilot workbenches, and a
  map with your intel laid over it.
* Notifications in the top bar and by browser push, on a cadence
  that follows how active an account is.

The full inventory is on the [Features](Features) page.

## Run your own

* [Installation](Installation): get the binary or build it, run the
  setup script, and start the service.
* [Configuration](Configuration): the settings that matter, who may
  sign up, and how character linking asks for permissions.
* [Updating](Updating): one-command signed updates, and how release
  signing works.
* [Notifications](Notifications): browser push, installing the site
  as an app, and the Android app.
* [Discord](Discord): connecting accounts and running the bot in a
  corporation or alliance server.
* [Swarm Cache](Swarm-Cache): how self-hosted instances share public
  data with signed, spot-checked entries.
* [Security](Security): token encryption, keeping the key off the
  machine, and backups.
* [Roadmap](Roadmap): where the project is going, version by version.

[Architecture](Architecture) shows how data moves and how the code is
organized. [Code Layout](Code-Layout) lists every package, and
[Configuration](Configuration) has the complete settings table.

Contact: nate@evesynapse.app, or in game as Burzrujat.
