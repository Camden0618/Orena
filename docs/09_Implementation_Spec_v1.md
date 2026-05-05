# Implementation Spec v1
_AI-ingestible draft v1_

## Purpose
Provide a clear build target for Codex / Claude.

---

## Build target
Orena v1 should be implemented as a **mobile-first responsive web app**.

---

## Primary technical goals
- account-based system
- MacroFactor export upload and parsing
- grocery list generation from uploaded history
- low-confidence item separation
- editable grocery list
- manual recipes
- recipe-link ingestion with review step
- learning from corrections
- AI-powered generation notes interpretation

---

## Recommended implementation shape
### Frontend
- mobile-first responsive UI
- app-like navigation and editing experience
- simple onboarding
- dedicated import instructions
- checklist-friendly result screens

### Backend
- user accounts
- upload processing
- normalization layer
- generation engine
- learning memory persistence
- feedback storage

### AI-assisted components
- generation notes interpretation
- food-name cleanup / normalization assistance
- recipe-link ingredient extraction assistance
- pattern summarization support
- optional substitution suggestion support

### Non-AI components
- auth
- file upload
- parsing pipeline
- data persistence
- checklist UI
- explicit confidence handling
- learning rule storage
- pricing placeholder / estimation framework

---

## Core system modules
### 1. Auth module
- sign up
- sign in
- password reset or equivalent

### 2. Import module
- MacroFactor file upload
- file validation
- parser
- normalization pipeline
- upload history state

### 3. Generation module
- determine analysis window
- interpret generation notes
- infer likely-needed grocery items
- assign confidence levels
- assign assumptions
- output category-grouped list

### 4. List editing module
- change quantity
- add item
- remove item
- change brand
- change variant
- mark whether an edit should affect future learning

### 5. Low-confidence review module
- separate uncertain items
- collect user confirmation
- store confidence feedback

### 6. Manual recipes module
- create saved recipe
- edit saved recipe
- add/remove recipe from current list
- estimate possible recipe count from current list

### 7. Recipe link module
- paste URL
- extract ingredients
- review and confirm
- merge into active list

### 8. Learning memory module
- update item memory
- update brand/variant preference
- update shopping cadence signals
- update confidence from feedback
- update co-occurrence patterns

---

## Suggested page / screen list
- landing / welcome
- sign up / login
- onboarding
- import instructions
- upload screen
- generation setup
- grocery results
- low-confidence review
- manual recipes
- recipe-link review
- account / settings

---

## Suggested v1 generation outputs
For each item:
- item name
- quantity
- category
- confidence level
- assumption text
- estimated price if available
- substitution suggestions if available

For each generation:
- main grocery list
- low-confidence list
- generation notes summary
- recipe additions summary

---

## Suggested storage priorities
Persist:
- raw upload reference
- normalized foods
- generation outputs
- list edits
- user feedback
- manual recipes
- preference memory
- learning memory

---

## Explicit v1 non-goals
Do not build:
- live grocery checkout
- real-time tracker sync
- exact pantry inventory
- family account system
- barcode scanning
- receipt ingestion
- deep analytics dashboard

---

## Build principle
Optimize for:
- clarity
- editability
- learning loop visibility
- mobile usability
- getting a useful result quickly

Do not optimize for:
- exhaustive automation
- perfect inventory modeling
- broad integrations in v1

---

## Future-facing implementation note
The architecture should leave room for:
- more data sources
- more grocery destinations
- more robust mobile packaging
- richer household support
- improved inference over time

But these should not delay the first release.