# UX Flow - Mobile First
_AI-ingestible draft v1_

## UX goal
Make Orena feel like a practical mobile tool that saves grocery-planning time with minimal friction.

---

## UX principles
1. **mobile-first**
2. **short path to first value**
3. **editable outputs**
4. **visible confidence**
5. **notes-driven flexibility**
6. **clear learning loop**

---

## Core flow
1. account creation / sign in
2. onboarding
3. MacroFactor import
4. first-generation setup
5. grocery list result
6. low-confidence review
7. manual edits / recipe additions
8. save final checklist
9. later shopping-cycle reuse

---

## Screen 1: welcome / landing
### Purpose
Quickly explain what the product does.

### Key message
Turn your tracked eating history into a smarter grocery list.

### Primary CTA
Create account

---

## Screen 2: onboarding
### Purpose
Set expectations and gather essential setup data.

### Must communicate
- the app learns over time
- the most work is early
- later grocery planning becomes easier
- v1 starts with MacroFactor upload

### Initial onboarding data
- basic user acknowledgment of how the system works
- optional preferred shopping cadence
- optional preferred store
- optional basic recurring rules

---

## Screen 3: MacroFactor import
### Purpose
Help users upload data successfully.

### Needs
- dedicated instruction page
- easiest possible upload flow
- guidance on the recommended history window
- note that minimum useful window is 7 days

---

## Screen 4: generation setup
### Purpose
Set the context for the current grocery list.

### Inputs
- uploaded MacroFactor history
- generation notes
- optional manual recipe additions
- optional recipe-link additions

### Default assumption
Generate for the next usual shopping cycle.

### Generation notes examples
- I just bought eggs
- buy more chicken than usual
- exclude meals tagged parents
- make the list for only the next 3 days

### Primary CTA
Generate grocery list

---

## Screen 5: main grocery list
### Purpose
Show the likely-needed list.

### Default view
Grocery store categories

### Alternate view
Meal grouping, with non-meal items grouped separately by grocery category

### Item data
- item name
- quantity
- estimated price
- substitutions
- editable controls

### Item actions
- change quantity
- change brand
- change variation
- remove item
- add item
- mark assumption feedback
- optionally tell the app not to learn from this edit

---

## Screen 6: low-confidence section
### Purpose
Separate uncertain items from trusted items.

### Behavior
- uncertain items shown in separate section
- user asked whether the item is actually needed
- feedback captured for future learning
- uncertain item may later merge into main list after confirmation

### Example assumption copy
- assuming a standard dozen eggs is usually purchased
- based on recent tracked meals, avocados may be running low

---

## Screen 7: recipe additions
### Manual recipes
- add saved manual recipe
- remove saved manual recipe
- adjust servings
- see how many of the recipe can be made with current list

### Recipe links
- paste recipe URL
- review extracted ingredients
- confirm / edit
- merge into list

---

## Screen 8: final checklist
### Purpose
Provide the list in a form usable for real shopping.

### Behaviors
- checkable list
- supports use at home, in-store, or during online ordering
- saved to account
- usable without cart integrations

---

## Mobile UX requirements
- thumb-friendly controls
- strong readability
- short edit flows
- sticky access to low-confidence section and notes
- app-like feel even on the web

---

## Future-facing UX note
V1 should be designed as a mobile-first responsive web experience. The design system and navigation should still be compatible with future PWA or native-app evolution.