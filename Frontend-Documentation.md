# Frontend Documentation

This page contains the documentation for the frontend design process. The frontend was developed to provide users with an intuitive and responsive interface for interacting with the system, taking into consideration our user stories, with vastly different possible needs. The objective of the frontend was to ensure that users could easily navigate the site to access features quickly and efficiently.

The development process followed an iterative approach, that began with planning and wireframing before it progressed into implementation, testing and refinement. Regular discussions during the meetings were done throughout the project lifecycle to ensure the interface aligned with project and user expectations. 

## Wireframe

Following the initial stages of the project, hand drawn wireframes were created to explore many different possible frontend layouts and user flow. These sketches allowed our ideas to be visualized quickly without having to implement any code yet. The wireframes focused on the structure and placement of key interface elements like nav bars, content sections, etc. The use of hand-drawn wireframes enabled rapid development that lead to our digital wireframe that holds the basis of design for the rest of the duration of our project. The wireframe features our full initial scope with placeholder data to visualize how it might look.

<img width="1000" height="2250" alt="Healthy Eating Wireframe" src="https://github.com/user-attachments/assets/b1ba56a9-4079-4a7d-a924-d7fff8a5dd57" />

## Architecture

The frontend is a Vue 3 Single Page Application served from `frontend/`. It communicates with the backend exclusively through the `/api` proxy defined in `vite.config.js`.

```
frontend/src/
├── main.js                  # App bootstrap (Vue, Router, Bootstrap CSS)
├── App.vue                  # Root: skip link + Navbar + RouterView + Footer + ToastContainer
├── router/index.js          # Route definitions, guards, focus management, page titles
├── auth.js                  # In-memory auth store (JWT, refresh token flow)
├── diaryStore.js            # Reactive diary state (date navigation, entries)
├── mealPlanStore.js         # Meal plan state
├── recipesStore.js          # Recipes loaded from local JSON
├── style.css                # Single global stylesheet (CSS variables + utilities)
├── components/
│   ├── AppNavbar.vue        # Responsive top navigation bar
│   ├── AppFooter.vue        # Site footer
│   └── ToastContainer.vue   # Accessible notification system
├── composables/
│   ├── useToast.js          # Toast state composable
│   └── useFocusTrap.js      # Modal/dialog focus management
└── views/                   # 14 page-level components
```
## UX/UI Development

Development was directly influenced by the user stories and their needs, this section demonstrates the user stories and their links to the project. 

## Persona 1 & 7 (Professional) — Leslie, Registered Dietitian

**Context:** Leslie manages 35 subscribers weekly. She needs to triage clients by risk, review nutrient trends, send structured feedback, assign recipes, and set targets — all within 25–30 minutes per client.

**Pain points addressed by the frontend:**

| Pain point | Feature addressing it |
|---|---|
| Reviewing diets manually is time-consuming | Professional Dashboard client sidebar with nutrition summary cards per client |
| Repeats the same advice | Recipe assignment panel — browse and assign from the same recipe library subscribers use |
| Inconsistent note-keeping in spreadsheets | Structured messaging in `MessagesView.vue` — all communication logged in-app |

#### User Stories & Implementation Status

**"As a registered dietitian, I can view all my subscribed clients in a structured dashboard with their risk flags, so that I can quickly identify who needs urgent attention."**

- **Implemented:** `ProfessionalDashboardView.vue` renders a persistent client sidebar listing all assigned subscribers. Client cards show their name and summary data.

**"As a registered dietitian, I can view weekly and monthly nutrient trends for an individual client."**

- **Implemented:** Selecting a client in the professional sidebar loads their detail panel, which includes a nutrition summary section. The `NutritionView.vue` chart components (macro bar charts, micronutrient RDA bars, weekly trend chart) were built.

**"As a registered dietitian, I can send structured and trackable feedback and recommendations."**

- **Implemented:** `MessagesView.vue` provides a full chat interface between professionals and subscribers. Messages are persisted via the backend API. The professional and subscriber views are distinct (`MessagesView.vue` renders different action panels based on role)

**"As a registered dietitian, I can set nutritional targets and goals for a client."**

- **Implemented:** `GoalsView.vue` allows goal creation and target-setting. The backend supports professional-initiated goals creation accessible to professionals. The professional dashboard's goal summary panel shows each client's current goal progress.
- **Constraint met:** Goals are tied to NHS/UK dietary guidelines through the `guideline` data seeded in the backend, ensuring target suggestions align with evidence-based standards.

**"As a registered dietitian, I can search and assign recipes for a client."**

- **Implemented:** `RecipesView.vue` is accessible to professional users (the route guard does not restrict it to subscribers). The professional can browse and search recipes using the same interface as subscribers, with filters and macro chips.

