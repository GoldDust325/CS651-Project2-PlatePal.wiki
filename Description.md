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

[View PlatePal Commit History](https://github.com/GoldDust325/CS651-Project2-PlatePal/commits/main/)

**Figure CH-1A. Recent commit history and application integration.**

<img width="982" height="905" alt="Commit-H1" src="https://github.com/user-attachments/assets/d3fd1864-4ac6-417b-9457-69c891933e0c" />

*Figure CH-1A shows the PlatePal Project 2 main branch commit history from November 19 through November 22, 2026. The recorded contributions include Google Photos integration, shared JSON analysis contract fixtures, Firebase authentication, the Meal History interface, frontend security updates, and meal analysis contract integration. The commit history documents individual contributions and successful pull request merges into the main branch.*

**Figure CH-1B. Backend, frontend, database, and cloud development commit history.**

<img width="970" height="948" alt="Commit-H2" src="https://github.com/user-attachments/assets/560eda9f-2bdf-4992-ad3e-8ce1d8f7989d" />

*Figure CH-1B shows the PlatePal Project 2 commit history during active implementation on November 19, 2026. Contributions include authenticated Meal CRUD API routes, companion preferences, the Express-to-ADK service client, Firestore data access security, initial React frontend implementation, Docker containerization, Cloud Run deployment documentation, and cloud IAM security configuration. The recorded commits and pull request merges demonstrate coordinated development across multiple application components.*

**Figure CH-1C. Initial repository setup and foundational backend development.**

<img width="995" height="845" alt="Commit-H3" src="https://github.com/user-attachments/assets/e61b9cbd-d6dc-4e3f-b081-3ae223f23170" />

*Figure CH-1C shows the earliest PlatePal Project 2 commit history from October 11 through November 19, 2026. The recorded contributions include repository initialization, proposal documentation, Express backend configuration, shared JSON analysis contract implementation, Firebase authentication middleware, and initial Firestore database development. The commit history identifies individual contributors and records the integration of foundational backend components into the main branch.*

### 2.1 Individual Contributor Statistics

GitHub contributor statistics provide an additional view of project development activity.

**Figure CH-2. PlatePal Project 2 GitHub contributor statistics captured on November 29, 2026.**

<!-- INSERT GitHub-Contributor-Statistics-Nov29-2026 -->

| Contributor | GitHub Username | Commits | Lines Added | Lines Deleted |
|---|---|---:|---:|---:|
| Shiv Shankar Yadav | shivshankar123 | 61 | 3,790 | 273 |
| Matthew Chou | MatthewChou | 20 | 1,879 | 144 |
| Michelle Golden | GoldDust325 | 15 | 8,638 | 228 |
| Victor Ly | Vly03 | 7 | 6,157 | 113 |

The displayed reporting period ended on November 28, 2026, and excludes merge commits.

Commit counts and lines changed provide quantitative indicators of repository activity but do not independently measure individual effort, code
quality, or development complexity.

Additional contributions include application testing, integration troubleshooting, database verification, cloud deployment, issue management, and technical documentation.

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

<img width="822" height="894" alt="BE-02" src="https://github.com/user-attachments/assets/8eaf5680-56d8-4861-a288-9ad7a72602ff" />


*Figure 3B documents GitHub Issue #31 (BE-02), which defines the implementation requirements for the POST /api/analyze endpoint. The requirements include authenticated photo and audio submissions, multipart form handling, media validation, Python ADK integration, structured analysis responses, and safe error handling. The issue also establishes acceptance criteria for real media processing and rejection of invalid or unauthenticated requests.*

**Figure 3C. Firebase authentication and backend security implementation.**

<img width="1135" height="846" alt="BE-03" src="https://github.com/user-attachments/assets/1cd7b294-cb83-4097-b348-3b51df9fbe0e" />

*Figure 3C documents the successful merge of pull request #40 for BE-03, implementing Firebase ID token verification middleware and authentication protection within the PlatePal Express backend. The implementation established trusted user identities, protected the analysis, meals, and preferences endpoints, and introduced structured authentication error responses. Reported testing results included successful manual API tests, automated authentication tests, and regression tests with zero failures.*

**Figure 3D. Authorized Google Photos retrieval service implementation.**

<img width="827" height="948" alt="BE-04" src="https://github.com/user-attachments/assets/284e9937-877a-4161-ae64-cf3f9ab9c721" />

*Figure 3D documents the successful merge of pull request #53 for BE-04, implementing the authorized Google Photos retrieval service. The implementation included OAuth access-token validation, selected-media retrieval, supported image format validation, trusted download URL restrictions, image-size limits, file signature verification, and secure error handling. Automated backend testing and schema validation produced 89 successful checks with zero failures.*

**Figure 3E. Meal CRUD API development and technical documentation.**

<img width="821" height="947" alt="BE-05" src="https://github.com/user-attachments/assets/ce75a660-e266-4310-942e-e8fa0a4cef08" />

*Figure 3E documents the successful merge of pull request #50 for BE-05, which added technical documentation for the Meal CRUD API. The documentation covers POST, GET, PATCH, and DELETE endpoints, Firebase authentication, user-scoped Firestore access, JSON schema validation, error handling, and automated testing. The previously verified backend test suite reported 50 out of 50 tests passing. The documentation also identifies pending live Firebase, Firestore, and frontend integration testing.*


**Figure 3F. Companion preferences API implementation and testing.**

<img width="819" height="945" alt="BE-06" src="https://github.com/user-attachments/assets/d2adf438-285d-4cbc-be0a-cf0ecd905279" />

*Figure 3F documents the successful merge of pull request #51 for BE-06, implementing the authenticated Companion Preferences API. The PATCH /api/preferences endpoint supports Casual, Strict, and Athlete coaching styles, validates user selections, and uses the trusted Firebase UID for user-specific Firestore updates while preserving existing profile fields. All 10 companion preferences tests and all 60 backend tests passed. Live Firebase authentication, preference persistence, cross-user isolation, and frontend integration remained pending at this stage.*

**Figure 3G. Express-to-ADK service client implementation and testing.**

**Figure 3G. Express-to-ADK service client implementation and testing.**

<img width="803" height="941" alt="BE-07" src="https://github.com/user-attachments/assets/3a77fcf0-bc88-4794-8ecb-476bcb7caf57" />

*Figure 3G documents the successful merge of pull request #43 for BE-07, implementing the Express-to-ADK service client. The implementation included configurable service URLs, request timeouts, connection error handling, JSON schema validation, and automated testing. All 40 reported tests passed. Live Python ADK integration, authenticated Cloud Run service-to-service communication, and connection to the Express analysis endpoint remained pending at this stage.*


**Figure 3H. Shared JSON analysis contract fixtures and validation.**

<img width="796" height="941" alt="BE-08" src="https://github.com/user-attachments/assets/60df62b1-4e80-4f5c-9724-239fc0896dd4" />

*Figure 3H documents the successful merge of pull request #54 for BE-08, correcting the shared JSON analysis contract fixture export to include all 16 validation examples. The fixtures cover image and audio conflicts, user corrections, and invalid response scenarios while preserving the existing JSON schema and API behavior. All 89 reported validation checks and automated backend tests passed with zero failures. End-to-end integration with React and the Python ADK service remained pending at this stage.*


**Figure 3I. Firestore database schema and user profile configuration.**

<img width="809" height="851" alt="DB-01" src="https://github.com/user-attachments/assets/b99536c0-1842-4736-bb37-cfaa246eff20" />

*Figure 3I documents the successful merge of pull request #41 for DB-01, which added Firestore database schema documentation. The reported work included Firebase project configuration, production-mode security rules, user profiles, nested meal documents, nutritional estimates, corrections, and timestamps. The database structure was aligned with the shared BE-08 JSON analysis contract. Express backend integration, real Firebase authentication testing, and user-specific meal history retrieval remained pending at this stage.*


**Figure 3J. Firestore meal storage service implementation and testing.**

<img width="800" height="907" alt="DB-02" src="https://github.com/user-attachments/assets/4b0a0935-72b9-44d1-83ed-c0b0be604e2b" />

*Figure 3J documents the successful merge of pull request #42 for DB-02, implementing the Firestore meal storage service. The implementation supports saving, retrieving, updating, and deleting meal records, validates reviewed analysis results, and organizes meal records under individual user accounts. All eight unit tests passed, and live Firestore testing successfully verified database operations. Express API integration, deployed frontend persistence, and cross-user access verification remained pending at this stage.*


**Figure 3K. Firestore data access security and authorization documentation.**

<img width="801" height="935" alt="DB-03" src="https://github.com/user-attachments/assets/528715e9-fd50-4c27-8433-693d469572d2" />


*Figure 3K documents the successful merge of pull request #44 for DB-03, which added Firestore data access security documentation. The documentation covers Firebase ID token verification, user-specific database operations using verified Firebase UIDs, production-mode security rules, and Express backend security requirements. Reported authentication tests, Firestore unit tests, and live database CRUD operations passed successfully. Cross-user access testing, least-privilege Cloud Run permissions, and complete application security verification remained pending at this stage.*

The backend and database development stages established the Express API foundation, Firebase authentication, authorized media retrieval, meal storage, companion preferences, and the shared JSON analysis contract. Automated testing was conducted throughout development, with implementation details and results documented in GitHub pull requests. Additional testing results and outstanding integration requirements are presented in Section 5: Testing and Development Progress.

### 3.4 Frontend and Integration Development

**Figure 4A. Initial frontend implementation and repository integration.**

<img width="818" height="834" alt="Screenshot 2026-11-23 193408" src="https://github.com/user-attachments/assets/f1d27bdb-477c-4c5a-9920-2a6bea2b359f" />

*Figure 4A documents the successful merge of pull request #45, integrating the initial PlatePal frontend from the feature/platepal-frontend branch into the main branch. The pull request included changes to 68 files, establishing the frontend codebase for subsequent development and integration. Detailed implementation descriptions and testing results were not provided in the pull request.*

**Figure 4B. Initial React frontend architecture and component implementation.**

<img width="1171" height="947" alt="React-App" src="https://github.com/user-attachments/assets/55d81365-a7b2-4e61-86a1-5ff46620510f" />

*Figure 4B shows the React frontend file structure and App.jsx implementation introduced through pull request #45. The frontend includes components for meal selection, image previews, audio recording, companion style selection, meal analysis results, login, and account creation. The App.jsx component manages application state, media selection, loading states, error handling, and analysis request cancellation.*

**Figure 4C. Google Photos selection and meal preview integration.**

<img width="823" height="828" alt="FE-02" src="https://github.com/user-attachments/assets/0fe3de09-8f6a-4f37-b0ec-1408cf3fb6ea" />

*Figure 4C documents the successful merge of pull request #55 for FE-02, integrating Google Photos selection and meal previews into the PlatePal frontend. The implementation supports Google Photos Picker authorization, image selection, thumbnail previews, and importing selected images into the meal preview while retaining local file selection. The frontend integration reuses the BE-04 backend retrieval service and its authorization and image validation controls. Automated frontend and backend tests passed, along with the production build. Deployed application testing, non-test-account access, and live agent analysis remained pending at this stage.*

**Figure 4D. Meal History interface and placeholder dialog implementation.**

<img width="811" height="664" alt="FE-07" src="https://github.com/user-attachments/assets/cbb01545-8333-4b16-a567-a64181ed3833" />

*Figure 4D documents the successful merge of pull request #58 for FE-07, introducing the Meal History button and placeholder dialog within the PlatePal frontend. The implementation includes navigation controls, keyboard accessibility, and dialog focus handling. All 12 existing frontend tests and the production Vite build passed. Meal history API integration, saved meal retrieval, and meal editing and deletion functionality remained pending at this stage.*


**Figure 4E. Firebase sign-in, account creation, and user profile integration.**

<img width="826" height="769" alt="FE-09-10" src="https://github.com/user-attachments/assets/eed2379a-14c2-40f6-9d07-5084ebdc3c12" />

*Figure 4E documents the successful merge of pull request #57 for FE-09 and FE-10, integrating Firebase Authentication into the PlatePal sign-in and account creation forms. The implementation supports session restoration, optional session persistence, sign-out, credential validation, and authenticated Express API requests. It also introduces user profile initialization in Firestore using verified Firebase UIDs. All 118 reported local validation checks passed, along with the production build. Cloud Run deployment and the remaining ADK meal analysis integration were still pending at this stage.*


**Figure 4F. Frontend and backend meal analysis contract integration.**

<img width="717" height="938" alt="Meal analysis" src="https://github.com/user-attachments/assets/83fd435d-7f77-4755-a143-c4824069972e" />

*Figure 4F documents the successful merge of pull request #60, integrating the React frontend with the Express backend's BE-08 meal analysis request and response contract. The implementation includes compatible request field names, local and Google Photos media identification, nutritional response mapping, audio duration validation, and improved error handling. Seven additional frontend integration tests were introduced, resulting in 19 passing frontend tests. The production build and manual audio validation also succeeded. End-to-end meal analysis against the deployed Python ADK service remained pending at this stage.*

**Figure 4G. Express backend containerization and deployment preparation.**

<img width="713" height="864" alt="CL-01" src="https://github.com/user-attachments/assets/9ce5c285-be13-463e-9e0b-520524dfc7cd" />

*Figure 4G documents the successful merge of pull request #46 for CL-01, implementing Docker containerization for the PlatePal Express backend. The configuration uses Node.js 22, installs production dependencies, exposes port 8080 for Cloud Run compatibility, excludes unnecessary files, and runs the container as a non-root user. Local container testing successfully verified the backend health endpoint with an HTTP 200 response. Full frontend integration, Cloud Run deployment, and deployed Firebase access verification remained pending at this stage.*

**Figure 4H. Google Cloud Run frontend and backend deployment.**

<img width="731" height="888" alt="CL-02" src="https://github.com/user-attachments/assets/c9d5ae99-1f92-403b-a9f8-c1e985256e29" />

*Figure 4H documents the successful merge of pull request #47 for CL-02, which added documentation for the deployment of the PlatePal React frontend and Express backend to Google Cloud Run. The reported deployment included dedicated service accounts, Firestore permissions, credential protection, environment configuration, and rollback procedures. Deployment testing confirmed successful backend health checks, frontend production builds, and public homepage accessibility. Complete frontend-to-backend integration, authenticated API requests, live meal analysis, and Firestore persistence verification remained pending at this stage.*


Frontend and integration development established the React application interface, media selection workflows, Firebase authentication, meal analysis contract integration, and initial cloud deployment. These contributions connected multiple development areas and established the foundation for complete application functionality. Remaining integration requirements and final testing results will be documented in Section 3.5.

### 3.5 Final Development and Testing

Final development and production integration were conducted on November 28–29, 2026.

The integrated application successfully connected the React frontend, Express backend, Firebase Authentication, Cloud Firestore, Google Photos, Gemini, and Python ADK services.

### 3.5.1 ADK and Shared Contract Integration

The integrated multi-agent ADK implementation supports:

- Meal identification from submitted media.
- Casual, Strict, and Athlete coaching styles.
- Structured nutritional estimates.
- Dietary context and allergy information.
- Authorized meal history retrieval.
- Personalized nutritional and fitness goals.
- Backward-compatible JSON contract extensions.

The expanded integration test suite produced 195 passing automated tests.

### 3.5.2 Final Companion Preference Integration

Production testing identified an issue in which the selected companion style was reset following sign-out and sign-in.

Michelle Golden investigated and corrected the frontend-to-backend integration through PR #64.

The implementation included:

- Retrieval of the authenticated user's stored
  companion preference.
- Authenticated preference updates.
- Preservation of existing Firestore profile fields.
- Restoration of saved preferences following login.
- Updated automated profile tests.
- Successful local regression testing.

[View Pull Request #64](https://github.com/GoldDust325/CS651-Project2-PlatePal/pull/64)

### 3.5.3 Production Deployment

Following successful regression testing, the updated backend and frontend were deployed to Google Cloud Run.

The deployment used source files from merged main branch commit `3bb5d46`.

Both updated services were verified before production traffic was migrated.

**Figure 5A. Updated Express backend deployment.**

<img width="1372" height="171" alt="CL3-Updated-Backend-Deployment-Success" src="https://github.com/user-attachments/assets/f121c05b-0fe4-4b8a-b9cc-6a11de4ec11c" />


**Figure 5B. Successful frontend container build using Google Cloud Build.**

<img width="1506" height="445" alt="CL6-Frontend-Cloud-Build-Success" src="https://github.com/user-attachments/assets/d83bd8c0-a4ee-43d9-92ce-5427ea3a20a6" />


**Figure 5C. Updated frontend revision deployment.**

<img width="1490" height="118" alt="CL7-Updated-Frontend-Revision-Deployment" src="https://github.com/user-attachments/assets/4d88cd47-cdb6-46eb-8938-cc56106083d9" />


**Figure 5D. Final frontend production traffic migration.**

<img width="1365" height="374" alt="CL9-Updated-Frontend-Production-Traffic" src="https://github.com/user-attachments/assets/f65d7584-09e2-46b9-b5ab-991ae8a74a39" />


Production verification confirmed that the saved companion preference persisted across authentication sessions.


### 3.5.4 Individual Team Member Development Progress

[View GitHub Issues](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues)

The following screenshots document development progress within each team member's primary area of responsibility as of November 29, 2026.

#### Michelle Golden — Backend and API Development

**Figure 5E. Completed assigned backend and API development issues.**

<img width="1667" height="542" alt="IB5-Final-Backend-Issues-Closed" src="https://github.com/user-attachments/assets/62e5d9f4-ea85-4ac8-9b5d-ceabf45dfd12" />


#### Victor Ly — Frontend Development

**Figure 5F. Development progress and issue status.**

<img width="1434" height="822" alt="IB9-Victor-Closed-Open" src="https://github.com/user-attachments/assets/cd9a1bdc-533b-402f-a510-6b1f72671c3b" />


#### Matthew Chou — Cloud and Database Integration

**Figure 5G. Completed assigned cloud deployment and database integration issues.**

<img width="1602" height="634" alt="IB8-Matthew-Closed" src="https://github.com/user-attachments/assets/f50c6259-c3aa-45a9-8c93-28efb0bb6f8e" />


#### Shiv Shankar Yadav — ADK Agent Development

**Figure 5H. Development progress and issue status..**

<img width="1193" height="476" alt="IB10-Shiv-Closed-Open" src="https://github.com/user-attachments/assets/7c93dab5-9b08-4914-8cc1-8f607af93964" />


### 3.5.5 Remaining Team Issues

**Figure 5I. Remaining open GitHub issues at the time of final documentation.**

<img width="1604" height="806" alt="IB7-Remaining-Team-Open-Issues" src="https://github.com/user-attachments/assets/0eff7f3a-e552-4dde-ac8a-b34b89fd43cc" />



These screenshots document individual development progress and the overall project status.

GitHub issue assignments and closure status do not necessarily reflect every contribution made by a team member. Additional contributions are documented
through commits, pull requests, automated testing, integration activities, and technical documentation.

Additional production evidence is documented on the Demonstration of Application Working, Google Database, and Google Cloud Logging Wiki pages.

## 4. Major Application Code Files



### Backend

| File | Function |
|---|---|
| `server/index.js` | Initializes the Express server, shared middleware, and API routes. |
| `server/middleware/verifyFirebaseToken.js` | Verifies Firebase ID tokens and establishes authenticated user identity. |
| `server/routes/analyze.js` | Validates meal-photo and audio requests and forwards accepted requests for AI processing. |
| `server/routes/googlePhotos.js` | Handles authorized Google Photos image imports. |
| `server/routes/meals.js` | Provides authenticated meal creation, retrieval, updating, and deletion. |
| `server/routes/preferences.js` | Updates authenticated user companion style preferences. |
| `server/routes/profile.js` | Initializes authenticated user profiles in Firestore. |
| `server/services/adkClient.js` | Communicates with the Python ADK service and validates analysis responses. |
| `server/services/firestoreMeals.js` | Manages user-specific meal storage and retrieval in Firestore. |
| `server/services/googlePhotos.js` | Retrieves and validates authorized Google Photos images. |
| `server/schemas/analysis.schema.json` | Defines the shared meal analysis request and response structures. |
| `server/tests/analysis.fixtures.json` | Provides 16 shared JSON validation examples for the meal analysis contract. |

### Backend Testing Files

| File | Function |
|---|---|
| `server/tests/adkClient.test.js` | Tests ADK service communication and error handling. |
| `server/tests/analysis.test.js` | Tests JSON analysis contract validation. |
| `server/tests/analyze.test.js` | Tests the meal analysis API endpoint. |
| `server/tests/auth.test.js` | Tests Firebase authentication middleware. |
| `server/tests/firestoreMeals.test.js` | Tests Firestore meal storage operations. |
| `server/tests/googlePhotos.test.js` | Tests Google Photos retrieval and media validation. |
| `server/tests/googlePhotosImport.test.js` | Tests the Google Photos import endpoint. |
| `server/tests/meals.test.js` | Tests authenticated Meal CRUD API operations. |
| `server/tests/preferences.test.js` | Tests companion preference updates and validation. |
| `server/tests/profile.test.js` | Tests authenticated user profile initialization. |

### Frontend

| File | Function |
|---|---|
| `frontend/react/App.jsx` | Manages the main application interface, application state, media selection, and meal analysis workflow. |
| `frontend/react/SignIn.jsx` | Provides the sign-in and account creation interface. |
| `frontend/react/AuthProvider.jsx` | Manages authentication state and provides authentication context to React components. |
| `frontend/react/components/LoginForm.jsx` | Provides the user login form and handles credential submission. |
| `frontend/react/components/CreateAccountForm.jsx` | Provides the user registration interface. |
| `frontend/react/components/MealPicker.jsx` | Supports local meal-photo selection and Google Photos selection. |
| `frontend/react/components/MealPreview.jsx` | Displays the selected meal image. |
| `frontend/react/components/AudioRecorder.jsx` | Provides the audio recording interface for meal analysis. |
| `frontend/react/components/CompanionSelector.jsx` | Provides Casual, Strict, and Athlete coaching style selection. |
| `frontend/react/components/MealResults.jsx` | Displays meal analysis results and nutritional information. |
| `frontend/react/components/MealHistory.jsx` | Provides the Meal History interface and placeholder dialog for future API integration. |
| `frontend/react/components/GooglePhotosGallery.jsx` | Displays selected Google Photos images and thumbnails. |
| `frontend/react/components/Navbar.jsx` | Provides application navigation. |
| `frontend/react/components/Footer.jsx` | Provides the application footer. |
| `frontend/react/components/FormField.jsx` | Provides reusable form input components. |
| `frontend/react/hooks/useGooglePhotos.js` | Manages the Google Photos selection workflow. |
| `frontend/react/app-main.jsx` | Initializes and renders the main React application. |
| `frontend/react/signin-main.jsx` | Initializes and renders the React sign-in interface. |

### Frontend Authentication and Integration Utilities

| File | Function |
|---|---|
| `frontend/react/lib/auth.js` | Provides Firebase authentication utilities. |
| `frontend/react/lib/authMessages.js` | Provides user-facing authentication error messages. |
| `frontend/react/lib/authenticatedRequest.js` | Supports authenticated API requests using Firebase ID tokens. |
| `frontend/react/lib/firebase.js` | Initializes the frontend Firebase configuration. |
| `frontend/react/lib/googlePhotos.js` | Provides Google Photos integration utilities. |
| `frontend/react/lib/mealAnalysis.js` | Handles meal analysis API requests. |
| `frontend/react/lib/mealAnalysisContract.js` | Maps frontend requests and backend responses to the shared BE-08 analysis contract. |
| `frontend/react/lib/mediaFiles.js` | Provides media file handling and validation utilities. |

### Frontend Testing Files

| File | Function |
|---|---|
| `frontend/tests/auth.test.js` | Tests frontend authentication behavior and utilities. |
| `frontend/tests/firebase-auth.emulator.mjs` | Tests Firebase authentication integration using the local Firebase Authentication emulator. |
| `frontend/tests/firebase-emulator.json` | Provides configuration for local Firebase emulator testing. |
| `frontend/tests/googlePhotos.test.js` | Tests Google Photos integration and selection workflows. |
| `frontend/tests/mealAnalysis.test.js` | Tests meal analysis requests, response mapping, and analysis contract integration. |


### Configuration and Deployment

| File | Function |
|---|---|
| `Dockerfile` | Defines the Express backend container build for Cloud Run deployment. |
| `.dockerignore` | Excludes unnecessary files from the backend Docker build. |
| `.gcloudignore` | Excludes local credentials and unnecessary files from Google Cloud deployment uploads. |
| `server/.env.example` | Provides example backend environment variable configuration. |
| `server/package.json` | Defines backend dependencies, application scripts, and automated test commands. |
| `server/package-lock.json` | Records backend dependency versions for reproducible installations. |
| `frontend/Dockerfile` | Defines the frontend container build for Cloud Run deployment. |
| `frontend/.dockerignore` | Excludes unnecessary files from the frontend Docker build. |
| `frontend/.gcloudignore` | Excludes unnecessary files from frontend cloud deployment uploads. |
| `frontend/.env.example` | Provides example frontend environment variable configuration. |
| `frontend/vite.config.js` | Configures the frontend development server and production build. |
| `frontend/package.json` | Defines frontend dependencies, development scripts, and testing commands. |
| `frontend/package-lock.json` | Records frontend dependency versions for reproducible installations. |
| `frontend/APP_INTEGRATION.md` | Documents frontend application integration. |
| `frontend/README.md` | Provides frontend project documentation and setup information. |
| `README.md` | Provides the overall repository overview and project information. |
| `START_HERE.md` | Provides an introductory guide to the project repository. |

<html>
<body>
<!--StartFragment--><h2><span>5. Testing and Development Progress</span></h2><h3><span>5.1 Initial Automated Testing — November 22, 2026</span></h3><p><span>Automated testing performed on November 22, 2026, produced the following results:</span></p><ul><li><p><span>Backend Node.js tests: 84 passed, 0 failed.</span></p></li><li><p><span>JSON schema validations: 16 passed, 0 failed.</span></p></li><li><p><span>Frontend automated tests: 6 passed, 0 failed.</span></p></li><li><p><span>Frontend production build: Successful.</span></p></li><li><p><span>Frontend npm audit: 0 reported vulnerabilities after the Vite security update.</span></p></li></ul><p><span>Local Express health checks and local frontend-to-backend proxy tests also succeeded.</span></p><h3><span>5.2 Expanded Automated Testing — November 28, 2026</span></h3><p><span>Additional integration testing was performed using a temporary local testing branch created from </span><code><span>feat/adk-meal-coach</span></code><span>.</span></p>
Testing Component | Passed | Failed
-- | -- | --
JSON Schema Validation | 20 | 0
Express Backend | 102 | 0
React Frontend | 33 | 0
Python ADK Service | 40 | 0
Total | 195 | 0

<p><span>The Python ADK health endpoint returned HTTP 200 OK.</span></p><p><span>Live testing confirmed that meal analysis requests traveled from React through Express to the Python ADK service.</span></p><h3><span>5.5 Cloud Run Deployment Verification</span></h3><p><span>The deployed Express backend returned HTTP 200 OK from its health endpoint on November 28, 2026.</span></p><p><span>The CORS response header correctly identified the deployed PlatePal frontend origin.</span></p><p><span>Both deployed services remained accessible following the transfer of the project's billing association to the educational Google Cloud billing account.</span></p><p><span>The deployed frontend continued to display demo-mode authentication. Final deployment configuration and Firebase authentication verification remain outstanding.</span></p><h3><span>5.6 Integration Challenges and Pending Validation</span></h3><p><span>Live Gemini integration testing identified several external service and configuration challenges:</span></p><ul><li><p><span>HTTP 401 authentication errors were resolved by creating and validating a new Gemini API key.</span></p></li><li><p><span>HTTP 402 errors indicated depleted prepaid credits.</span></p></li><li><p><span>The project billing association was transferred to the educational Google Cloud billing account.</span></p></li><li><p><span>Subsequent independent Gemini testing returned HTTP 503 due to high model demand.</span></p></li><li><p><span>Four live meal analysis attempts reached the configured 110-second ADK deadline.</span></p></li><li><p><span>One attempt successfully completed food identification before timing out during coaching.</span></p></li></ul><p><span>These findings were documented in the relevant GitHub backend issues.</span></p><p><span>Although all automated tests passed, complete live meal analysis, external-user Google Photos access, Firestore persistence through the live application, companion recommendation behavior, and final production deployment remain pending end-to-end verification.</span></p><!--EndFragment-->
</body>
</html>## 5. Testing and Development Progress

### 5.1 Initial Automated Testing — November 22, 2026

Automated testing performed on November 22, 2026, produced the following results:

- Backend Node.js tests: 84 passed, 0 failed.
- JSON schema validations: 16 passed, 0 failed.
- Frontend automated tests: 6 passed, 0 failed.
- Frontend production build: Successful.
- Frontend npm audit: 0 reported vulnerabilities after the Vite security update.

Local Express health checks and local frontend-to-backend proxy tests also succeeded.

### 5.2 Expanded Automated Testing — November 28, 2026

Additional integration testing was performed using a temporary local testing branch created from `feat/adk-meal-coach`.

| Testing Component | Passed | Failed |
|---|---:|---:|
| JSON Schema Validation | 20 | 0 |
| Express Backend | 102 | 0 |
| React Frontend | 33 | 0 |
| Python ADK Service | 40 | 0 |
| **Total** | **195** | **0** |

All 195 automated tests passed, producing a 100% pass rate.

**Figure T-1A. BE-08 shared JSON schema validation results: 20 passed, 0 failed.**
<img width="1506" height="790" alt="Backend_Test_Passed_1" src="https://github.com/user-attachments/assets/b48184d5-6696-4eba-83fd-870b604e5d49" />


**Figure T-1B. Express backend automated testing results: 102 passed, 0 failed.**
<img width="680" height="444" alt="Backend_Test_passed_5" src="https://github.com/user-attachments/assets/c576afb2-9fda-4f53-8321-82aa22eb29ce" />


**Figure T-2. React frontend automated testing results: 33 passed, 0 failed.**
<img width="766" height="753" alt="Frontend_Test_Passes_1" src="https://github.com/user-attachments/assets/d07f0df2-3913-4530-b80b-e707f14129b4" />


**Figure T-3. Python ADK service automated testing results: 40 passed, 0 failed, with 17 deprecation warnings.**
<img width="1500" height="278" alt="Python_ADK_Test_Passed_1" src="https://github.com/user-attachments/assets/6470341b-f246-47dd-8ccf-a793f407956f" />


Testing included Firebase authentication, API request validation, Google Photos integration, Firestore meal storage, user preferences, goals management, shared JSON contract compatibility, and ADK agent behavior.

The Python test suite reported 17 deprecation warnings related to Starlette and the ADK SequentialAgent implementation. These warnings did not cause test failures.


### 5.3 Branch Integration Verification

The ADK development branch contained 62 additional commits beyond the main branch at the time of testing.

A Git merge simulation confirmed that no merge conflicts existed between the two branches.

The extended JSON contract, backend API modifications, Firestore goals storage, and ADK service integration were reviewed before automated testing.

No application source code changes were required during this integration testing session.

### 5.4 Local Application Integration

All three application services started successfully in the local development environment:

| Service | Local Address | Status |
|---|---|---|
| React Frontend | http://localhost:5173/ | Running |
| Express Backend | http://localhost:5001/ | Running |
| Python ADK Service | http://127.0.0.1:8000/ | Running |

The Python ADK health endpoint returned HTTP 200 OK.

Live testing confirmed that meal analysis requests traveled from React through Express to the Python ADK service.

**Figure T-4. PlatePal local application dashboard displaying meal upload options, companion style selection, and the Meal History interface.**
<img width="1785" height="990" alt="PlatePal_LocAL_App" src="https://github.com/user-attachments/assets/570bc212-02ab-4f33-8468-a4b11d9745ce" />


### 5.5 Cloud Run Deployment Verification

The deployed Express backend returned HTTP 200 OK from its health endpoint on November 28, 2026.

The CORS response header correctly identified the deployed PlatePal frontend origin.

Both deployed services remained accessible following the transfer of the project's billing association to the educational Google Cloud billing account.

The deployed frontend continued to display demo-mode authentication. Final deployment configuration and Firebase authentication verification remain outstanding.

**Figure T-5. Deployed Cloud Run backend health check confirming HTTP 200 OK and correct CORS configuration.**
<img width="946" height="141" alt="Deployed_Cloud_Run" src="https://github.com/user-attachments/assets/20ae11a9-81dc-4654-8669-9876b59c1350" />


### 5.6 Integration Challenges and Pending Validation

Live Gemini integration testing identified several external service and configuration challenges:

- HTTP 401 authentication errors were resolved by creating and validating a new Gemini API key.
- HTTP 402 errors indicated depleted prepaid credits.
- The project billing association was transferred to the educational Google Cloud billing account.
- Subsequent independent Gemini testing returned HTTP 503 due to high model demand.
- Five live meal analysis attempts reached the configured 110-second ADK deadline.
- Four attempts timed out during food identification, while one successfully completed identification before timing out during coaching.

**Figure T-6. Live ADK integration testing showing successful food identification in one attempt and subsequent analysis timeouts.**
<img width="763" height="226" alt="Live_ADK_Timeouts" src="https://github.com/user-attachments/assets/e2d79461-fd58-4898-807e-e09ef5e9ee18" />


These findings were documented in the relevant GitHub backend issues.

Although all automated tests passed, complete live meal analysis, external-user Google Photos access, Firestore persistence through the live application, companion recommendation behavior, and final production deployment remain pending end-to-end verification.

## 6. Additional Database/Google Cloud Run Documentation

**Figure M-1: Google Cloud Run Deployment.** PlatePal's frontend, Express backend, and Python ADK agent are deployed as three separate Cloud Run services in the us-west1 region. The ADK service requires authentication, while the frontend and backend are publicly accessible, with user-specific backend operations protected by Firebase Authentication.

<img width="1916" height="929" alt="image" src="https://github.com/user-attachments/assets/12201b5b-c4f9-47e6-80e9-a6f0196f7a4b" />

**Figure M-2: Firestore User Profile and Database Structure.** The Cloud Firestore database stores authenticated user profiles in the `users` collection. Each user document contains account preferences and has separate subcollections for saved meals and fitness goals.

<img width="1833" height="925" alt="Screenshot 2026-11-30 150539" src="https://github.com/user-attachments/assets/5ab81cc5-6950-45c7-867d-fc0350797614" />

**Figure M-3: Firestore Fitness Goals Storage.** PlatePal stores daily nutritional targets, fitness goals, and AI-generated weekly recommendations under each user's `goals/current` document, allowing this information to persist across sessions.

<img width="1555" height="662" alt="Screenshot 2026-11-30 150555" src="https://github.com/user-attachments/assets/e821b508-f0b8-435a-aab5-40ccc0e4cd27" />

**Figure M-4: Firestore Meal History and Corrections.** Saved meal records are stored in a user-specific `meals` subcollection. The example demonstrates persisted meal analysis information, including user-reviewed corrections to food quantities.

<img width="1536" height="653" alt="Screenshot 2026-11-30 150604" src="https://github.com/user-attachments/assets/f0cde24e-b2a8-499d-8dfe-ea8e14e9845a" />

**Figure M-5: Google Cloud Service Account Configuration.** PlatePal uses separate service accounts for its frontend, Express backend, and Python ADK service. All three accounts are enabled and have no user-managed service account keys, supporting secure cloud deployment through managed service identities.

<img width="1898" height="790" alt="Screenshot 2026-11-30 152202" src="https://github.com/user-attachments/assets/0b5c0c31-f867-4e1a-8af1-e1f324ab85ca" />

**Figure M-6: Private ADK Service Security Configuration.** The PlatePal Python ADK service requires IAM authentication and runs under a dedicated Google Cloud service account. This configuration restricts unauthorized access to the AI service and supports secure communication between the Express backend and the ADK agent.

<img width="1905" height="864" alt="Screenshot 2026-11-30 152441" src="https://github.com/user-attachments/assets/af82a5cb-fa70-48de-bd20-9af1b7dd0763" />

**Figure M-7: Backend-to-ADK IAM Permissions.** The PlatePal Express backend service account has the Cloud Run Invoker role on the private Python ADK service. This configuration allows the backend to make authenticated service-to-service requests while preventing unauthenticated access to the AI agent.

<img width="1892" height="437" alt="Screenshot 2026-11-30 152639" src="https://github.com/user-attachments/assets/805d3028-3bb5-4e90-bbe2-ca1289577d00" />


## 6. Remaining Integration and Final Documentation

The project development history, GitHub commit history, Issues Board progression, major application code files, and automated testing results have been documented in the preceding sections.

The following activities remain before final submission:

- Complete live Gemini and ADK meal analysis verification using photo and audio inputs.
- Verify Casual, Strict, and Athlete recommendation behavior.
- Confirm external-user access through Google Photos OAuth integration.
- Verify live Firestore meal saving, correction, retrieval, and deletion.
- Complete review and integration of outstanding pull requests.
- Deploy the latest integrated application to Google Cloud Run.
- Verify production Firebase Authentication and end-to-end API connectivity.
- Update the major application code file inventory following final integration.
- Document final end-to-end testing results and update the GitHub Issues Board accordingly.

As of November 28, 2026, all 195 automated tests passed successfully. Remaining activities primarily concern live AI integration, production configuration, and final deployment verification.