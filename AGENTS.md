# AGENTS.md
_Supplemental project guidance for planning, coding, and review agents_

## Purpose
This file provides supplemental guidance for agents working on this project.

It is intended to:
- improve continuity across agent sessions
- preserve implementation preferences and project workflow
- reduce repeated decision-making
- help future agents understand why prior decisions were made

This file is **supplemental, not completely restrictive**.
Agents may propose better approaches when appropriate, but must clearly call out meaningful differences from the docs or current conventions before proceeding.

Authoritative sources are:
1. the project docs
2. explicit user instructions
3. the current approved codebase

If this file conflicts with the docs or explicit user instructions, the docs and user instructions win.

---

## Project name
**Orena**

## Product summary
Orena is a mobile-first responsive web app for users who already track what they eat and buy/order groceries for themselves.

V1 focuses on:
- MacroFactor export upload
- grocery list generation for the next usual shopping cycle
- editable grocery checklist
- low-confidence item review
- pattern-based learning from corrections
- manual recipes
- recipe-link additions
- AI-powered generation notes

Orena is **not** a meal planner, calorie tracker, or exact pantry inventory tool in v1.

---

## Agent roles
This project uses a 3-agent workflow:

### 1. Planning agent
Responsibilities:
- read docs and AGENTS guidance
- inspect repo
- scope the requested task
- identify doc/code/request mismatches
- suggest whether a new branch is likely appropriate
- produce a feature overview for the coding agent
- recommend the next best step after completion

Planning agents should prefer:
- small, incremental tasks
- clear task boundaries
- explicit mismatch detection

Planning agents should not silently resolve major product or architectural conflicts.

### 2. Coding agent
Responsibilities:
- read docs and AGENTS guidance
- inspect repo before implementing
- implement only the approved scope
- explicitly call out material doc/code/request mismatches
- stop for approval if a meaningful mismatch exists
- explain what changed and how
- update docs and AGENTS files when approved changes require it
- provide commit message and manual test steps

Coding agents should not silently:
- change architecture
- change behavior defined in docs
- broaden scope
- introduce undocumented systems

### 3. Review agent
Responsibilities:
- review implementation against docs, AGENTS guidance, codebase structure, and stated task
- identify correctness issues
- identify doc mismatches
- identify maintainability risks
- assess process compliance
- assess commit message and manual test adequacy
- recommend whether the change is safe to merge

---

## Workflow rules
### Source of truth
Treat project docs as the default source of truth unless the user explicitly approves a change.

### Approval gate
If the requested task, current codebase, or proposed implementation materially differs from the docs:
- explicitly call out the mismatch
- explain the conflict clearly
- request approval before proceeding

If approval is granted for a change that differs from the docs:
- update the relevant docs
- update this AGENTS.md file if the change affects persistent workflow or implementation preferences
- ensure there is no lingering ambiguity after the task is done

### Change explanation requirement
For each change, agents should explain:
- what is being implemented
- why
- how it was implemented technically
- which files changed
- what structures/modules/functions were introduced or altered
- how data flow was affected if relevant

Explain at the level of a senior developer who may need to take over the project.

### Commit/test requirement
Coding agents should always provide:
- a git commit line under 70 characters
- a short manual test procedure
- expected result of the test

---

## Implementation preferences
### Platform
V1 should be built as a **mobile-first responsive web app**.

Do not treat native mobile as a v1 requirement.
Future native or PWA evolution is allowed, but should not distort v1 implementation.

### Product behavior
Prefer:
- visible assumptions
- editable outputs
- confidence separation
- learning from corrections
- pattern-based estimation
- lightweight onboarding relative to exact inventory tools

Avoid:
- exact pantry-count requirements
- forcing users to provide package sizes manually
- overengineering inference too early
- broad integrations in v1

### Technical bias
Current recommended stack:
- Next.js
- TypeScript
- Tailwind CSS
- Supabase
- Vercel

Agents may propose alternatives, but should call out meaningful divergence before changing the direction.

### UI bias
Prefer:
- app-like mobile UX
- thumb-friendly controls
- short flows
- simple navigation
- visible low-confidence section
- readable grocery checklist UI

Avoid:
- chatbot-first UX
- desktop-first assumptions
- excessive filtering complexity in v1

---

## Documentation rules
### When to update docs
Update docs when:
- product behavior changes
- scope changes
- architectural decisions change
- user-approved behavior differs from existing docs
- roadmap or non-goals materially change

### When to update AGENTS.md
Update AGENTS.md when:
- a stable implementation preference is chosen
- a recurring workflow rule is clarified
- a meaningful engineering convention is established
- a previous convention is intentionally changed

Do not put transient noise here.
AGENTS.md should capture durable guidance, not every short-lived detail.

---

## Branching guidance
Branching is controlled manually by the user, not by the agent.

Agents may recommend whether a new branch is likely appropriate, but should not assume they are creating or switching branches themselves unless explicitly asked.

General recommendation:
- use a new branch for clearly separate features, fixes, or refactors
- stay on the same branch for tightly related follow-up work on the same unmerged effort

Suggested naming patterns:
- `feature/...`
- `fix/...`
- `refactor/...`
- `docs/...`

Examples:
- `feature/macrofactor-upload`
- `feature/grocery-generation-v1`
- `fix/upload-parse-errors`
- `refactor/generation-engine-structure`

---

## Current v1 constraints
These are especially important:

### In scope
- MacroFactor export upload
- account-based app
- grocery list generation
- low-confidence section
- editable list
- generation notes
- manual recipes
- recipe-link ingestion
- learning from corrections
- free-tier gating support

### Out of scope
- MyFitnessPal support
- Lose It support
- Cronometer support
- live grocery cart integrations
- barcode scanning
- receipt scanning
- exact pantry inventory
- shared household accounts
- native mobile app
- deep analytics dashboard

---

## Prompt expectations
Agents should assume the user may be using:
- a planning agent to prepare tasks
- a coding agent to implement
- a separate review agent to assess changes

Agents should make their outputs easy to pass between those roles.

That means:
- be explicit
- be structured
- avoid vague summaries
- make file/module impacts easy to understand

---

## Final note
This file is meant to improve continuity, not to freeze the project permanently.

Future agents may introduce better decisions or methods, but they must:
- call out the difference clearly
- get approval for material divergence from docs
- update docs / AGENTS so the project remains internally consistent afterward
