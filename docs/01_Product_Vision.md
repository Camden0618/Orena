# Product Vision
_AI-ingestible draft v1_

## Product name
**Working name:** Orena

## One-sentence definition
Orena is an app for people who regularly track what they eat and buy their own groceries that helps them streamline grocery planning by using tracked meals, pattern recognition, and user input to estimate what they likely need next.

---

## Product thesis
People who already track what they eat often have enough data to reduce grocery-planning friction, but that data is not currently turned into a practical replenishment workflow.

Orena should bridge the gap between:
- food tracking
- grocery memory
- replenishment planning
- user-specific grocery rules

The product should not begin as:
- a meal planner
- a pantry inventory counter
- a grocery delivery platform
- a generic nutrition app
- a full automation system

The product should begin as:
- an editable grocery replenishment assistant
- a pattern-based planning layer
- a time-saving companion for existing food trackers

---

## Core user problem
The user cannot reliably remember what they are low on.

Today, they often need to:
- check the pantry and refrigerator manually
- think through what they may eat soon
- remember recurring staples
- search for all needed grocery items one by one
- repeat that process every shopping cycle

This creates planning effort and causes forgotten items.

---

## Core promise
The product should make the user feel:

> This product has greatly reduced the amount of time it takes me to order or buy groceries, and I no longer need to check my fridge or pantry every time to figure out what I am low on.

Additional promise elements:
- it helps avoid forgotten items
- it becomes more accurate over time
- the hardest setup effort is front-loaded
- later use becomes easier and faster

---

## Core mechanism
Orena uses:
- existing tracked eating history
- pattern recognition
- user corrections
- user notes
- saved preferences
- manual recipe additions
- recipe-link additions

to generate a likely-needed grocery list for the next shopping cycle.

---

## What makes the concept distinct
Orena is not planning from intent alone.

It is planning from:
- what the user actually tracked
- what they historically tend to buy or run low on
- what they corrected previously
- what they want to override for this generation

This is different from meal-planner-first workflows.

---

## Core product principles
1. **Existing behavior first**
   The product should learn from real tracked behavior before asking the user to manually define everything.

2. **Pattern-based over rigid inventory math**
   The product should move toward learned replenishment patterns rather than exact pantry counting.

3. **Editable before fully trusted**
   The list should be useful immediately, but always editable.

4. **Confidence should be visible**
   Uncertain items should not be treated as equally trusted.

5. **Front-loaded learning, lighter long-term use**
   The product may require more early guidance, but it should get easier over time.

6. **Mobile-first**
   The product should be optimized for phone use because the user most likely tracks meals on their phone and shops or orders groceries from their phone.

---

## Primary v1 data source
**MacroFactor export upload**

This is the only initial supported tracker integration in v1.

---

## Core v1 output
A likely-needed grocery checklist for the next usual shopping cycle.

This checklist may include:
- grocery categories
- item quantities
- estimated prices
- best substitutions
- low-confidence items in a separate section
- manual edits
- recipe additions
- recipe coverage counts

---

## Future expansion lanes
### 1. Additional food-tracker support
- MyFitnessPal
- Lose It
- Cronometer
- Apple Health / HealthKit
- Google Health Connect

### 2. Grocery ordering integrations
- Instacart
- Amazon Fresh
- Walmart Grocery
- auto-cart handoff
- store-specific SKU matching

### 3. Shared household functionality
- shared household accounts
- multi-user preference context
- richer household-level rules

### 4. Richer replenishment intelligence
- stronger substitution intelligence
- category-level spending awareness
- improved pattern learning
- improved confidence scoring
- more refined shopping-cycle forecasting

### 5. Platform evolution
V1 should be a mobile-first responsive web app, with future potential to evolve into a PWA or native mobile app.

---

## Strategic summary
Orena begins as a mobile-first grocery replenishment assistant for MacroFactor users. It uses tracked food history, pattern recognition, user notes, and correction memory to generate smarter grocery lists for the next shopping cycle. Over time, it may expand into richer integrations, ordering workflows, and broader tracker support.