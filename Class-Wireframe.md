## Class Diagram

```mermaid
classDiagram
  namespace auth {
    class AuthController:::controller {
      +login()
      +register()
      +verifyRegistration()
      +resendVerificationCode()
      +refreshToken()
      +logoutController()
    }
    class AuthService:::service {
      +authenticateUser()
      +registerUser()
      +verifyRegistrationCode()
      +resendRegistrationCode()
      +generateRefreshToken()
      +refreshAccessToken()
    }
    class AuthRoutes:::routes {
      +POST /login
      +POST /register
      +POST /register/verify
      +POST /register/resend
      +GET /refresh
      +POST /logout
    }
  }

  namespace diary {
    class DiaryController:::controller {
      +createEntry()
      +getSummary()
      +listDiaryEntries()
      +getDiaryEntryById()
      +createDiaryEntryItem()
      +updateDiaryEntryItem()
      +deleteEntry()
      +deleteEntryItem()
      +getDashboard()
      +createEntryWithRecipe()
      +createRecipeAsDiaryEntryItem()
    }
    class DiaryService:::service {
      +createDiaryEntry()
      +getNutritionSummary()
      +getWeeklyCaloryTrend()
      +listDiaryEntries()
      +getDiaryEntryById()
      +createDiaryEntryItem()
      +createCustomFoodAndGetPortionId()
      +createFoodItem()
      +createFoodPortion()
      +triggerGoalEvaluation()
      +updateDiaryEntryItem()
      +deleteExistingDiaryEntry()
      +deleteExistingDiaryEntryItem()
      +getDashboardDataForSubscriber()
      +createRecipeAsDiaryEntryItemService()
      +getRecommendedRecipes()
      +toNumber()
      +getSummaryRange()
    }
    class DiaryRepository:::repository {
      +insertDiaryEntry()
      +fetchSummaryData()
      +listDiaryEntries()
      +findDiaryEntryById()
      +checkDiaryEntryOwnership()
      +checkDiaryEntryItemOwnership()
      +createDiaryEntryItem()
      +updateDiaryEntryItem()
      +deleteDiaryEntry()
      +deleteDiaryEntryItem()
      +getDaysLogged()
      +insertFoodItem()
      +insertFoodPortion()
      +fetchWeeklyCalorieTrend()
      +checkExistingFoodItemByExternalId()
      +findRecipePortionForDiary()
    }
    class DiaryValidator:::validator {
      +getDiaryErrorStatus()
      +normalizePositiveInteger()
      +normalizePositiveNumber()
      +validateCreateDiaryEntryInput()
      +validateSummaryInput()
      +validateListDisplay()
      +validateEntryDetails()
      +validateNewEntryDetails()
      +validateUpdatedEntryItem()
      +validateDeletedDiaryEntryItem()
      +validateCreateFoodItemInput()
      +validateCreateFoodPortionInput()
      +validateUserIdForDashboard()
      +validateCreateRecipeAsDiaryEntryItemInput()
    }
    class DiaryRoutes:::routes {
      +POST /entries
      +GET /summary
      +GET /entries
      +GET /entries/:id
      +DELETE /entries/:id
      +POST /entries/:id/items
      +PATCH /entry-items/:itemId
      +DELETE /entry-items/:itemId
      +GET /dashboard
      +POST /entries/recipe/:recipeId
      +POST /entries/:id/recipe/:recipeId
    }
  }

  namespace goals {
    class GoalsController:::controller {
      +getGoals()
      +updateGoal()
      +deleteGoal()
      +createGoal()
      +listNutrients()
      +toggleGoalDone()
      +getGoalErrorStatus()
    }
    class GoalsService:::service {
      +getGoalsService()
      +updateUserGoal()
      +archiveUserGoal()
      +createUserGoal()
      +createGoalForSubscriber()
      +ensureDefaultGoalsForUser()
      +toggleGoalDoneForToday()
      +listNutrientsService()
      +evaluateGoalsForToday()
      +toDateOnly()
    }
    class GoalsRepository:::repository {
      +fetchGoals()
      +findNutrientById()
      +listNutrients()
      +findGoalByIdForSubscriber()
      +archiveGoal()
      +updateGoal()
      +insertGoal()
      +archiveGoalsForNutrient()
      +findGuidelinesByDemographic()
      +createManyGoals()
      +findGoalCheckInByDate()
      +createGoalCheckIn()
      +updateGoalCheckIn()
      +upsertGoalCheckIn()
      +toDateOnly()
    }
    class GoalsValidator:::validator {
      +getGoalErrorStatus()
      +normalizePositiveInteger()
      +normalizeNonNegativeNumber()
      +normalizeDateOnly()
      +normalizeSubscriberId()
      +normalizeGoalId()
      +normalizeBooleanQuery()
      +normalizeGoalIncludeQuery()
      +validateUpdateGoalInput()
      +validateCreateGoalInput()
    }
    class GoalsRoutes:::routes {
      +GET /nutrients
      +GET /
      +PATCH /
      +POST /
      +DELETE /:goalId
      +PATCH /:goalId/toggle-done
    }
  }

  namespace meal-plans {
    class MealPlansController:::controller {
      +createMealPlan()
      +listMealPlans()
      +getMealPlanById()
      +addPlanItem()
      +deleteMealPlan()
    }
    class MealPlansService:::service {
      +createMealPlanService()
      +listMealPlansService()
      +getMealPlanByIdService()
      +addPlanItemService()
      +deleteMealPlanService()
    }
    class MealPlansRepository:::repository {
      +createMealPlan()
      +listMealPlans()
      +getMealPlanById()
      +deleteMealPlan()
      +addPlanItem()
    }
    class MealPlansValidator:::validator {
      +validateCreateMealPlanInput()
      +validateListMealPlansInput()
      +validateGetMealPlanByIdInput()
      +validateDate()
      +validatePlanItem()
    }
    class MealPlansRoutes:::routes {
      +POST /
      +GET /
      +GET /:planId
      +DELETE /:planId
      +POST /:planId/addItem
    }
  }

  namespace professional {
    class ProfessionalController:::controller {
      +setAsProfessional()
      +inviteClient()
      +listClients()
      +removeClient()
      +getClientSummary()
      +getClientDashboard()
      +sendMessage()
      +listMessages()
      +setGoal()
      +listGoals()
      +listInvitations()
      +shareRecipe()
      +listSharedRecipes()
    }
    class ProfessionalService:::service {
      +setUserAsProfessional()
      +inviteClientToProfessional()
      +getProfessionalClients()
      +removeProfessionalClient()
      +getClientSummaryForProfessional()
      +getClientDashboardForProfessional()
      +sendMessageToClient()
      +getMessagesWithClient()
      +setGoalForClient()
      +getClientGoalsForProfessional()
      +shareRecipeWithClient()
    }
    class ProfessionalRepository:::repository {
      +updateRoleToProfessional()
      +findProfessionalClientLink()
      +createProfessionalClientLink()
      +listProfessionalClients()
      +deleteProfessionalClientLink()
      +insertMessage()
      +listMessages()
      +createSharedRecipe()
      +listSharedRecipes()
    }
    class ProfessionalValidator:::validator {
      +getProfessionalErrorStatus()
      +normalizePositiveInteger()
      +validateProfessionalId()
      +validateClientId()
      +validateInviteClientInput()
      +validateRelationshipInput()
      +validateListClientsInput()
      +validateSummaryInput()
      +validateMessageInput()
      +validateSetGoalInput()
      +validateRecipeId()
    }
    class ProfessionalRoutes:::routes {
      +PATCH /setAsProfessional
      +POST /client-invitations
      +GET /client-invitations
      +GET /clients
      +DELETE /clients/:clientId
      +GET /clients/:clientId/summary
      +GET /clients/:clientId/dashboard
      +POST /clients/:clientId/messages
      +GET /clients/:clientId/messages
      +POST /clients/:clientId/shared-recipes
      +GET /clients/:clientId/shared-recipes
      +POST /clients/:clientId/goals
      +GET /clients/:clientId/goals 
    }
  }

  namespace client {
    class ClientController:::controller {
      +acceptInvitation()
      +rejectInvitation()
      +listProfessionals()
      +removeProfessional()
      +sendMessage()
      +listMessages()
      +listInvitations()
      +listSharedRecipes()
    }
    class ClientService:::service {
      +acceptInvitationService()
      +rejectInvitationService()
      +listProfessionalsService()
      +removeProfessionalService()
      +sendMessageToProfessional()
      +listMessagesService()
      +ensureProfessionalClientRelation()
      +listSharedRecipesService()
    }
    class ClientRepository:::repository {
      +findProfessionalClientLink()
      +acceptProfessionalInvitation()
      +rejectProfessionalInvitation()
      +listClientProfessionals()
      +disableProfessionalClientLink()
      +insertMessage()
      +listMessages()
      +listSharedRecipes()
    }
    class ClientValidator:::validator {
      +getClientErrorStatus()
      +normalizePositiveInteger()
      +validateClientId()
      +validateProfessionalId()
      +validateClientProfessionalInput()
      +validateMessageInput()
    }
    class ClientRoutes:::routes {
      +POST /client-invitations/:id/accept
      +POST /client-invitations/:id/reject
      +GET /client-invitations
      +GET /professionals
      +DELETE /professionals/:professionalId
      +POST /professionals/:id/messages
    }
  }

  namespace recipes {
    class RecipesController:::controller {
      +listRecipes()
      +getRecipeById()
      +submitRecipeReview()
      +toggleRecipeFavorite()
      +toggleRecipeUsage()
      +getFavoriteRecipes()
      +getUsedRecipes()
    }
    class RecipesService:::service {
      +listRecipesService()
      +getRecipeByIdService()
      +submitRecipeReviewService()
      +toggleRecipeFavoriteService()
      +toggleRecipeUsageService()
      +getFavoriteRecipesService()
      +getUsedRecipesService()
      +processReturnedRecipes()
    }
    class RecipesRepository:::repository {
      +listRecipes()
      +findRecipeById()
      +createRecipeReview()
      +toggleRecipeFavorite()
      +favoriteExists()
      +toggleRecipeUsage()
      +usageExists()
    }
    class RecipesValidator:::validator {
      +normalizePositiveInteger()
      +validateListRecipesInput()
      +validatePositiveInteger()
      +validateReviewInput()
    }
    class RecipesRoutes:::routes {
      +GET /
      +GET /favorites
      +GET /used
      +GET /:id
      +POST /:id/reviews
      +POST /:id/favorite
      +POST /:id/usage
    }
  }

  AuthRoutes --> AuthController
  AuthController --> AuthService
  AuthService --> GoalsService

  ClientRoutes --> ClientController
  ClientController --> ClientService
  ClientController --> ClientValidator
  ClientService --> ClientRepository

  DiaryRoutes --> DiaryController
  DiaryController --> DiaryService
  DiaryController --> DiaryValidator
  DiaryService --> DiaryRepository
  DiaryService --> GoalsService
  DiaryService --> GoalsRepository
  DiaryService --> RecipesRepository

  GoalsRoutes --> GoalsController
  GoalsController --> GoalsService
  GoalsController --> GoalsValidator
  GoalsService --> GoalsRepository

  MealPlansRoutes --> MealPlansController
  MealPlansController --> MealPlansService
  MealPlansController --> MealPlansValidator
  MealPlansService --> MealPlansRepository

  ProfessionalRoutes --> ProfessionalController
  ProfessionalController --> ProfessionalService
  ProfessionalController --> ProfessionalValidator
  ProfessionalService --> ProfessionalRepository
  ProfessionalService --> DiaryService
  ProfessionalService --> GoalsService

  RecipesRoutes --> RecipesController
  RecipesController --> RecipesService
  RecipesController --> RecipesValidator
  RecipesService --> RecipesRepository

  class AuthError
  class UserNotFoundError
  UserNotFoundError --|> AuthError
```
