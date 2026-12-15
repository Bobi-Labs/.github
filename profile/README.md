<img src="https://raw.githubusercontent.com/Bobi-Labs/.github/main/profile/assets/banner.png" alt="Bobi Labs, an independent product studio" width="100%">

**An independent product studio run by [Matthew Barta](https://github.com/AngeredBees).**
Sixteen years of product management, now writing the code as well as the spec.

The work is usually the system a team knows it needs and never gets to. The ops platform. The internal tool. The thing that finally replaces a spreadsheet nobody trusts anymore.

Cadence follows the work: two week sprints where the shape is clear, longer arcs where it is not. What does not move is that each one ends with something running.

## Open source

### [bobi-stack-template](https://github.com/Bobi-Labs/bobi-stack-template)

`MIT` · `v2.1` · `TypeScript` · `Next.js` · `Supabase` · `Claude Code`

A starter kit for building web apps with Claude Code. A working Next.js and Supabase app, the rules and skills an AI coding agent needs to build in it safely, and optional add-ons you pick at setup. Version 2.1 is out: **[release notes](https://github.com/Bobi-Labs/bobi-stack-template/releases/tag/v2.1.0)**.

An AI agent writes code fast and checks it badly, so the default path is the safe one. Project settings deny reading secret files, force pushes and piping downloaded scripts into a shell, and two guard hooks add the checks a rule pattern cannot make. Every list renders one of six data states from one function, so a failed query never looks like an empty table. Database errors land on the field they belong to. Dates survive time zones and daylight-saving changes.

Seven optional add-ons, each tested on a fresh clone and read for safety before it is listed: a second brain, an estate map, a tool box, a taskboard, a security view, a tutor and a lessons log. Mods for Claude Code itself ship separately as plugins from **[Bobi-Labs/mods](https://github.com/Bobi-Labs/mods)**. Sign-in ships too: email and password on Supabase, with sign-up and email confirmation, password reset, sign-out and an account menu. Clone it, run `pnpm install` and `./ops.sh dev`, and it works on generated data with no account needed. More at **[bobistack.bobilabs.dev](https://bobistack.bobilabs.dev)**.

<img src="https://raw.githubusercontent.com/Bobi-Labs/.github/main/profile/assets/bobi-stack.png" alt="The Bobi Stack site: Build with Claude Code, safely, from the first session, beside a drawn stem of the add-ons" width="100%">

### [work-tracker-free](https://github.com/Bobi-Labs/work-tracker-free)

`MIT` · `TypeScript` · `Next.js` · nothing to sign into

A task board that runs entirely in your browser. No account, no server, no network. The privacy claim is enforced rather than promised: the app ships a content security policy that blocks outbound connections, so it cannot phone home even by accident.

Board and list views, a deliverables tab for tracking what actually shipped, markdown descriptions, quick-add parsing that turns `fix invoice !high #bug due:fri` into a filed card, JSON import and export, and a File System Access adapter that writes changes straight to a file on disk, so a board can live in a synced folder or a git repo.

Live at **[bobilabs.dev/worktracker/app](https://bobilabs.dev/worktracker/app)**.

<img src="https://raw.githubusercontent.com/Bobi-Labs/.github/main/profile/assets/work-tracker-v2.png" alt="The Bobi Tracker board in the dark theme: five kanban columns of cards over a banner of thin drawn stems" width="100%">

### [bobi-pursuit](https://github.com/Bobi-Labs/bobi-pursuit)

`MIT` · `TypeScript` · local-first · no accounts

Bobi-Pursuit: a job pipeline that runs entirely in your browser. Capture postings, score them against tracks you describe in your own words, and keep every judgement and every outbound human. The free tier needs no key and no server; bring your own Anthropic key and the model reads your track descriptions instead of just matching keywords.

Try it live at **[pursuit.bobilabs.dev](https://pursuit.bobilabs.dev)**. The self-hosted edition adds scheduled ingestion from job-board APIs and feeds. The write-up is [on the studio site](https://bobilabs.dev/work/pursuit).

<img src="https://raw.githubusercontent.com/Bobi-Labs/bobi-pursuit/main/docs/03-pipeline.png" alt="The Bobi-Pursuit pipeline board with scored postings" width="100%">

### [bobi-between](https://github.com/Bobi-Labs/bobi-between)

`MIT` · early spike · runs locally · bring your own keys

A live call translator that also helps you answer. When the other person speaks, you see what they said in your language, with two short replies you can say back in theirs and yours underneath. Replies never make up facts, numbers, dates or promises. It is the start of the project, built in the open: a spec and a command-line spike today, no app to install yet.

<img src="https://raw.githubusercontent.com/Bobi-Labs/.github/main/profile/assets/bobi-between-run.png" alt="Bobi Between terminal run: three German lines from a first business call, each translated into English, with two replies to say back in German and their English meaning." width="100%">

### [mods](https://github.com/Bobi-Labs/mods)

`MIT` · Claude Code plugins · security-reviewed

Four changes to Claude Code's own interface. Prompt-Bobi adds a button that rewrites a rough draft into a clear prompt, and asks first when only you know the answer. The usage band shows the project name and today's share of the weekly usage limit against a daily budget. The theme brings the Bobi Labs palette to the desktop app, dark and light. Chime gives each project its own sound when Claude finishes and when it needs you.

<img src="https://raw.githubusercontent.com/Bobi-Labs/mods/main/docs/images/theme-dark.png" alt="Illustration: a Claude Code session in the Bobi Labs dark theme, with the Prompt-Bobi button above the message box and the usage band below it" width="100%">

## Built for clients, written up elsewhere

These run in production or under contract, so the code is not public. The write-ups are.

| Project | What it is |
|---|---|
| [Cascadia Forestry Platform](https://bobilabs.dev/work/cascadia-forestry) | Full-stack operations platform for field work: offline timesheets, a bid engine, expenses, analytics, and apps for six kinds of user, in English and Spanish. A live walkthrough is available with the client's permission. |
| [Tweet Pulse](https://bobilabs.dev/work/tweet-pulse) | Prediction-market intelligence dashboard. Live at [elontweetpulse.com](https://elontweetpulse.com). |

## Elsewhere

- **[bobilabs.dev](https://bobilabs.dev)** for the studio, capabilities and case studies
- **[mastjoba.dev](https://mastjoba.dev)** for Matthew's portfolio and writing on product development
- **[linkedin.com/in/matthewbarta](https://linkedin.com/in/matthewbarta)** for LinkedIn

## Work together

Engagements run in phases. Scope and cadence get set against the actual work rather than a template.

Send a brief at **[bobilabs.dev/work-with-us](https://bobilabs.dev/work-with-us)**. Custom software starts with a free scoping call, and you get a fixed quote within 48 hours.
