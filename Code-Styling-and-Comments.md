## Naming Conventions

We use lower camel case for JavaScript functions and variables. For example, `createMealFormData` builds the meal upload, and `companionStyle` holds the user's selected coaching style. React components use PascalCase, as in `MealPicker` and `MealPreview`.

<img width="278" height="479" alt="ReactNaming" src="https://github.com/user-attachments/assets/c35b8710-3c8e-4e8e-80eb-e83d81ac972d" />
<img width="266" height="380" alt="jsNaming" src="https://github.com/user-attachments/assets/f9d6209b-4187-4387-a85c-d7d3edb937d4" />



## Comments

Comments are in every function and throughout the code to explain important details and identifiers.

<img width="1062" height="766" alt="comments" src="https://github.com/user-attachments/assets/38b7ae82-ee70-4982-aea5-48b0bcd07491" />


## Project Structure

The folders follow the path of a meal through PlatePal. In `frontend/react/`, the user picks a photo, previews it and submits it for analysis. In `server/`, Express routes receive the request and call services that handle Gemini agent requests or Firestore storage. In `adk_service/`, the Python agents identify foods, coach the user and suggest goals. The shared schema in `server/schemas/` describes the analysis fields the frontend displays.