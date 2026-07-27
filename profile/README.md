<img src="https://raw.githubusercontent.com/Bobi-Labs/.github/main/profile/assets/banner.png" alt="Bobi Labs, an independent product studio" width="100%">

**An independent product studio run by [Matthew Barta](https://github.com/AngeredBees).**
Sixteen years of product management, now writing the code as well as the spec.

The work is usually the system a team knows it needs and never gets to. The ops platform. The internal tool. The thing that finally replaces a spreadsheet nobody trusts anymore.

Cadence follows the work: two week sprints where the shape is clear, longer arcs where it is not. What does not move is that each one ends with something running.

## Open source

### [work-tracker-free](https://github.com/Bobi-Labs/work-tracker-free)

`MIT` · `TypeScript` · `Next.js` · nothing to sign into

A task board that runs entirely in your browser. No account, no server, no network. The privacy claim is enforced rather than promised: the app ships a content security policy that blocks outbound connections, so it cannot phone home even by accident.

Board and list views, a deliverables tab for tracking what actually shipped, markdown descriptions, quick-add parsing that turns `fix invoice !high #bug due:fri` into a filed card, JSON import and export, and a File System Access adapter that writes changes straight to a file on disk, so a board can live in a synced folder or a git repo.

Live at **[bobilabs.dev/worktracker](https://bobilabs.dev/worktracker)**.

<img src="https://raw.githubusercontent.com/Bobi-Labs/.github/main/profile/assets/work-tracker.png" alt="The Bobi Tracker board, dark theme" width="100%">

### [call-bobi](https://github.com/Bobi-Labs/call-bobi)

`MIT` · `TypeScript` · bring your own key · nothing hosted

Meeting Co-Pilot: a real-time meeting assistant that listens to your call, reads a knowledge folder you write, and surfaces grounded answers you can read aloud when you need them. Deepgram speech to text, a two-stage LLM pipeline that keeps inference cost sane, and a purpose-agnostic design: the knowledge folder decides what it is good at. Ships with a sample project and a no-spend demo mode, so you can watch it work before an API key exists.

Build-it-yourself by design. If that is more than you want to take on, [we build bespoke versions](https://bobilabs.dev) too. The write-up is [on the studio site](https://bobilabs.dev/work/call-bobi).

<img src="https://raw.githubusercontent.com/Bobi-Labs/call-bobi/main/docs/img/hud.png" alt="The Meeting Co-Pilot HUD surfacing a grounded answer mid-call" width="100%">

### [bobi-pursuit](https://github.com/Bobi-Labs/bobi-pursuit)

`MIT` · `TypeScript` · local-first · no accounts

Bobi-Pursuit: a job pipeline that runs entirely in your browser. Capture postings, score them against tracks you describe in your own words, and keep every judgement and every outbound human. The free tier needs no key and no server; bring your own Anthropic key and the model reads your track descriptions instead of just matching keywords.

Try it live at **[pursuit.bobilabs.dev](https://pursuit.bobilabs.dev)**. If you want the always-on version with scrapers and a scoring cron watching the boards for you, [that is a bespoke build we do](https://bobilabs.dev). The write-up is [on the studio site](https://bobilabs.dev/work/pursuit).

<img src="https://raw.githubusercontent.com/Bobi-Labs/bobi-pursuit/main/docs/03-pipeline.png" alt="The Bobi-Pursuit pipeline board with scored postings" width="100%">

### [bobi-stack-template](https://github.com/Bobi-Labs/bobi-stack-template)

`TypeScript` · `Next.js` · `Supabase` · the scaffold behind the rest

The delivery scaffold every project above starts from. A typed query and mutation registry where database types flow end to end, so a schema change surfaces as a compile error rather than a runtime surprise. Auth helpers that make the complete check the easy one. A heuristic security scanner, `./ops.sh audit-security`, written after a real incident and calibrated against six codebases until the clean ones reported clean.

Opinionated on purpose, and the reasoning is written down: `CHANGELOG.md` records why each pattern earned its place, and `docs/recipes/` holds the ones learned the hard way.

## Built for clients, written up elsewhere

These run in production or under contract, so the code is not public. The write-ups are.

| Project | What it is |
|---|---|
| [Cascadia Forestry Platform](https://bobilabs.dev/work/cascadia-forestry) | Full-stack operations platform. Crew scheduling, site tracking, deliverables, invoicing. [Try the read-only demo](https://bobilabs.dev/forestry-demo), running entirely on synthetic data. |
| [Tweet Pulse](https://bobilabs.dev/work/tweet-pulse) | Prediction-market intelligence dashboard. Live at [elontweetpulse.com](https://elontweetpulse.com). |

## Elsewhere

- **[bobilabs.dev](https://bobilabs.dev)** for the studio, capabilities and case studies
- **[mastjoba.dev](https://mastjoba.dev)** for Matthew's portfolio and writing on product development
- **[linkedin.com/in/matthewbarta](https://linkedin.com/in/matthewbarta)** for LinkedIn

## Work together

Engagements run in phases, fixed bid per phase, so the number does not move on you. Scope and cadence get set against the actual work rather than a template.

Start with a scoping call at **[freelance.bobilabs.dev/work-with-us](https://freelance.bobilabs.dev/work-with-us)**. You get a written memo within 48 hours either way.

Or email **matthew@bobilabs.dev**.
