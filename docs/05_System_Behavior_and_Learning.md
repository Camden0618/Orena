# System Behavior and Learning
_AI-ingestible draft v1_

## Purpose
Define how Orena should think, generate, learn, and update confidence over time.

---

## Core system behavior
Orena should estimate likely-needed grocery items by combining:
- uploaded tracked food history
- recurring patterns
- user preferences
- correction history
- manual recipe additions
- recipe-link additions
- generation notes

---

## Generation philosophy
The system should not try to behave like an exact pantry counter.

Instead, it should:
- infer likely depletion
- use pattern-based assumptions
- remain editable
- expose uncertainty

---

## Initial generation behavior
For first-time or low-history users:
- analyze uploaded history
- identify repeated foods and likely staples
- assume standard package sizes where needed
- bias toward including items that may be needed
- separate uncertain items instead of hiding them

---

## Assumption behavior
Assumptions should be visible.

Examples:
- assuming a standard dozen eggs is usually purchased
- assuming one standard tub of Greek yogurt
- assuming this staple is usually restocked each shopping cycle

The system should ask the user whether these judgments are correct.

---

## Confidence model
### Main list
Contains higher-confidence items.

### Low-confidence section
Contains uncertain items that require review.

Low-confidence items should:
- remain separate
- request user confirmation
- be learnable from feedback
- not silently appear as fully trusted

---

## Learning inputs
The system should learn from:
- item inclusion feedback
- item exclusion feedback
- quantity changes
- brand changes
- variation changes
- category grouping preference
- substitution preference
- recipe frequency
- shopping cadence
- store preference
- context labels
- correction history

---

## Learning rules
### 1. Repeated behavior matters
If the same item is repeatedly needed after certain tracked patterns, confidence should increase.

### 2. Corrections matter
If the user repeatedly removes or adjusts an item in similar contexts, future confidence should decrease or behavior should change.

### 3. Co-occurrence matters
If a grocery item repeatedly appears alongside certain tracked meals or food patterns, the system may infer a connection.

Example:
- repeated chicken rice bowl patterns
- repeated avocado additions
- increased confidence that avocado is commonly used with that pattern

### 4. Generation notes override current session behavior
Generation notes should influence only the current generation unless the user chooses to save resulting preferences.

### 5. Users can block learning from a current edit
If a user makes a one-off change, they should be able to prevent the system from learning from that specific edit.

---

## Manual recipes vs replenishment patterns
Manual recipes are allowed in v1, but they should not become direct replenishment drivers.

Manual recipes should:
- support grouped list additions
- support recipe-count estimation

Manual recipes should not:
- directly automate future replenishment behavior by default

---

## Recipe-link behavior
When a user pastes a recipe link:
1. extract ingredients
2. show extracted results
3. allow user review/edit
4. merge approved ingredients into the active list

---

## Generation notes behavior
Generation notes should be AI-interpreted and can modify:
- time window
- recent purchases
- quantity exceptions
- exclusions by tag or context
- temporary preferences

Examples:
- I just bought eggs
- exclude meals tagged parents
- buy extra chicken this week
- only plan for 3 days

---

## Failure-resistant behavior
When the system is uncertain, it should prefer:
- visible uncertainty
- user confirmation
- conservative learning

It should avoid:
- pretending precision it does not have
- hiding uncertainty
- requiring exact pantry inventory

---

## Long-term behavior goal
The system should become more useful by making fewer, better assumptions over time and by reducing the amount of editing the user needs to do.