---

### Persona 2 — David, Undergraduate Student

**Context:** David (21) logs meals quickly between lectures. He needs speed, a clear daily calorie view, and recipe ideas that fit a £35–£45 weekly budget. He finds nutrition labels confusing and dislikes complex UIs.

**Pain points addressed:**

| Pain point | Feature addressing it |
|---|---|
| Doesn't want to calculate calories manually | FatSecret API integration — search real food items with pre-calculated nutrition |
| Finds nutrition labels confusing | RDA percentage bars in `NutritionView.vue` convert raw values to `% of guideline` |
| Overwhelmed by complex apps | Single-column mobile layout, stat tiles, minimal field count in food log form |

#### User Stories & Implementation Status

**"I can easily and quickly record my dietary intake — a record should be saved with just a few clicks."**

- **Implemented:** `FoodDiaryView.vue` provides a food search input backed by the FatSecret API. Selecting a food item pre-fills all nutritional values — David does not manually enter any macro numbers. The portion size and meal type are the only inputs required.
- **Design decision:** The date picker is capped at today, preventing future-date entries that would have created misleading diary data and confused the daily calorie view.

**"All records should be clearly displayed and arranged in chronological order."**

- **Implemented:** `FoodDiaryView.vue` groups entries by meal (Breakfast, Lunch, Dinner, Snacks) with per-meal calorie subtotals. The meal-section grouping replaces the original flat chronological list specifically because meal-grouped display communicates daily eating patterns more clearly than raw timestamps.

**"I can view the daily nutritional overview."**

- **Implemented:** The dashboard (`DashboardView.vue`) shows today's calorie intake vs. target prominently. `NutritionView.vue` provides the full breakdown with macro bar charts and micronutrient RDA bars. The information hierarchy of the dashboard (calorie ring first, macros second) directly serves David's need to "see daily calorie and nutrient balance" at a glance without reading detailed reports.

**"I can view the nutritional data trend for the week."**

- **Implemented:** `NutritionView.vue` includes a weekly trend chart. David can see whether his week is improving without manually comparing daily totals.

**"I can search for recipes based on ingredients."**

- **Implemented:** `RecipesView.vue` provides a free-text search bar and category/cuisine filters. The search operates over the recipe title and category fields.

**"I can receive brief and inspiring feedback."**

- **Implemented:** The toast notification system delivers short in-app messages on actions (e.g. "Meal saved"). Goal check-in acknowledgement messages also provide brief positive reinforcement. 

---

### Persona 3 — Lucy, A&E Nurse and Parent

**Context:** Lucy (34) works unpredictable A&E shifts. She needs quick family recipes and advance meal planning. She cannot buy ingredients during the week and wants to prep in bulk on days off. Her child is a picky eater.

**Pain points addressed:**

| Pain point | Feature addressing it |
|---|---|
| Relies on expensive ready-made meals | Recipe library with cook-at-home suggestions filterable by time |
| Too exhausted to plan each day | Meal Plan view (`MealPlanView.vue`) allows weekly plan creation in advance |
| Doesn't have time to track nutrition detail | Dashboard calorie summary is the minimum viable view — no mandatory deep engagement |

#### User Stories & Implementation Status

**"I can use a pre-written recipe, so that I don't have to waste time searching for one."**

- **Implemented:** `RecipesView.vue` presents a browsable recipe library loaded from a curated local JSON dataset. Recipe cards show prep time (`⏱ {{ recipe.time }}`), category, and cuisine so Lucy can filter by speed without opening each recipe. The "View Recipe" action loads full ingredients and method steps in a side panel without leaving the list.

**"I can meal prep for the week, so that I don't have to stress about cooking."**

- **Implemented:** `MealPlanView.vue` allows creating a named weekly meal plan and assigning meals to each day. The view was wired to the backend along with a dedicated `mealPlanStore.js`. Lucy can plan Sunday's prep session and reference the plan throughout the week.

**"I can incorporate more whole foods into meals, so that me and my family can be more fulfilled."**

- **Implemented:** The recipe library curates whole-food home-cooking recipes. The nutrition profile of each recipe (shown in the detail panel) displays fibre and protein values, which Lucy identified as priorities.

---

### Persona 4 — Margaret, Retired Teacher

**Context:** Margaret is in her 60s+, referred by her GP. She has mild eyesight decline, limited technical confidence, and prefers simple routines. Her goal is health management, not weight loss. She wants clear evidence of guideline compliance without data overload.

**Pain points addressed:**

