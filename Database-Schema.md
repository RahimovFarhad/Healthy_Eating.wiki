## Database Schema ##

```mermaid
erDiagram

    user {
        int user_id PK
        varchar full_name
        varchar email
        varchar password_hash
        UserRole role
        timestamp created_at
    }

    pending_registration {
        int id PK
        varchar email
        varchar full_name
        varchar password_hash
        varchar verification_code_hash
        timestamp code_expires_at
        int attempt_count
        int resend_count
        timestamp last_sent_at
        timestamp created_at
    }

    refresh_token {
        int id PK
        int user_id FK
        varchar token
        varchar jti
        timestamp expires_at
        timestamp created_at
    }

    professional_client {
        int id PK
        int professional_id FK
        int subscriber_id FK
        ProfessionalClientStatus status
        timestamp assigned_at
    }

    food_item {
        int food_item_id PK
        varchar name
        varchar brand
        FoodSource source
        varchar external_id
        int created_by_user_id FK
        timestamp created_at
    }

    nutrient {
        int nutrient_id PK
        varchar code
        varchar name
        varchar unit
        NutrientType type
    }

    food_portion {
        int portion_id PK
        int food_item_id FK
        varchar description
        decimal weight_g
    }

    food_portion_nutrient {
        int id PK
        int portion_id FK
        int nutrient_id FK
        decimal amount
    }

    diary_entry {
        int diary_entry_id PK
        int subscriber_id FK
        timestamp consumed_at
        MealType meal_type
        varchar notes
    }

    diary_entry_item {
        int id PK
        int diary_entry_id FK
        int portion_id FK
        decimal quantity
    }

    message {
        int id PK
        int professional_id FK
        int subscriber_id FK
        text message
        MessageSender sent_by
        timestamp created_at
    }

    nutrition_goal {
        int goal_id PK
        int subscriber_id FK
        int nutrient_id FK
        GoalSource source
        GoalStatus status
        decimal target_min
        decimal target_max
        int set_by_professional_id FK
        date start_date
        date end_date
        varchar notes
        timestamp created_at
    }

    goal_check_in {
        int check_in_id PK
        int goal_id FK
        date date
        boolean is_done
        timestamp created_at
        timestamp updated_at
    }

    guideline {
        int guideline_id PK
        int nutrient_id FK
        Demographic demographic
        varchar source
        decimal min_value
        decimal max_value
    }

    recipe {
        int recipe_id PK
        varchar title
        varchar category
        varchar cuisine
        int servings
        varchar cook_time
        varchar image
        text instructions
        int kcal
        decimal protein
        decimal carbs
        decimal sugars
        decimal fat
        decimal saturated_fat
        decimal salt
        decimal fibre
    }

    ingredient {
        int ingredient_id PK
        varchar name
    }

    recipe_ingredient {
        int id PK
        int recipe_id FK
        int ingredient_id FK
        varchar quantity
    }

    recipe_favorite {
        int id PK
        int subscriber_id FK
        int recipe_id FK
        timestamp created_at
    }

    recipe_review {
        int review_id PK
        int subscriber_id FK
        int recipe_id FK
        int rating
        text comment
        timestamp created_at
    }

    recipe_share {
        int id PK
        int professional_id FK
        int subscriber_id FK
        int recipe_id FK
        text comment
        RecipeStatus status
        timestamp shared_at
    }

    recipe_usage {
        int id PK
        int subscriber_id FK
        int recipe_id FK
    }

    plan {
        int plan_id PK
        int subscriber_id FK
        PlanType plan_type
        date start_date
        date end_date
        timestamp created_at
    }

    plan_item {
        int plan_item_id PK
        int plan_id FK
        date planned_date
        MealType meal_type
        int recipe_id FK
        int servings
    }

    user ||--o{ refresh_token : user_id

    user ||--o{ professional_client : professional_id
    user ||--o{ professional_client : subscriber_id

    user ||--o{ food_item : created_by_user_id

    food_item ||--o{ food_portion : food_item_id

    food_portion ||--o{ food_portion_nutrient : portion_id
    nutrient ||--o{ food_portion_nutrient : nutrient_id

    user ||--o{ diary_entry : subscriber_id

    diary_entry ||--o{ diary_entry_item : diary_entry_id
    food_portion ||--o{ diary_entry_item : portion_id

    user ||--o{ message : professional_id
    user ||--o{ message : subscriber_id

    user ||--o{ nutrition_goal : subscriber_id
    user ||--o{ nutrition_goal : set_by_professional_id
    nutrient ||--o{ nutrition_goal : nutrient_id

    nutrition_goal ||--o{ goal_check_in : goal_id

    nutrient ||--o{ guideline : nutrient_id

    recipe ||--o{ recipe_ingredient : recipe_id
    ingredient ||--o{ recipe_ingredient : ingredient_id

    user ||--o{ recipe_favorite : subscriber_id
    recipe ||--o{ recipe_favorite : recipe_id

    user ||--o{ recipe_review : subscriber_id
    recipe ||--o{ recipe_review : recipe_id

    user ||--o{ recipe_share : professional_id
    user ||--o{ recipe_share : subscriber_id
    recipe ||--o{ recipe_share : recipe_id

    user ||--o{ recipe_usage : subscriber_id
    recipe ||--o{ recipe_usage : recipe_id

    user ||--o{ plan : subscriber_id

    plan ||--o{ plan_item : plan_id
    recipe ||--o{ plan_item : recipe_id
```