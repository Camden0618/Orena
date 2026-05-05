# Phased Implementation Plan
_AI-ingestible execution plan v1_

## Goal
Move from documented concept to buildable Orena v1 in a sequence that minimizes risk and keeps momentum high.

---

## Phase 0 — Foundation
### Objective
Lock the technical and structural foundation before building user-facing product logic.

### Tasks
- choose final stack
- initialize repo
- configure TypeScript
- configure Tailwind
- connect Supabase
- set up auth scaffolding
- define environment variables
- create base routing / navigation shell
- define initial database schema
- configure deployment target

### Deliverables
- working app shell
- auth connected
- empty screens navigable
- initial schema migration

### Exit criteria
A user can open the app, sign up/sign in, and navigate a basic mobile-friendly shell.

---

## Phase 1 — Account + Onboarding + Import
### Objective
Get a user into the system and allow them to upload MacroFactor data successfully.

### Tasks
- build landing page
- build auth screens
- build onboarding screens
- build import instructions page
- build upload flow
- store uploaded file metadata
- parse MacroFactor export
- normalize basic tracked-food records
- show import success/failure state

### Deliverables
- onboarding flow
- upload screen
- MacroFactor parser v1
- normalized tracked-food storage

### Exit criteria
A user can create an account, upload a MacroFactor export, and see that their data has been ingested.

---

## Phase 2 — First Grocery Generation
### Objective
Create the first useful generated output.

### Tasks
- define generation input flow
- add generation notes field
- implement first-pass inference logic
- infer likely-needed items from uploaded history
- assign grocery categories
- assign basic quantities
- assign assumptions
- split output into main list vs low-confidence section

### Deliverables
- generation setup screen
- grocery results screen
- low-confidence section
- assumption display

### Exit criteria
A user can generate a grocery list from uploaded history and see main items plus low-confidence items.

---

## Phase 3 — Editing and Feedback
### Objective
Make the generated list usable in the real world and start the learning loop.

### Tasks
- implement item removal
- implement item addition
- implement quantity editing
- implement brand editing
- implement variation editing
- implement confidence feedback actions
- implement “do not learn from this edit”
- persist generation feedback
- persist generation adjustments

### Deliverables
- editable grocery checklist
- feedback capture
- learning-safe edit system

### Exit criteria
A user can meaningfully correct the list and those corrections are stored.

---

## Phase 4 — Learning Memory
### Objective
Turn one-off generations into a system that improves over time.

### Tasks
- implement GroceryItemMemory update rules
- implement preference-rule storage
- update confidence from repeated feedback
- update brand/variation memory
- update shopping-cycle hints
- support context-sensitive learning
- support generation-notes override behavior

### Deliverables
- persistent learning memory
- first pass confidence evolution
- repeat-generation improvement scaffolding

### Exit criteria
A second or later generation can reflect some prior user corrections and preferences.

---

## Phase 5 — Manual Recipes + Recipe Links
### Objective
Add the user’s ability to deliberately shape the list beyond historical patterns.

### Tasks
- build manual recipe CRUD
- add servings support
- merge recipe ingredients into active list
- estimate recipe count from current list
- build recipe-link paste flow
- extract ingredients from recipe URL
- allow review/edit of extracted ingredients
- merge approved ingredients

### Deliverables
- manual recipe screen
- recipe-link review flow
- recipe-aware list enrichment

### Exit criteria
A user can add a manual recipe or recipe link to a generated grocery list.

---

## Phase 6 — Free Tier and Gating
### Objective
Support the initial monetization structure without overcomplicating billing too early.

### Tasks
- track generation counts
- track first-use date
- enforce “5 lists or 1 month, whichever lasts longer”
- build upgrade-gate UI
- prepare subscription status handling in data model

### Deliverables
- usage tracking
- free-tier gating
- future billing-ready account state

### Exit criteria
The app can differentiate free users from gated users according to the planned rule set.

---

## Phase 7 — Polish, QA, and Deployment
### Objective
Make the v1 experience coherent enough for real user testing.

### Tasks
- improve mobile layout polish
- improve loading/error states
- test common import edge cases
- test edit flows
- test low-confidence review flow
- test repeated-generation flow
- add logging/analytics
- deploy stable build

### Deliverables
- stable testable build
- analytics hooks
- QA pass results
- deployed v1 candidate

### Exit criteria
A real user can complete the core loop on a phone with acceptable usability.

---

## Suggested implementation order inside each phase
Within each phase, prefer:
1. data model changes
2. backend logic
3. UI screens
4. polish
5. testing

---

## Recommended first coding milestone
The first milestone to request from Codex/Claude should be:

**A working app shell with auth, onboarding, import instructions, MacroFactor upload, and normalized parsed data storage.**

Do not start by asking the agent to build the full app.

---

## Suggested milestone prompts after this plan
### Milestone 1
Foundation + auth + onboarding + upload

### Milestone 2
Generation engine + results screen + low-confidence section

### Milestone 3
Editable list + feedback capture + learning scaffolding

### Milestone 4
Manual recipes + recipe links + gating + polish

---

## Risk control principles
- keep generation logic simple at first
- expose assumptions instead of hiding weak confidence
- favor editability over precision
- do not let future integrations delay v1
- do not let native-mobile ambitions delay the first usable version

---

## Definition of “ready for external testing”
Orena is ready for external testing when a MacroFactor user can:
- onboard
- upload real history
- generate a list
- understand the assumptions
- edit the output
- feel that the result is useful enough to try again