| Pain point | Feature addressing it |
|---|---|
| Small fonts and cluttered interfaces | Bootstrap base font sizing, generous padding in all card components |
| Struggles to interpret nutritional guidelines | RDA percentage bars replace raw gram values |
| Overwhelmed by too much information | Information hierarchy: calorie status first, macro detail on separate `/nutrition` page |
| Limited technical confidence | Skip link, visible focus rings, consistent tab order — reduces dependence on mouse precision |

#### User Stories & Implementation Status

**"I want to record what I eat each day."**

- **Implemented:** `FoodDiaryView.vue` with FatSecret food search. The food search pre-fills all nutritional values from the database, meaning Margaret does not need to know what "macros" are or input any numbers beyond portion size.

**"I want to see a summary of my daily nutritional intake, so I can understand whether I am within recommended limits."**

- **Implemented:** The `.status-ok / .status-low / .status-high` colour system on nutrient rows in `NutritionView.vue` directly answers "am I within limits?" without requiring Margaret to interpret gram values. The RDA percentage bar (`45mg = 50% of guideline`) translates chemistry into actionable feedback.

**"I want to receive clear feedback from the system based on my dietary evidence."**

- **Implemented:** The professional assigned to Margaret (a role like Leslie, Persona 1) can send messages through `MessagesView.vue`. The system also surfaces status colour coding as implicit feedback.

**"I want a simple and accessible interface, so that I can use the system comfortably regardless of age or technical ability."**

- **Implemented:** The WCAG 2.1 AA audit commit was the most comprehensive response to this persona's needs:
  - Skip navigation link removes the need to tab through all nav links.
  - Global `*:focus-visible` ring with 3px outline makes keyboard position always visible — critical for users with reduced motor precision.
  - All colour contrast values meet or exceed 4.5:1 (most exceed 5:1), accommodating mild eyesight decline.
  - `aria-live` regions in `ToastContainer.vue` mean feedback is announced without requiring Margaret to look at a specific screen corner.
  - `prefers-reduced-motion` support respects OS-level accessibility settings she may have configured.
  - Automated WCAG testing via `tests/a11y.spec.js` (Playwright + axe-core) means these properties are regression-tested, not just one-time fixes.

---

### Persona 5 — Olivia, Senior Project Manager

**Context:** Olivia (29) skips meals due to work stress, relies on snacks and supplements, and wants to meal-prep on weekends so weekdays require no cooking decisions. She wants visible calorie data but minimal friction.

**Pain points addressed:**

| Pain point | Feature addressing it |
|---|---|
| Skips meals — "easier to skip than worry" | Dashboard calorie ring makes under-eating as visible as over-eating |
| Picky eater | Recipe filters (category, cuisine) allow narrowing to preferred food types |
| No time during weekdays | `MealPlanView.vue` supports Sunday advance planning for the week |

#### User Stories & Implementation Status

**"I want to use easy recipes, so that I can focus on my work."**

- **Implemented:** Recipe cards display prep time before the user opens the detail panel. Olivia can filter by time or category to find quick recipes. Ingredients and method steps are shown inline in the side panel — no external navigation required.

**"I want to see how many calories I consume, so I can see my health improvements."**

- **Implemented:** Dashboard calorie ring shows intake vs. target at a glance. Weekly trend chart in `NutritionView.vue` shows improvement over time. The trend chart specifically addresses Olivia's goal of tracking progress rather than just today's snapshot.

**"I want to plan my meals in advance, so that I don't have to worry about it on the spot."**

- **Implemented:** `MealPlanView.vue` with full CRUD for weekly plans, wired to the backend. Olivia can create a named plan on Sunday, assign meals to each day, and reference it during the week without re-opening the recipes view.

---

### Persona 6 — Daniel S., Weight-Loss Beginner

**Context:** Daniel (21) is a student who gained weight through irregular eating and late-night snacking. He wants to gradually lose 0.3–0.5kg per week using dietary habits alone (no gym). He needs encouraging feedback, weekly progress views, and budget-friendly food suggestions.

**Pain points addressed:**

| Pain point | Feature addressing it |
|---|---|
| Does not know how to estimate calorie intake | FatSecret API food search pre-calculates all values |
| Gets discouraged by slow results | Weekly trend charts show gradual progress rather than daily fluctuations |
| Underestimates snack consumption | Flat diary list captures every logged entry regardless of meal type |
| Budget constraints | Recipe library includes affordable home-cooking options with visible macro balance |

#### User Stories & Implementation Status

**"I want to log meals quickly, so that I can stay consistent without feeling overwhelmed."**

- **Implemented:** The food search field, portion entry, and meal-type selector constitute a 3-field form — the minimum viable logging interface.

**"I want to see my weekly calorie balance clearly visualised, so that I can understand whether I am progressing."**

