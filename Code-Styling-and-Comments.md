## Naming conventions

We use lower camel case for JavaScript functions and variables. For example, `createMealFormData` builds the meal upload, and `companionStyle` holds the user's selected coaching style. React components use PascalCase, as in `MealPicker` and `MealPreview`.

## Comments

Comments are in every function and throughout the code to explain important details and identifiers.

## Project structure

The folders follow the path of a meal through PlatePal. In `frontend/react/`, the user picks a photo, previews it and submits it for analysis. In `server/`, Express routes receive the request and call services that handle Gemini agent requests or Firestore storage. In `adk_service/`, the Python agents identify foods, coach the user and suggest goals. The shared schema in `server/schemas/` describes the analysis fields the frontend displays. [Source code directory guide](Code#source-code-directories)