## Database Schema ##

```mermaid
erDiagram

    user {
        integer user_id PK
        varchar full_name
        varchar email
        varchar password_hash
        enum role
        timestamp created_at
    }

    professional_client {
        integer id PK
        integer professional_id FK
        integer subscriber_id FK
        timestamp assigned_at
    }

    food_item {
        integer food_item_id PK
        varchar name
        varchar brand
        enum source
        varchar external_id
        integer created_by_user_id FK
        timestamp created_at
    }

    food_portion {
        integer portion_id PK
        integer food_item_id FK
        varchar description
        decimal weight_g
    }

    food_portion_nutrient {
        integer id PK
        integer portion_id FK
        integer nutrient_id FK
        decimal amount
    }

    nutrient {
        integer nutrient_id PK
        varchar code
        varchar name
        varchar unit
        enum type
    }

    diary_entry {
        integer diary_entry_id PK
        integer subscriber_id FK
        timestamp consumed_at
        enum meal_type
        varchar notes
    }

    diary_entry_item {
        integer id PK
        integer diary_entry_id FK
        integer portion_id FK
        decimal quantity
    }

    message {
        integer id PK
        integer professional_id FK
        integer subscriber_id FK
        text message
        enum sentBy
        timestamp created_at
    }

    nutrition_goal {
        integer goal_id PK
        integer subscriber_id FK
        integer nutrient_id FK
        enum source
        enum status
        decimal target_min
        decimal target_max
        integer set_by_professional_id FK
        date start_date
        date end_date
        varchar notes
        timestamp created_at
    }

    guideline {
        integer guideline_id PK
        integer nutrient_id FK
        enum demographic
        decimal min_value
        decimal max_value
        varchar source
    }

    risk_rule {
        integer rule_id PK
        varchar name
        varchar description
        integer nutrient_id FK
        enum comparator
        decimal threshold_min
        decimal threshold_max
        integer window_days
        enum severity
        boolean is_active
    }

    client_risk_snapshot {
        integer snapshot_id PK
        integer subscriber_id FK
        integer rule_id FK
        enum risk_level
        decimal score
        varchar reason
        timestamp computed_at
    }

    recipe {
        integer recipe_id PK
        varchar title
        text instructions
    }

    ingredient {
        integer ingredient_id PK
        varchar name
    }

    recipe_ingredient {
        integer id PK
        integer recipe_id FK
        integer ingredient_id FK
        varchar quantity
    }

    recipe_favorite {
        integer id PK
        integer subscriber_id FK
        integer recipe_id FK
        timestamp created_at
    }

    recipe_assignment {
        integer assignment_id PK
        integer professional_id FK
        integer subscriber_id FK
        integer recipe_id FK
        varchar note
        enum status
        timestamp assigned_at
    }

    recipe_rating {
        integer rating_id PK
        integer subscriber_id FK
        integer recipe_id FK
        integer rating
        timestamp created_at
    }

    recipe_comment {
        integer comment_id PK
        integer subscriber_id FK
        integer recipe_id FK
        text comment
        timestamp created_at
    }

    plan {
        integer plan_id PK
        integer subscriber_id FK
        enum plan_type
        date start_date
        date end_date
        timestamp created_at
    }

    plan_item {
        integer plan_item_id PK
        integer plan_id FK
        date planned_date
        enum meal_type
        integer recipe_id FK
        integer servings
    }

    user ||--o{ professional_client : professional_id
    user ||--o{ professional_client : subscriber_id

    user ||--o{ food_item : created_by_user_id
    food_item ||--o{ food_portion : food_item_id
    food_portion ||--o{ food_portion_nutrient : portion_id
    nutrient ||--o{ food_portion_nutrient : nutrient_id

    user ||--o{ diary_entry : subscriber_id
    diary_entry ||--o{ diary_entry_item : diary_entry_id
    food_portion ||--o{ diary_entry_item : portion_id

    user ||--o{ nutrition_goal : subscriber_id
    user ||--o{ nutrition_goal : set_by_professional_id
    nutrient ||--o{ nutrition_goal : nutrient_id

    nutrient ||--o{ guideline : nutrient_id

    nutrient ||--o{ risk_rule : nutrient_id
    user ||--o{ client_risk_snapshot : subscriber_id
    risk_rule ||--o{ client_risk_snapshot : rule_id

    recipe ||--o{ recipe_ingredient : recipe_id
    ingredient ||--o{ recipe_ingredient : ingredient_id

    user ||--o{ recipe_favorite : subscriber_id
    recipe ||--o{ recipe_favorite : recipe_id

    user ||--o{ recipe_assignment : professional_id
    user ||--o{ recipe_assignment : subscriber_id
    recipe ||--o{ recipe_assignment : recipe_id

    user ||--o{ recipe_rating : subscriber_id
    recipe ||--o{ recipe_rating : recipe_id

    user ||--o{ recipe_comment : subscriber_id
    recipe ||--o{ recipe_comment : recipe_id

    user ||--o{ plan : subscriber_id
    plan ||--o{ plan_item : plan_id
    recipe ||--o{ plan_item : recipe_id
```