- **Implemented:** `NutritionView.vue` weekly trend chart shows daily calorie totals over 7 days as a bar chart. This directly serves Daniel's stated preference for "weekly trends instead of daily pressure."

**"I want to receive positive reinforcement when I stay within my target range, so that I feel encouraged rather than judged."**

- **Implemented:** Toast notifications confirm successful actions with neutral-positive copy ("Meal saved successfully."). Goal check-in acknowledgement also provides brief positive copy. 

**"I want affordable meal suggestions aligned with weight-loss goals."**

- **Implemented:** The recipe recommendation strip on the dashboard suggests recipes based on remaining daily calories. This means that if Daniel has 400 kcal left for the day, the strip suggests recipes in that calorie range.

**"I want the system to focus on dietary habits rather than exercise intensity."**

- **Met by product scope:** The app has no exercise tracking module. All goals, metrics, and recommendations are dietary. This is a structural match to Daniel's non-goal ("does not want gym-based training programs").

---

### Persona 7 — Daniel A., Gym-Going Graduate Student

**Context:** Daniel (24) trains 4–5 times per week and needs to hit protein and calorie targets for muscle gain. He finds manual macro tracking confusing and wants to see whether his intake matches training goals.

#### User Stories & Implementation Status

**"As a health-conscious individual, I want to see how many calories I consume."**

- **Implemented:** Identical to Persona 6's calorie view. Dashboard ring, `NutritionView.vue` macro charts.

**"I want to plan my meals in advance."**

- **Implemented:** `MealPlanView.vue` — identical to Persona 5.

**Macro tracking for muscle gain:**
Daniel's specific need (hitting protein targets for lean muscle) is served by the macro system in `NutritionView.vue`:
- Protein, carbs, and fat are tracked individually with progress bars and `.status-ok / .status-low / .status-high` colour indicators.
- Goals (`GoalsView.vue`) allow setting a protein target, which then appears as a tracked goal with check-in history.
- The RDA percentage bar system gives "am I hitting enough protein?" feedback without requiring Daniel to remember target gram values.

## UX/UI Testing

Testing on the UI was conducted in multiple ways over the development of the project. Initially testing was just conducted on functionality of the site, but towards the end changes had to be made to consider WCAG compliance. User journey tests, accessibility and usability tests were all conducted by members of the group.
Tools like WAVE Web accessibility tool was used to ensure there was no WCAG errors present anywhere on the website.
<img width="1919" height="904" alt="image" src="https://github.com/user-attachments/assets/baca05a4-04c3-4f19-8007-366b08fbf3a9" />
<img width="1919" height="914" alt="image" src="https://github.com/user-attachments/assets/0117485e-d6e8-4f14-8ddf-88e33ca0702b" />

Manual testing was carried out across multiple screen sizes and browsers to ensure the interface remained functional and visually consistent. Feedback gathered during these sessions frequently resulted in iterative improvements to both the design and functionality of the frontend.
Accessibility testing also became an important aspect of refinement. Areas such as colour contrast, button visibility, semantic structure, and keyboard navigation were reviewed and improved where necessary to better align with accessibility best practices and WCAG principles.
The iterative nature of testing allowed usability issues to be identified early and reduced the likelihood of larger design problems emerging later in development.

### Automated Accessibility Testing

**Framework:** Playwright + `@axe-core/playwright`
**Standard:** WCAG 2.1 AA

The test suite covers **13 routes** across three authentication states:

| Category | Routes | Auth State |
|---|---|---|
| Public | `/`, `/register/professional`, `/verify-email`, `/verify-email/professional`, `/nonexistent-page` | None |
| Authenticated subscriber | `/dashboard`, `/diary`, `/nutrition`, `/meal-plans`, `/goals`, `/recipes`, `/messages`, `/profile` | Subscriber JWT |
| Professional | `/dashboard` | Professional JWT |


#### What axe-core Evaluates

axe-core performs rule-based static analysis of the live DOM. The `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa` tag sets collectively cover 50+ rules, including:

| Rule category | Examples evaluated |
|---|---|
| Colour contrast | Text vs. background ratios; UI component border vs. background |
| Keyboard operability | Focus-visible indicators; interactive elements reachable by Tab |
| ARIA validity | `aria-*` attribute values match permitted states; roles have required children |
| Form labels | Every `<input>`, `<select>`, `<textarea>` has an associated `<label>` or `aria-label` |
| Image alternatives | `<img>` elements have non-empty `alt`; decorative images marked `alt=""` or `aria-hidden` |
| Page structure | `<html lang>` present; unique `<main>` landmark; skip link targets exist |
| Document title | `<title>` is non-empty and describes the current page |
| Live regions | Dynamic content updates announced via `role="status"` or `role="alert"` |

All Tests pass on all the views