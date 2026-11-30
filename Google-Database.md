<html>
<body>
<!--StartFragment--><h1><span>Google Database — Cloud Firestore</span></h1><h2><span>Part 1: Database Setup and Structure</span></h2><h3><span>1.1 Database Overview</span></h3><p><span>PlatePal uses Google Cloud Firestore as its NoSQL database for storing user profiles, companion preferences, and reviewed meal analysis results.</span></p><p><span>Firestore was selected because it integrates with Firebase Authentication, supports document-based data storage, and provides user-specific access to application records.</span></p><h3><span>1.2 Database Configuration</span></h3>
Configuration | Value
-- | --
Database Platform | Google Cloud Firestore
Firebase Project | cs651-platepal-project2
Database | (default)
Edition | Standard
Database Mode | Firestore Native
Region | us-west1
Authentication | Firebase Authentication
Database Access | Firebase Admin SDK
Backend | Node.js and Express
Hosting | Google Cloud Run

<p><span>Testing verified:</span></p><ul><li><p><span>Saving reviewed meal records.</span></p></li><li><p><span>Rejection of unreviewed meal analyses.</span></p></li><li><p><span>Retrieval of user-specific meal history.</span></p></li><li><p><span>Updating and deleting owned records.</span></p></li><li><p><span>Preservation of original saved timestamps.</span></p></li><li><p><span>Rejection of unauthorized cross-user operations.</span></p></li><li><p><span>Handling of missing and invalid meal identifiers.</span></p></li><li><p><span>Exclusion of raw media and OAuth tokens from stored source metadata.</span></p></li></ul><p><span>Additional testing of the extended goals implementation also passed successfully.</span></p><h3><span>2.7 Live Database Demonstration</span></h3><p><span>Live application and Firestore Console screenshots are pending final end-to-end integration testing.</span></p><p><span>The final demonstration will document:</span></p><ul><li><p><span>Firestore database structure.</span></p></li><li><p><span>Database contents before saving a meal.</span></p></li><li><p><span>Creation of a new meal record through the application.</span></p></li><li><p><span>Retrieval of the saved meal through Meal History.</span></p></li><li><p><span>Database changes following a meal correction.</span></p></li><li><p><span>Database contents following meal deletion.</span></p></li><li><p><span>User-specific data isolation.</span></p></li></ul><p><span>Automated database tests have passed. Live database persistence through the complete meal analysis workflow remains pending successful Gemini and ADK integration.</span></p><h2><span>3. Related Source Code and Documentation</span></h2><ul><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/documentation/firestore-schema.md"><span>Firestore Schema Documentation</span></a></p></li><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/services/firestoreMeals.js"><span>Firestore Meal Storage Service</span></a></p></li><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/routes/meals.js"><span>Meal CRUD API Routes</span></a></p></li><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/schemas/analysis.schema.json"><span>Shared JSON Analysis Contract</span></a></p></li><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/11"><span>Database Configuration Issue — DB-01</span></a></p></li><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/12"><span>Firestore Storage Issue — DB-02</span></a></p></li><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/13"><span>Database Security Issue — DB-03</span></a></p></li><li><p><a href="https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/34"><span>Meal CRUD API Issue — BE-05</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Google Database — Cloud Firestore

## Part 1: Database Setup and Structure

### 1.1 Database Overview

PlatePal uses Google Cloud Firestore as its NoSQL database for storing user profiles, companion preferences, and reviewed meal analysis results.

Firestore was selected because it integrates with Firebase Authentication, supports document-based data storage, and provides user-specific access to application records.

### 1.2 Database Configuration

| Configuration | Value |
|---|---|
| Database Platform | Google Cloud Firestore |
| Firebase Project | cs651-platepal-project2 |
| Database | (default) |
| Edition | Standard |
| Database Mode | Firestore Native |
| Region | us-west1 |
| Authentication | Firebase Authentication |
| Database Access | Firebase Admin SDK |
| Backend | Node.js and Express |
| Hosting | Google Cloud Run |

The production Firestore database configuration was
verified through the Google Cloud Console on
November 29, 2026.

**Figure DB-1. Google Cloud Firestore database
configuration and deployment region.**

<img width="1783" height="879" alt="DB1-Firestore-Database-Configuration" src="https://github.com/user-attachments/assets/9d28b1fa-7c9a-444c-ac55-622b94727faf" />


### 1.3 Collection and Document Structure

