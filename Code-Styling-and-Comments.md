## Naming conventions

We use lower camel case for JavaScript functions and variables. For example, `createMealFormData` builds the meal upload, and `companionStyle` holds the user's selected coaching style. React components use PascalCase, as in `MealPicker` and `MealPreview`. In the Python agent service, functions follow Python's snake_case convention, as in `get_recent_meals`. [Meal upload code](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/frontend/react/lib/mealAnalysisContract.js) · [Agent history code](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/adk_service/history.py)

## Comments

We use comments throughout the project to explain decisions that a reader might otherwise have to infer. In the Google Photos code, a comment explains why the access token stays in memory. In the Express client, another explains why the backend waits slightly longer than the agent service before timing out. These notes give teammates context when they change how the services communicate. [Google Photos code](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/frontend/react/lib/googlePhotos.js) · [Express agent client](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/services/adkClient.js)

## Project structure

The folders follow the path of a meal through PlatePal. In `frontend/react/`, the user picks a photo, previews it and submits it for analysis. In `server/`, Express routes receive the request and call services that handle Gemini agent requests or Firestore storage. In `adk_service/`, the Python agents identify foods, coach the user and suggest goals. The shared schema in `server/schemas/` describes the analysis fields the frontend displays. [Source code directory guide](Code#source-code-directories)