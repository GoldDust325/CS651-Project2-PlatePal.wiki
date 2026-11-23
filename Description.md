# Description

## 1. Project Development Overview

PlatePal Project 2 extends the React frontend developed in Project 1 into an Express, React, and Node.js (ERN) web application.

The project is organized into multiple development areas:

- **Frontend:** React components, meal-photo selection, audio recording, authentication, and user interaction.
- **Backend:** Express APIs, Firebase token verification, media validation, meal storage, and integration with the Python ADK service.
- **Database:** Google Firestore for storing user profiles and reviewed meal analyses.
- **AI Integration:** Google Gemini and Google ADK for meal analysis and personalized recommendations.
- **Cloud Deployment:** Google Cloud Run for hosting the frontend and backend.
- **Analytics and Logging:** Google Analytics and Google Cloud Logging for evaluating application usage and performance.

Development activities are tracked through GitHub Issues, feature branches, commits, and pull requests.

## 2. GitHub Commit History

The project uses GitHub to document code contributions, development progress, and changes merged into the main branch.

[[View PlatePal Commit History](https://github.com/GoldDust325/CS651-Project2-PlatePal/commits/main/)](https://github.com/GoldDust325/CS651-Project2-PlatePal/commits/main/)

**Commit History Screenshot:** To be added.

## 3. GitHub Issues Board Development History

GitHub Issues are used to organize development responsibilities, track implementation tasks, and document testing and integration requirements.

Five screenshots taken at different stages of development will be included to demonstrate how the Issues board changed over time.

- Screenshot 1: Initial project planning — pending evidence
- Screenshot 2: Early implementation — pending evidence
- Screenshot 3: Backend and database development — pending evidence
- Screenshot 4: Frontend and integration development — pending evidence
- Screenshot 5: Final development and testing — pending evidence

## 4. Major Application Code Files

### Backend

| File | Function |
|---|---|
| `server/index.js` | Initializes the Express server, middleware, and API routes. |
| `server/middleware/verifyFirebaseToken.js` | Verifies Firebase ID tokens and establishes the authenticated user's identity. |
| `server/routes/analyze.js` | Validates meal-photo and audio requests and forwards accepted requests for AI processing. |
| `server/routes/meals.js` | Provides authenticated meal creation, retrieval, updating, and deletion. |
| `server/routes/preferences.js` | Provides the API for updating companion preferences. |
| `server/routes/googlePhotos.js` | Handles authorized Google Photos image imports. |
| `server/services/googlePhotos.js` | Retrieves and validates selected Google Photos images. |
| `server/services/adkClient.js` | Communicates with the Python ADK service and validates its responses. |
| `server/schemas/analysis.schema.json` | Defines the shared request and response structures for meal analysis. |
| `server/tests/analysis.fixtures.json` | Provides shared JSON examples for validating the analysis contract. |

### Frontend

| File | Function |
|---|---|
| `frontend/react/App.jsx` | Provides the main React application interface. |
| `frontend/react/SignIn.jsx` | Provides the sign-in interface. |
| `frontend/react/components/LoginForm.jsx` | Displays the login form and handles submission through its parent component. |
| `frontend/react/components/MealPicker.jsx` | Provides meal-photo selection. |
| `frontend/react/components/MealPreview.jsx` | Displays the selected meal image. |
| `frontend/react/components/GooglePhotosGallery.jsx` | Displays Google Photos selections. |
| `frontend/react/hooks/useGooglePhotos.js` | Manages the Google Photos selection workflow. |
| `frontend/react/lib/googlePhotos.js` | Provides Google Photos integration utilities. |

### Configuration and Deployment

| File | Function |
|---|---|
| `frontend/vite.config.js` | Configures the frontend development server and production build. |
| `frontend/Dockerfile` | Defines the frontend container build. |
| `server/package.json` | Defines backend dependencies and test commands. |
| `frontend/package.json` | Defines frontend dependencies and build commands. |
| `README.md` | Provides the repository overview and setup information. |

## 5. Testing and Development Progress

Automated testing performed on November 22, 2026, produced the following results:

- Backend Node.js tests: 84 passed, 0 failed.
- JSON schema validations: 16 passed, 0 failed.
- Frontend automated tests: 6 passed, 0 failed.
- Frontend production build: Successful.
- Frontend npm audit: 0 reported vulnerabilities after the Vite security update.

Local Express health checks and local frontend-to-backend proxy tests also succeeded.

Full application integration testing remains in progress, including Firebase Authentication, Google Photos external-user access, Firestore persistence, and live Python ADK analysis.

## 6. Remaining Documentation

Before final submission, this page will be updated with:

- A screenshot of the GitHub commit history.
- Five genuine Issues board screenshots captured at different points in development.
- Additional major code files introduced during final integration.
- Final testing and development results.