PlatePal organizes database records using the authenticated user's Firebase UID.

```
users/
  {uid}/
    displayName
    email
    companionStyle
    createdAt
    updatedAt
    meals/
      {mealId}/
        analysis
        sourceMetadata
        savedAt
        updatedAt
    goals/
      current/
        fitnessGoal
        dailyTargets
        weeklyGoals
        source
        updatedAt
```

**Figure DB-2. Firestore user profile document
and associated subcollections.**

<img width="1785" height="682" alt="DB2-Firestore-User-Profile-and-Subcollections" src="https://github.com/user-attachments/assets/4d188707-d3d4-4121-a6a0-893cb09a612c" />


Each user has a unique profile document. Meal records are stored in a nested subcollection associated with that user's profile.

This structure allows the application to retrieve individual meal histories without mixing records between different users.

### 1.4 User Profile Fields

| Field | Data Type | Description |
|---|---|---|
| displayName | String | User's display name |
| email | String | Email associated with Firebase Authentication |
| companionStyle | String | Casual, Strict, or Athlete preference |
| createdAt | Timestamp | Profile creation time |
| updatedAt | Timestamp | Most recent profile update |

Passwords and authentication credentials are managed through Firebase Authentication rather than stored in Firestore.

### 1.5 Meal Record Fields

| Field | Data Type | Description |
|---|---|---|
| analysis | Map | Validated meal analysis and nutritional estimates |
| sourceMetadata | Map | Non-sensitive photo and audio source information |
| savedAt | Timestamp | Time the reviewed meal was originally saved |
| updatedAt | Timestamp | Time of the most recent saved modification |

The analysis object follows the shared BE-08 JSON contract and includes identified foods, estimated quantities, nutritional estimates, recommendations, uncertainties, corrections, and review status.

Users must review their meal analysis before saving it. Results containing unresolved image and audio conflicts are rejected.

Raw photo and audio data, OAuth access tokens, and authentication credentials are excluded from stored meal metadata.

### 1.6 Extended Goals Storage

The integrated production application supports additional Firestore storage for personalized fitness and nutritional goals.

```
users/
  {uid}/
    goals/
      current/
        fitnessGoal
        dailyTargets
        weeklyGoals
        source
        updatedAt
```

This functionality supports user-defined goals and recommendations generated by the ADK Planner.

The extended goals implementation passed local automated testing on November 28, 2026. Production application testing on November 29, 2026, successfully demonstrated personalized goal recommendations and the application goals interface.

### 1.7 Database Security

Firebase Authentication and Express middleware protect user-specific database operations.

- Firebase ID tokens are verified by the backend.
- Database paths are constructed using the authenticated user's verified UID.
- User-supplied identifiers cannot override the authenticated user's identity.
- Meal analysis records are validated against the shared JSON schema before storage.
- Cross-user access and unauthorized modifications are rejected.
- Database timestamps are generated by the server.

The Firebase Admin SDK performs database operations on behalf of authenticated users. Backend authorization is therefore essential because Admin SDK operations bypass client-side Firestore Security Rules.

## Part 2: Database Operations and Application Usage

### 2.1 Database Operations Overview

PlatePal implements Create, Read, Update, and Delete (CRUD) functionality through authenticated Express API endpoints.

| Operation | HTTP Method | API Endpoint | Purpose |
|---|---|---|---|
| Create | POST | /api/meals | Save a reviewed meal |
| Read | GET | /api/meals | Retrieve the authenticated user's meal history |
| Update | PATCH | /api/meals/:id | Modify an existing meal |
| Delete | DELETE | /api/meals/:id | Remove an existing meal |

### 2.2 Create — Saving a Meal

After reviewing the meal analysis, the user can explicitly save the results.

The backend validates the analysis and creates a new document with a generated meal identifier.

Firestore operation:

```javascript
const ref = meals.doc();

await ref.set({
    analysis,
    sourceMetadata,
    savedAt: timestamp(),
    updatedAt: timestamp()
});
```

The record is stored under the authenticated user's meals subcollection.

### 2.3 Read — Retrieving Meal History

The Meal History interface retrieves saved meal records belonging to the authenticated user.

Firestore query:

```javascript
const snapshot = await mealsFor(uid)
    .orderBy('savedAt', 'desc')
    .get();
```

Results are ordered by their original saved timestamp, displaying the most recently saved meals first.

### 2.4 Update — Correcting a Saved Meal

