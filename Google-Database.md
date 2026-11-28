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
```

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

The ADK integration branch introduces additional storage for personalized fitness and nutritional goals.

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

The extended goals implementation passed local automated testing on November 28, 2026. Final production integration remains pending.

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

Live application and Firestore Console screenshots are pending final end-to-end integration testing.

The final demonstration will document:

- Firestore database structure.
- Database contents before saving a meal.
- Creation of a new meal record through the application.
- Retrieval of the saved meal through Meal History.
- Database changes following a meal correction.
- Database contents following meal deletion.
- User-specific data isolation.

Automated database tests have passed. Live database persistence through the complete meal analysis workflow remains pending successful Gemini and ADK integration.

## 3. Related Source Code and Documentation

- [[Firestore Schema Documentation](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/documentation/firestore-schema.md)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/documentation/firestore-schema.md)
- [[Firestore Meal Storage Service](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/services/firestoreMeals.js)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/services/firestoreMeals.js)
- [[Meal CRUD API Routes](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/routes/meals.js)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/routes/meals.js)
- [[Shared JSON Analysis Contract](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/schemas/analysis.schema.json)](https://github.com/GoldDust325/CS651-Project2-PlatePal/blob/main/server/schemas/analysis.schema.json)
- [[Database Configuration Issue — DB-01](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/11)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/11)
- [[Firestore Storage Issue — DB-02](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/12)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/12)
- [[Database Security Issue — DB-03](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/13)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/13)
- [[Meal CRUD API Issue — BE-05](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/34)](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/34)