# Demonstration of Application Working

## 1. Application Access

PlatePal is deployed using Google Cloud Run.

[Launch PlatePal](https://platepal-frontend-cgbwb6jlea-uw.a.run.app/)

The production application was successfully tested on
November 29, 2026, following final backend and frontend
integration and deployment.

## 2. Application Interface

The PlatePal application provides an interactive meal
analysis interface with the following features:

- Firebase user registration and authentication.
- Local meal photo selection.
- Google Photos image selection.
- Optional recorded audio descriptions.
- Casual, Strict, and Athlete companion styles.
- AI-generated meal analysis and nutritional estimates.
- Meal review and correction.
- Meal history and personalized goals.
- User-specific data persistence.

**Figure D-1. PlatePal application dashboard during
local integration testing.**

<img width="1785" height="990" alt="PlatePal_LocAL_App" src="https://github.com/user-attachments/assets/37dfccb4-829d-4f46-a86f-18007c544f0e" />

## 3. Meal Photo Selection

Users can select meal photographs from their local
device or through the Google Photos Picker integration.

Both image selection methods were successfully
demonstrated during integration testing.

**Figure D-2. Local meal photo selection and preview
during initial integration testing.**

<img width="1607" height="920" alt="Meal_Selection_1" src="https://github.com/user-attachments/assets/d6ae4ed8-18fd-4a9c-a661-28c24d17fb34" />

**Figure D-3. Successful Google Photos gallery access.**

<img width="897" height="707" alt="D22-Google-Photo-Gallery" src="https://github.com/user-attachments/assets/d6705978-8fbb-4de4-9e30-38c54038063d" />


**Figure D-4. Imported Google Photos image displayed
in the production application.**

<img width="739" height="814" alt="D23-Imported-Google-Photos" src="https://github.com/user-attachments/assets/f472c2ef-d99e-491e-864e-789d03f08d1f" />


## 4. Google Gemini and ADK Integration

PlatePal uses a Python Google ADK service to process
meal photographs and optional audio descriptions
through Gemini.

The application request follows this workflow:

1. React collects the meal photograph and optional
   audio description.
2. Express authenticates the user and validates
   the request.
3. Express forwards the request to the Python ADK service.
4. Gemini processes the meal information.
5. The ADK agents perform food identification, coaching,
   and personalized planning when applicable.
6. Express validates the response against the shared
   JSON contract.
7. React displays the analysis and provides review
   and correction controls.

Successful production testing confirmed that the
complete analysis workflow operates across the
React, Express, Gemini, and ADK components.

### 4.1 Photo-Based Meal Analysis

**Figure D-5. Successful meal identification and
nutritional analysis using the Casual companion.**

<img width="1460" height="986" alt="D3-Production-Successful-Meal-Analysis" src="https://github.com/user-attachments/assets/1fc71ec0-e20b-4f4e-82b1-4b0d03226005" />


**Figure D-6. Personalized meal coaching and
planning recommendations.**

<img width="1297" height="889" alt="D4-Production-Coaching-and-Nutritional-Plan" src="https://github.com/user-attachments/assets/45fb746e-46da-48d5-91dc-84e6b2e88e27" />


### 4.2 Combined Photo and Audio Analysis

The application successfully processed a meal image
imported through Google Photos together with a
recorded voice description.

The structured response included identified foods,
nutritional estimates, and companion recommendations.

**Figure D-7. Successful combined Google Photos
and recorded voice meal analysis.**

<img width="911" height="952" alt="D24-Production-Google-Photos-and-Voice-Analysis" src="https://github.com/user-attachments/assets/1f6153c8-cb7b-4dbe-bf77-ddea635beabf" />


Additional evidence of ADK execution and API
communication is available on the
[Google Cloud Logging](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Google-Cloud-Logging)
page.

## 5. Companion Personalization

PlatePal supports three companion styles:

| Style | Description |
|---|---|
| Casual | Friendly and supportive recommendations |
| Strict | Direct and concise recommendations |
| Athlete | Fitness-oriented nutritional recommendations |

All three companion styles were successfully
tested during production verification.

**Figure D-8. Meal analysis using the Strict companion.**

<img width="889" height="918" alt="D13-Production-Strict-Meal-Analysis" src="https://github.com/user-attachments/assets/85f05402-f208-4a2a-a0e8-6e045e708b8d" />


**Figure D-9. Meal analysis using the Athlete companion.**

<img width="880" height="954" alt="D14-Production-Athlete-Meal-Analysis" src="https://github.com/user-attachments/assets/940d8ae8-5e84-489a-a70a-76e25aab8d64" />


### 5.1 Companion Preference Persistence

An integration issue discovered during production
testing caused the selected companion style to reset
following authentication.

The issue was corrected through PR #64, which
integrated the frontend preference selector with
the authenticated backend preference API and
Firestore profile storage.

Following deployment, the selected companion
preference persisted across sign-out and sign-in.

**Figure D-10. Successful production verification
of companion preference persistence.**

<img width="967" height="923" alt="D27-Production-Companion-Preference-Persistence-Success" src="https://github.com/user-attachments/assets/635a84e7-a22d-4073-b17f-4fc89fa9933a" />


Controlled ADK automated testing also verified that
companion styles produce different recommendations
without modifying the fixed food analysis or
estimated nutritional macros.

Separate live AI analyses may produce slightly
different nutritional estimates due to model
variability.

## 6. Google Database Integration

Reviewed meal analysis results are stored in
Google Cloud Firestore under the authenticated
user's unique Firebase UID.

Production testing demonstrated meal creation,
retrieval, correction, deletion, and persistence.

### 6.1 Saving and Retrieving Meals

**Figure D-11. Reviewed meal successfully saved
through the application.**

<img width="1165" height="510" alt="D5-Production-Meal-Saved-and-Goals-Updated" src="https://github.com/user-attachments/assets/e3fdc9d5-b06e-4f85-9341-dfe57a738f1b" />


**Figure D-12. Saved meal retrieved from Meal History.**

<img width="969" height="509" alt="D6-Production-Meal-History-Before-Update" src="https://github.com/user-attachments/assets/8676095d-ef5e-4ae3-b62b-63400c6a5501" />


### 6.2 Correcting Meal Information

Users can correct identified foods and estimated
portion quantities.

When a correction affects nutritional estimates,
the application indicates that the estimates
require recalculation.

**Figure D-13. Meal portion correction and
nutritional recalculation notification.**

<img width="470" height="422" alt="D7-Production-Meal-History-After-Update" src="https://github.com/user-attachments/assets/83e8dbe6-2987-4d8a-8e86-fe5ca32a518f" />


**Figure D-14. Updated meal information retained
following application refresh.**

<img width="311" height="424" alt="D8-Production-Meal-Update-Persistence" src="https://github.com/user-attachments/assets/a2e4f5ea-1488-42d1-8177-f8cfaac1af05" />


### 6.3 Deleting Saved Meals

**Figure D-15. Meal deletion confirmation.**

<img width="621" height="516" alt="D9-Production-Meal-Delete-Confirmation" src="https://github.com/user-attachments/assets/6e8cb1e5-7b28-4acb-9262-497ef070d145" />


**Figure D-16. Meal History following successful
deletion and application refresh.**

<img width="791" height="481" alt="Screenshot 2026-11-29 142328" src="https://github.com/user-attachments/assets/edb09a96-d1a5-4151-9138-10f58dc0e871" />


Database configuration, document structure,
security, and CRUD queries are documented on the
[Google Database](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Google-Database)
page.

## 7. Application Demonstration by Multiple Users

Production testing was conducted using separate
authenticated accounts to verify that meal histories
and companion preferences remain user-specific.

### 7.1 Test Account A

Account A completed meal analysis, saving,
correction, retrieval, and deletion.

**Figure D-17. Account A meal history following
deletion of its saved meal.**

<img width="979" height="696" alt="D16-Production-Account-A-Data-Isolation" src="https://github.com/user-attachments/assets/9184a4d0-f11f-4632-9140-7cb254b43222" />


### 7.2 Test Account B

Account B independently completed meal analysis
and saved meal results.

Switching between the two authenticated accounts
confirmed that Account B retained its saved records
while Account A displayed its own separate history.

**Figure D-18. Account B retained meal history,
demonstrating account-specific data isolation.**

<img width="902" height="612" alt="D17-Production-Account-B-Data-Isolation" src="https://github.com/user-attachments/assets/b09a8c4d-c403-43f7-ab23-c8e09635caf9" />


### 7.3 Independent Mobile User

An independent user outside the development team
tested the deployed application using a mobile device.

The user successfully accessed Google Photos,
imported a meal photograph, and received a
structured meal analysis.

**Figure D-19. Successful independent mobile
application demonstration.**

<img width="780" height="8266" alt="D26-External-User-Mobile-Google-Photos-Analysis-Success" src="https://github.com/user-attachments/assets/cae46656-3834-4d46-b00a-13c0eda0bb6f" />



### 7.4 Individual Team Member Demonstrations

Additional demonstrations from individual project
team members are documented below.

#### Michelle Golden — Backend and API Development

Individual application demonstrations conducted by
Michelle Golden are documented throughout this page:

- Figures D-1–D-4: Application interface and photo selection.
- Figures D-5–D-7: Gemini and ADK meal analysis.
- Figures D-8–D-10: Companion personalization and
  preference persistence.
- Figures D-11–D-16: Firestore meal creation, retrieval,
  correction, deletion, and persistence.
- Figures D-17–D-18: Authentication and account-specific
  data isolation.

Additional independent mobile testing was coordinated
and documented by Michelle Golden in Figures D-19
and D-20.

#### Victor Ly — Frontend Development

- Website UI: Built and styled the pages, including Sign In, Create Account, and App Page.
- Companion Selector: Added the interactive Casual, Strict, and Athlete Slider with matching icons.
- Meal Input Controls: Added manual image uploads, file validation, meal previews, and voice/audio input controls.
- Google Photo Integration: Connected Google authorization and the photo picker, displayed selected thumbnails, and allowed users to load it into the meal preview.
- Firebase authentication: Implemented account creation, email/password sign-in, sign-out, session restoration, and "Keep me signed in"
- Stylized buttons with endpoints for Meal History and Analyze Meal

#### Matthew Chou — Cloud and Database Integration

**Matthew Chou — Cloud and Database Integration**

- **Cloud Deployment:** Containerized and deployed the PlatePal frontend, Express backend, and Python ADK service using Docker and Google Cloud Run.
- **Firestore Database:** Configured Cloud Firestore with user profiles, meal history, companion preferences, and user-specific data collections.
- **Database Operations:** Implemented Firestore services to save, retrieve, update, and delete meal records, ensuring that saved results persist across sessions.
- **Database Security:** Implemented user-scoped database access using verified Firebase Authentication user IDs. Tested that users cannot access or modify another user's saved meals.
- **Backend and ADK Integration (BE-07):** Implemented the Express-to-ADK service client, allowing the backend to communicate with the Python AI agent using authenticated requests, timeout handling, and error handling.
- **Cloud Security:** Configured Google Cloud IAM permissions, service accounts, Secret Manager, and secure communication between the backend and private ADK service.
- **Application Integration Testing:** Verified the deployed application, including Google Photos selection, meal analysis, audio input, saved meal history, and database persistence using multiple accounts.
- **Project Integration:** Connected the original Project 1 website to the deployed PlatePal Project 2 application and verified that the navigation works.

#### Shiv Shankar Yadav — ADK Agent Development

<!-- INSERT SHIV'S DEMONSTRATION SCREENSHOTS -->

## 8. Observed Limitations

Production testing identified the following
limitations:

- Google Photos requires an eligible Google account
  with access to the Google Photos service.
- The OAuth application currently displays an
  unverified application warning.
- An initial JPEG upload during independent mobile
  testing was rejected by the ADK service. A
  subsequent PNG image completed analysis successfully.
  The precise cause of the JPEG rejection was not
  established.
- AI-generated food quantities and nutritional
  estimates are approximate and may vary between
  separate analysis requests.

**Figure D-20. Independent mobile image analysis
failure observed during production testing.**

<img width="780" height="5216" alt="D25-External-User-Mobile-Google-Photos-Test png" src="https://github.com/user-attachments/assets/e82e40ad-3d82-43fa-b49f-d2848159e725" />


These observations provide opportunities for
future improvements in error reporting, media
compatibility, OAuth verification, and nutritional
estimation consistency.

## 9. Final Production Deployment

Following the companion preference integration
fix, updated frontend and backend containers were
successfully deployed to Google Cloud Run.

| Service | Production Revision | Traffic |
|---|---|---|
| Backend | platepal-backend-00004-v4n | 100% |
| Frontend | platepal-frontend-00008-kth | 100% |

Previous revisions remain available for rollback.

Production verification confirmed application access,
authentication, and companion preference persistence.

## 10. Final Demonstration Status

As of November 29, 2026, the following application
features have been successfully demonstrated:

- [x] Production application access.
- [x] User registration and authentication.
- [x] Local meal photo selection.
- [x] Google Photos import.
- [x] Recorded audio integration.
- [x] Live Gemini and ADK meal analysis.
- [x] All three companion styles.
- [x] Companion preference persistence.
- [x] Meal saving and retrieval.
- [x] Meal corrections and deletion.
- [x] Firestore data persistence.
- [x] Account-specific data isolation.
- [x] Independent mobile application testing.
- [x] Updated production deployment.

Automated integration testing produced 195 passing
tests across the shared JSON contract, Express
backend, React frontend, and Python ADK service.

Additional development and testing evidence is
available on the
[Description](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Description)
page.