# Backend Design Changes Timeline

This section outlines any backend design changes. If the change was significant or unclear, a justification was included with the sub-heading change. 

## 1: Schema Changes

### 1.1: Initial Schema (March 2nd, 2026)
* Created a schema (see [database schema](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Database-Schema))

### 1.2: Relationships & Constraints (March 6th, 2026)
* Added unique constraints and 20+ foreign keys (all RESTRICT) across all tables.

### 1.3: Custom Food Items (March 11th, 2026)

### 1.4: Food Portion System Changes (March 13th, 2026)
* Reason: The per-100g model doesn't match real-word usage

### 1.5: Cascade Deletes (March 15th, 2026)

### 1.6: Goal Source & Status (March 16-17th, 2026)

### 1.7: Professional-Client Status (March 27th, 2026)
* Added professional-client relationship status values (invited, active or disabled)

### 1.8: Bidirectional Messaging (April 2nd, 2026)
* Reason: Replace one-way advice with a two-way messaging to allow both client and professional interact

### 1.9: Message Enum Fix (April 19th, 2026)

### 1.10: Optional Goal Nutrient (April 21st, 2026)

### 1.11: Recipe Review System (April 24th, 2026)

### 1.12: Recipe Sharing System (April 29th, 2026)

### 1.13: Goal Check-In System (April 29th, 2026)

### 1.14: Email Verification & Recipe Metadata (May 4-5th, 2026)

### 1.15: Drop Unused Models (May 6th, 2026)
* Removed features that were never implemented

## 2: Key Architecture Decisions

### 2.1: Initial Auth
* March 3rd, 2026: JWT access and refresh tokens added 
* March 5th, 2026: Email verification with rate limiting on attempts/resends

### 2.2: Portion-Based Food Model (March 13th, 2026)
* Nutrients stored by per-portion, rather than per-100g.
  * Formula: `nutrient_consumed = portion.amount * quantity`
* This supports weight-based, serving-based, and estimation-based logging.

### 2.3: Goal System (March 16th, 2026)
* Priority organised by: `user_defined > professional_defined > system_default`
* All values stored as daily, weekly/monthly within the app layer
* Safety margins on default options:
  * `min-only * 1.1`,`max-only * 0.9`

### 2.4: FatSecret API Integration (March 30th, 2026)
* Food search done using external ID tracking to reduce data duplication

### 2.5: Redis Caching (April 2nd, 2026)
* Caches FatSecret food search results to minimise external API queries and reduce cost.

### 2.6: Recipes as Food Items (April 29th, 2026)
* Recipes seeded as system food items, to allow users to log into diary without manually entering them.

## 3: Seed Data Summary
* 7 nutrients: calories, protein, carbohydrates, fat, fibre, sugar, salt
* 40 UK nutrition guidelines across 6 demographics: child1_3, child_4_6, child_7_10, teen, adult, and older_adult (Sources: PHE 2016, SACN 2011/2015, COMA1991)
* Recipes loaded from `recipes.json` from full nutrition data, and seeded system food items