Users can update reviewed meal records through the meal update endpoint.

The backend verifies that the meal exists within the authenticated user's subcollection before applying the updated analysis.

Firestore operation:

```javascript
await ref.update(changes);
```

The updatedAt timestamp changes while the original savedAt timestamp is preserved.

### 2.5 Delete — Removing a Saved Meal

Users can remove meals from their personal meal history.

The backend verifies that the requested document exists within the authenticated user's meals subcollection.

Firestore operation:

```javascript
await ref.delete();
```

Requests targeting missing or unauthorized meal records are rejected.

### 2.6 Database Testing and Validation

Automated database and meal API testing performed on November 28, 2026, produced the following results:

| Test Component | Passed | Failed |
|---|---:|---:|
| Firestore Meal Storage | 8 | 0 |
| Meal CRUD API Routes | 10 | 0 |
| **Total** | **18** | **0** |

Testing verified:

- Saving reviewed meal records.
- Rejection of unreviewed meal analyses.
- Retrieval of user-specific meal history.
- Updating and deleting owned records.
- Preservation of original saved timestamps.
- Rejection of unauthorized cross-user operations.
- Handling of missing and invalid meal identifiers.
- Exclusion of raw media and OAuth tokens from stored source metadata.

Additional testing of the extended goals implementation also passed successfully.

### 2.7 Live Database Demonstration

Production database integration testing was
successfully conducted on November 29, 2026,
using separate authenticated test accounts.

Testing demonstrated the complete application
workflow from AI-generated meal analysis to
reviewed Firestore records and user-specific
meal history.

#### 2.7.1 Create — Saving Reviewed Meals

Users successfully saved reviewed meal analysis
results through the deployed application.

Firestore Console inspection confirmed that the
saved documents contained structured meal
analysis results, nutritional estimates, audio
assertions when applicable, source metadata,
and database timestamps.

**Figure DB-3. Firestore saved meal document
containing structured analysis and audio assertions.**

<img width="1654" height="859" alt="DB3-Firestore-Saved-Meal-and-Audio-Assertions" src="https://github.com/user-attachments/assets/c00debd3-682d-450a-b783-2ef082b91fd6" />


**Figure DB-4. Saved meal source metadata, review
status, schema version, and timestamps.**

<img width="1727" height="800" alt="DB4-Firestore-Meal-Source-Metadata-and-Timestamps" src="https://github.com/user-attachments/assets/50bd1011-bc42-418d-b875-c29e73bf245d" />


The stored meal demonstrated the following:

- Shared analysis contract version 1.0.0.
- Google Photos image source.
- Recorded audio metadata.
- Audio duration of approximately 9.23 seconds.
- User-reviewed analysis status.
- Server-generated storage timestamps.
- Structured food identification and nutritional
  estimates.

A separate photo-only analysis was also successfully
saved and verified in Firestore.

**Figure DB-5. Source metadata for a saved
photo-only meal analysis.**

<img width="1706" height="838" alt="DB5-Firestore-Photo-Only-Meal-Metadata" src="https://github.com/user-attachments/assets/d10175ed-3a51-46b5-a353-f0ffcb20c1cb" />


**Figure DB-6. Stored Athlete companion meal
analysis and nutritional estimates.**

<img width="1709" height="811" alt="DB6-Firestore-Athlete-Meal-Nutritional-Data" src="https://github.com/user-attachments/assets/18a34a92-6456-48d8-ab11-3513329226fa" />


These records demonstrate that both photo-only
and combined photo/audio analysis results can be
persisted using the shared JSON contract.

#### 2.7.2 Read — Retrieving Saved Meals

The application successfully retrieved saved meal
records from the authenticated user's Firestore
subcollection.

Refreshing the application preserved access to
previously saved meal records.

**Figure DB-7. Saved meal retrieved through the
production Meal History interface.**

<img width="969" height="509" alt="D6-Production-Meal-History-Before-Update" src="https://github.com/user-attachments/assets/077dad1d-3b71-4add-88e4-b9b02cce4207" />


#### 2.7.3 Update — Correcting Saved Meals

Production testing demonstrated correction of an
estimated food portion from 200 grams to 150 grams.

The application displayed a notification indicating
that the nutritional estimates required
recalculation following the correction.

**Figure DB-8. Updated meal portion and pending
nutritional recalculation notification.**

