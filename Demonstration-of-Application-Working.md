# Demonstration of Application Working

## 1. Application Access

PlatePal is deployed using Google Cloud Run.

[[Launch PlatePal](https://platepal-frontend-cgbwb6jlea-uw.a.run.app/)](https://platepal-frontend-cgbwb6jlea-uw.a.run.app)

## 2. Application Interface

The PlatePal application provides an interactive meal analysis interface with the following features:

- Local meal photo selection.
- Google Photos image selection.
- Optional recorded audio descriptions.
- Casual, Strict, and Athlete companion styles.
- Meal analysis and nutritional estimates.
- Meal review and correction.
- Meal History.

The local application interface was successfully launched and tested on November 28, 2026.

**Figure D-1. PlatePal local application dashboard.**

## 3. Meal Photo Selection

Users can select meal photographs from their local device or through the Google Photos Picker integration.

Local photo selection and image preview were successfully demonstrated during integration testing.

**Figure D-2. Selected meal photograph displayed in the PlatePal application.**
<img width="1785" height="990" alt="PlatePal_LocAL_App" src="https://github.com/user-attachments/assets/37dfccb4-829d-4f46-a86f-18007c544f0e" />


**Figure D-2. Successful local meal photo selection and preview, with live analysis pending resolution of integration issues.**
<img width="1607" height="920" alt="Meal_Selection_1" src="https://github.com/user-attachments/assets/d6ae4ed8-18fd-4a9c-a661-28c24d17fb34" />



## 4. Application Demonstration by Multiple Users

Separate application demonstrations will be provided for team members using individual authenticated accounts.

The demonstrations will include different meal photographs, analysis results, companion recommendations, and user-specific meal histories.

Successful live analysis screenshots remain pending final ADK integration and deployment verification.

## 5. Google Gemini and ADK Integration

PlatePal uses a Python Google ADK service to process meal photographs and optional audio descriptions through Gemini.

The application request follows this workflow:

1. React collects the meal photograph and optional audio description.
2. Express authenticates the user and validates the request.
3. Express forwards the request to the Python ADK service.
4. Gemini processes the meal information.
5. The ADK service generates a structured analysis response.
6. Express validates the response against the shared JSON contract.
7. React displays the analysis and provides review and correction controls.

Live integration testing confirmed that requests reached the Python ADK service. One request successfully completed food identification before timing out during coaching.

Complete live API responses and successful meal analysis screenshots remain pending.

## 6. Google Database Integration

Reviewed meal analysis results are designed to be stored in Google Cloud Firestore under the authenticated user's unique Firebase UID.

Database configuration, document structure, security, and CRUD operations are documented on the [[Google Database](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Google-Database)](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Google-Database) page.

Live application screenshots demonstrating saved, updated, and deleted Firestore records will be added following final integration testing.

## 7. Current Demonstration Status

As of November 28, 2026, all 195 automated tests passed successfully. The local application interface and deployed backend availability were verified.

Complete live meal analysis, multiple-user demonstrations, database persistence screenshots, and final production verification remain outstanding.

Additional testing evidence is available on the [[Description](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Description)](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Description) page.