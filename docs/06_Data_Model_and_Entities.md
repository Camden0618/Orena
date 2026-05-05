# Data Model and Entities
_AI-ingestible draft v1_

## Purpose
Define the conceptual entities needed for Orena v1 so implementation can stay consistent.

---

## Core entities

### User
Fields may include:
- user_id
- email
- password_hash or auth_provider_reference
- created_at
- preferred_shopping_cycle
- preferred_store
- subscription_status
- free_generation_count
- first_generation_at
- onboarding_complete

---

### TrackerUpload
Represents an uploaded MacroFactor export.

Fields may include:
- upload_id
- user_id
- source_type = MacroFactor
- uploaded_at
- date_range_start
- date_range_end
- raw_file_reference
- parsed_status
- parse_errors

---

### TrackedFoodEvent
Represents normalized tracked intake derived from uploaded data.

Fields may include:
- event_id
- upload_id
- user_id
- date
- meal_context
- raw_food_name
- normalized_food_name
- quantity_text
- quantity_normalized
- source_metadata
- context_tags

---

### GroceryItemMemory
Represents learned grocery behavior for a user.

Fields may include:
- memory_id
- user_id
- normalized_item_name
- preferred_brand
- preferred_variant
- estimated_package_assumption
- confidence_score
- last_confirmed_at
- correction_count
- inclusion_count
- exclusion_count
- learned_patterns_summary

---

### PreferenceRule
Represents saved user rules and preferences.

Fields may include:
- rule_id
- user_id
- rule_type
- target_name
- target_scope
- value
- active

Examples:
- always avoid seafood
- prefer Chobani Greek yogurt
- prefer skim milk
- exclude parents-tagged days for this generation only

---

### ShoppingCycleProfile
Represents the user's normal replenishment cadence.

Fields may include:
- cycle_id
- user_id
- usual_cycle_length_days
- estimated_last_bulk_purchase
- confidence_score

---

### GroceryListGeneration
Represents a generated list.

Fields may include:
- generation_id
- user_id
- source_upload_ids
- generated_at
- time_window_type
- generation_notes
- status
- learn_from_session_default

---

### GroceryListItem
Represents one item in a generated list.

Fields may include:
- list_item_id
- generation_id
- normalized_item_name
- display_name
- category
- quantity
- estimated_price
- substitution_candidates
- confidence_level
- assumption_text
- source_reasoning_summary
- section = main or low_confidence
- edited_by_user
- excluded_by_user

---

### GenerationFeedback
Represents per-item or per-generation feedback.

Fields may include:
- feedback_id
- generation_id
- list_item_id
- user_id
- feedback_type
- feedback_value
- learn_from_feedback
- created_at

Examples:
- correct
- incorrect
- need more
- do not need
- wrong brand
- wrong quantity

---

### ManualRecipe
Represents a saved manual recipe.

Fields may include:
- recipe_id
- user_id
- name
- servings_default
- notes
- created_at
- updated_at

---

### ManualRecipeItem
Represents ingredients inside a manual recipe.

Fields may include:
- recipe_item_id
- recipe_id
- item_name
- quantity
- optional_brand
- optional_variant
- category

---

### RecipeLinkImport
Represents a pasted recipe URL and extracted ingredients.

Fields may include:
- import_id
- user_id
- url
- extracted_status
- extraction_result
- user_confirmed_at

---

### GenerationAdjustment
Represents manual changes made after generation.

Fields may include:
- adjustment_id
- generation_id
- user_id
- adjustment_type
- target_item
- old_value
- new_value
- should_affect_learning

Examples:
- add item
- remove item
- change quantity
- change brand
- change variant

---

## Relationship notes
- one user has many tracker uploads
- one upload produces many tracked food events
- one user has many grocery list generations
- one generation has many grocery list items
- one generation has many adjustments and feedback events
- one user has many manual recipes
- one manual recipe has many manual recipe items
- user memory should be updated from feedback and adjustments over time

---

## Data-model principle
The system should preserve:
- raw source data
- normalized interpretation
- user corrections
- learning outcomes

so future versions can improve the model without losing auditability.