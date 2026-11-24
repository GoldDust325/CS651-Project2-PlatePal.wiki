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

The following screenshots document five stages of project development, demonstrating how the Issues board evolved throughout the project.


### 3.1 Initial Project Planning

**Figure 1A. Initial GitHub Issues board setup.**

<img width="1647" height="955" alt="Screenshot 2026-11-16 181826" src="https://github.com/user-attachments/assets/df54376e-2e1c-49d7-ace9-27866eaaf324" />

*Figure 1A shows the GitHub Issues board during the initial planning stage of Project 2. The board lists the early backend and frontend implementation tasks created to organize development responsibilities.*



**Figure 1B. Frontend development and cloud deployment planning.**
<img width="1103" height="878" alt="Screenshot 2026-11-16 181846" src="https://github.com/user-attachments/assets/77e208b3-3f16-49c9-9542-a6cff7816b63" />

*Figure 1B shows the continuation of the initial GitHub Issues board, highlighting planned frontend components, Google Photos integration, audio recording, Cloud Run deployment, and authenticated Firestore access.*


**Figure 1C. Database, AI agent, and analytics planning.**
<img width="1617" height="944" alt="Screenshot 2026-11-16 181912" src="https://github.com/user-attachments/assets/f1d3091a-9460-4df8-ad07-c565bc4f99ef" />

*Figure 1C shows the second page of the initial GitHub Issues board, highlighting planned Firestore database services, ADK Meal Coach implementation, personalized coaching styles, analytics tracking, and AI comparison and evaluation requirements.*



### 3.2 Early Implementation

**Figure 2. Early implementation and GitHub Issues activity (November 19, 2026).**
<img width="1673" height="945" alt="Screenshot 2026-11-19 222506" src="https://github.com/user-attachments/assets/1c879b84-0741-4647-95b7-7a3682e0a133" />
*Figure 2 shows the GitHub Issues board during the early implementation stage on November 19, 2026. The Recent Activity view displays 13 recently updated issues, reflecting development activity across backend API routes, Firebase authentication, Google Photos integration, Firestore database services, and cloud deployment. Contributor assignments and issue comments demonstrate the transition from project planning to active implementation.*

**Figure 2B. Assigned backend development responsibilities (November 19, 2026).**

<img width="1799" height="945" alt="Screenshot 2026-11-19 222430" src="https://github.com/user-attachments/assets/8c17bd79-fce0-4dc0-bc9b-109102b62cea" />
*Figure 2B shows the Assigned to Me view of the GitHub Issues board on November 19, 2026. Six backend issues were assigned to the contributor, covering Express server configuration, meal analysis API implementation, Firebase token verification, authorized Google Photos retrieval, user preference management, and the shared JSON analysis contract. Issue comments provide evidence of ongoing development activity.*


**Figure 2C. Early code integration and repository development (November 19, 2026).**

<img width="1454" height="948" alt="Screenshot 2026-11-19 222623" src="https://github.com/user-attachments/assets/95587424-7a2e-4aed-bd8c-d48454f50529" />
*Figure 2C shows the PlatePal main branch on November 19, 2026, following the successful merge of pull request #54. The repository contains 37 commits and nine branches, with visible contributions related to backend implementation, shared analysis contract fixtures, Google Photos retrieval, Docker configuration, and Cloud Run deployment documentation.*



### 3.3 Backend and Database Development

**Figure 3A. Express backend foundation and shared middleware implementation (November 18, 2026).**

<img width="1621" height="910" alt="Screenshot 2026-11-18 104655" src="https://github.com/user-attachments/assets/9c81084d-185c-48cd-aded-2292a2bdc324" />
*Figure 3A documents pull request #38 for BE-01, which established the initial Express backend foundation for PlatePal Project 2. The implementation included shared middleware, CORS configuration, environment variable management, request size limits, structured error handling, and the health check endpoint. The pull request also documented backend setup and testing procedures.*

**Figure 3B. Meal analysis API requirements and acceptance criteria (November 18, 2026).**
<img width="1920" height="1080" alt="Screenshot 2026-11-18 084609" src="https://github.com/user-attachments/assets/88843ffc-e108-45bf-bae6-6cfc94a95df0" />
*Figure 3B documents GitHub Issue #31 (BE-02), which defines the implementation requirements for the POST /api/analyze endpoint. The requirements include authenticated photo and audio submissions, multipart form handling, media validation, Python ADK integration, structured analysis responses, and safe error handling. The issue also establishes acceptance criteria for real media processing and rejection of invalid or unauthenticated requests.*

**Figure 3C. Firebase authentication and backend security implementation.**
<img width="1135" height="846" alt="BE-03" src="https://github.com/user-attachments/assets/1cd7b294-cb83-4097-b348-3b51df9fbe0e" />

*Figure 3C documents the successful merge of pull request #40 for BE-03, implementing Firebase ID token verification middleware and authentication protection within the PlatePal Express backend. The implementation established trusted user identities, protected the analysis, meals, and preferences endpoints, and introduced structured authentication error responses. Reported testing results included successful manual API tests, automated authentication tests, and regression tests with zero failures.*


### 3.4 Frontend and Integration Development

### 3.5 Final Development and Testing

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