<img width="470" height="422" alt="D7-Production-Meal-History-After-Update" src="https://github.com/user-attachments/assets/dafbad23-be64-4686-8310-33e36e771296" />


Refreshing the application confirmed that the
updated meal information remained available.

**Figure DB-9. Corrected meal information retained
following application refresh.**

<img width="311" height="424" alt="D8-Production-Meal-Update-Persistence" src="https://github.com/user-attachments/assets/9183ea3c-d1e2-441b-af64-70dc2215b149" />


#### 2.7.4 Delete — Removing Saved Meals

Production testing demonstrated deletion of a
previously saved meal through Meal History.

**Figure DB-10. Application confirmation before
deleting a saved meal.**

<img width="621" height="516" alt="D9-Production-Meal-Delete-Confirmation" src="https://github.com/user-attachments/assets/e24e1081-d634-4624-8203-7cc88a16f0fa" />


Following deletion and application refresh, the
removed meal no longer appeared in Meal History.

**Figure DB-11. Meal History following successful
deletion and application refresh.**

<img width="791" height="481" alt="D11-Meal-History" src="https://github.com/user-attachments/assets/b5808e6a-eeff-42b7-9d0b-cff9c55dc1fa" />


#### 2.7.5 User-Specific Data Isolation

Separate authenticated accounts were used to
verify that meal records remained associated with
the correct Firebase user.

Account A deleted its saved meal while Account B
retained its independently saved meal records.

**Figure DB-12. Account A meal history following
deletion of its saved record.**

<img width="979" height="696" alt="D16-Production-Account-A-Data-Isolation" src="https://github.com/user-attachments/assets/4635538e-0637-4666-9a44-0fe1eb1bf411" />


**Figure DB-13. Account B retained meal records,
demonstrating user-specific data isolation.**

<img width="902" height="612" alt="D17-Production-Account-B-Data-Isolation" src="https://github.com/user-attachments/assets/643ffcec-fb4e-408e-ac9c-d432820a5430" />


The application-level results, together with
automated authorization tests and verified
UID-based Firestore paths, support the
implementation of user-specific database access.

#### 2.7.6 Companion Preference Persistence

Companion preferences are stored in the user's
Firestore profile document.

An integration issue identified during production
testing was corrected through PR #64.

The corrected implementation retrieves the
authenticated user's stored companion preference
and persists preference changes through:

`PATCH /api/preferences`

Following deployment, the selected companion style
persisted across sign-out and sign-in.

**Figure DB-14. Production companion preference
persistence following reauthentication.**

<img width="967" height="923" alt="D27-Production-Companion-Preference-Persistence-Success" src="https://github.com/user-attachments/assets/c5028cf7-3d3f-454a-9c26-545c188b76c7" />


#### 2.7.7 Final Database Verification

| Database Feature | Verification Result |
|---|---|
| Firestore configuration | Verified |
| User profile structure | Verified |
| Meal document structure | Verified |
| Reviewed meal creation | Passed |
| Meal history retrieval | Passed |
| Meal correction | Passed |
| Meal deletion | Passed |
| Persistence following refresh | Passed |
| User-specific data isolation | Passed |
| Photo-only analysis storage | Passed |
| Photo and audio analysis storage | Passed |
| Companion preference persistence | Passed |
| Shared JSON contract compatibility | Passed |

Direct Firestore Console inspection confirmed
saved meal documents and their stored fields.

Update and deletion persistence were demonstrated
through the production application interface and
supported by automated database tests. Separate
Firestore Console before-and-after screenshots
were not captured for every CRUD operation.

Additional application testing evidence is
available on the
[Demonstration of Application Working](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Demonstration-of-Application-Working)
page.

## 3. Related Source Code and Documentation

- [[Firestore Schema Documentation](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/documentation/firestore-schema.md)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/documentation/firestore-schema.md)
- [[Firestore Meal Storage Service](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/services/firestoreMeals.js)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/services/firestoreMeals.js)
- [[Meal CRUD API Routes](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/routes/meals.js)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/routes/meals.js)
- [[Shared JSON Analysis Contract](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/schemas/analysis.schema.json)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/schemas/analysis.schema.json)
- [[Database Configuration Issue — DB-01](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/11)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/11)
- [[Firestore Storage Issue — DB-02](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/12)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/12)
- [[Database Security Issue — DB-03](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/13)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/13)
- [[Meal CRUD API Issue — BE-05](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/34)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/34)