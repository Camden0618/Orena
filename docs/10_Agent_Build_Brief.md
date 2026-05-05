# Build Brief for Codex / Claude
_AI-ingestible build brief v1_

## Project name
**Orena**

## Project type
Mobile-first responsive web app

## Core idea
Orena helps users who already track what they eat generate a likely-needed grocery list for their next shopping cycle by using:
- MacroFactor export uploads
- pattern recognition
- user notes
- corrections
- manual recipes
- recipe links

Orena is **not** a meal planner, calorie tracker, or exact pantry inventory tool in v1.

---

## Primary user
A person who:
- regularly tracks what they eat
- regularly buys or orders groceries for themselves
- cooks at home often enough that tracked data is useful for replenishment

Initial v1 target user:
- **MacroFactor users**

---

## Core v1 promise
Turn tracked eating history into a smarter grocery checklist that:
- saves time
- reduces forgotten items
- improves with repeated use

---

## Required v1 platform
Build as a **mobile-first responsive web app**.

Do not build a native mobile app in v1.

---

## Required v1 features

### 1. Accounts
- sign up
- sign in
- persistent user account
- saved history and settings

### 2. MacroFactor import
- file upload flow for MacroFactor exports
- basic validation
- parsing pipeline
- storage of uploaded source file metadata
- dedicated import instructions page

### 3. Grocery list generation
Generate one grocery list for the next usual shopping cycle using:
- uploaded tracked-food history
- standard package-size assumptions where needed
- pattern-based estimation
- user generation notes

### 4. Main list + low-confidence list
Output must include:
- a main grocery list
- a separate low-confidence section
- assumption text for uncertain items

### 5. Editable list
User must be able to:
- add item
- remove item
- change quantity
- change brand
- change variation
- optionally prevent a specific edit from affecting future learning

### 6. Generation notes
Freeform notes field interpreted by AI to modify current generation behavior.

Examples:
- I just bought eggs
- buy more chicken than usual
- exclude meals tagged parents
- only generate for 3 days

### 7. Manual recipes
- save named manual recipes
- recipe contains items and quantities
- add/remove recipe from current list
- servings support
- estimate how many of the recipe could be made from the current planned list

### 8. Recipe link support
- paste recipe URL
- extract ingredients
- show extracted items for review/edit
- merge approved ingredients into list

### 9. Learning memory
Persist and update user-specific grocery learning over time using:
- item confirmations
- removals
- quantity changes
- brand changes
- variation changes
- notes/context

### 10. Free-tier logic
Support free usage logic aligned with current product direction:
- up to 5 free grocery lists
- or 1 month free
- whichever lasts longer

Exact billing integration can be deferred if needed during earliest prototype, but data model should support it.

---

## Required v1 output structure

Each grocery item should support:
- item name
- quantity
- grocery category
- confidence level
- assumption text
- estimated price if available
- substitutions if available

Each generation should support:
- main grocery list
- low-confidence list
- generation notes summary
- manual recipe additions
- recipe-link additions

---

## Required UX principles
- mobile-first
- short path to value
- editability before precision
- visible confidence
- app-like phone experience
- no chatbot-first UI

---

## Required pages / screens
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

## Core system behavior requirements

### Generation behavior
- analyze uploaded history
- identify repeated foods / likely staples
- infer likely-needed items
- assume standard package sizes if needed
- err on the side of inclusion
- separate uncertain items rather than hiding them

### Learning behavior
System must learn from:
- inclusion/exclusion feedback
- quantity changes
- brand changes
- variation changes
- substitution preference
- shopping cadence
- store preference
- context labels
- correction history

### Important rule
The system should not require exact pantry counts in v1.

---

## Explicit v1 non-goals
Do not build:
- live grocery cart integrations
- real-time tracker sync
- MyFitnessPal support
- Lose It support
- Cronometer support
- barcode scanning
- receipt scanning
- shared household accounts
- exact pantry inventory
- deep analytics dashboard
- native mobile app

---

## Suggested technical stack
Recommended stack for v1:
- Next.js
- TypeScript
- Tailwind CSS
- Supabase (auth + database + storage)
- Vercel deployment

Reason:
- fast AI-assisted implementation
- good fit for mobile-first responsive web
- simpler than native
- clear auth/data primitives

---

## Suggested architecture modules
- auth module
- upload/import module
- parser/normalization module
- generation engine
- low-confidence engine
- list editing module
- manual recipes module
- recipe-link extraction module
- learning memory module
- billing/free-tier gating module

---

## Data entities that must exist
At minimum:
- User
- TrackerUpload
- TrackedFoodEvent
- GroceryListGeneration
- GroceryListItem
- GroceryItemMemory
- GenerationFeedback
- GenerationAdjustment
- ManualRecipe
- ManualRecipeItem
- PreferenceRule
- ShoppingCycleProfile
- RecipeLinkImport

---

## Acceptance criteria for early usable prototype
The prototype is acceptable if a user can:
1. create an account
2. upload MacroFactor export data
3. generate a grocery list
4. see main vs low-confidence items
5. edit the list
6. save the result
7. return later and see persistent learning behavior begin to form

---

## Biggest implementation risks
- parsing MacroFactor data reliably
- making first output useful enough
- keeping the mobile UX clean
- making low-confidence review understandable
- avoiding overengineering the inference logic too early

---

## Build philosophy
Optimize for:
- speed to useful prototype
- clear UI
- visible assumptions
- strong edit flow
- persistent learning scaffolding

Do not optimize for:
- perfect grocery inference
- deep automation
- broad integrations
- native mobile polish in v1
