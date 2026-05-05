# MVP Scope v1
_AI-ingestible draft v1_

## MVP purpose
Build a believable, useful first version that demonstrates Orena can turn MacroFactor history and user input into a grocery list that saves real planning time.

---

## V1 platform
### Build assumption
**Mobile-first responsive web app**

### Future-facing note
The product may later evolve into a PWA or native mobile app, but this should not affect the v1 implementation scope.

---

## V1 core workflow
1. user creates an account
2. user uploads a MacroFactor export
3. user completes basic onboarding
4. user generates a grocery list for the next usual shopping cycle
5. user reviews:
   - main list
   - low-confidence items
   - assumptions
6. user edits:
   - add
   - remove
   - quantity change
   - brand change
   - variant change
7. user optionally adds:
   - manual recipes
   - recipe links
   - generation notes
8. user saves and uses the checklist
9. the product learns from the result

---

## V1 in scope
### Accounts
- required account creation
- saved user history
- saved correction memory
- saved preferences
- saved manual recipes

### Data input
- MacroFactor export upload only
- flexible history window
- minimum useful window: 7 days
- ideal window may be since last bulk grocery purchase

### Generation behavior
- generate one grocery list for the next usual shopping cycle
- allow override of time window via generation notes
- assume standard package sizes where needed
- bias toward including possibly-needed items rather than omitting them
- call out assumptions for uncertain logic

### Output
- grocery checklist
- grouped by grocery category by default
- alternate meal-based grouping view
- separate low-confidence section
- quantities
- estimated prices
- substitutions
- item-level feedback
- editable list

### Learning
- learn from user feedback and edits
- remember corrections over time
- allow user to ignore current-session edits for future learning if desired

### Generation notes
- AI-powered freeform notes field
- supports temporary instructions such as:
  - I just bought eggs
  - buy more chicken than usual
  - exclude meals tagged parents
  - generate for a different time window
  - do not use certain categories of uploaded data

### Manual recipes
- save named manual recipes
- each recipe contains items and quantities
- user can add/remove recipe from current list
- user can specify servings
- system can estimate how many of the recipe could be made from the current shopping list
- manual recipes do not directly automate replenishment logic

### Recipe links
- user pastes recipe link
- system extracts ingredients
- user reviews/edits before merge into the list

---

## V1 explicitly out of scope
- live integrations beyond MacroFactor export upload
- MyFitnessPal support
- Lose It support
- Cronometer support
- HealthKit / Apple Health integration
- Google Health Connect integration
- Instacart integration
- Amazon Fresh integration
- Walmart Grocery integration
- automatic grocery cart creation
- store-specific SKU matching
- pantry barcode scanning
- receipt scanning
- image recognition
- exact inventory counts
- shared household accounts
- multi-user collaboration
- smart-fridge / IoT features
- automatic package-size onboarding
- full recipe database
- desktop-first optimization
- deep analytics dashboard

---

## First-output quality standard
The first generated list should:
- identify items used during the uploaded period
- make reasonable assumptions about standard package sizes
- estimate whether the user likely needs more
- err on the side of inclusion
- explicitly expose uncertain logic
- request item-level confirmation on uncertain items

The first output should not require the user to input exact pantry counts or actual package sizes.

---

## Success criteria for v1
V1 is successful if:
- users feel it saves meaningful time
- users say the list becomes accurate after repeated use
- users are willing to pay after the free period

---

## Biggest v1 risk
The biggest risk is that the product may not estimate grocery contents accurately enough using patterns and learned behavior alone.

The MVP should therefore be designed to:
- expose uncertainty
- encourage correction
- learn quickly
- make editing easy