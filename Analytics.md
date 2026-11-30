# Google Analytics and Application Evaluation

## 1. Analytics Overview

PlatePal's analytics objectives include evaluating application usage, user interaction, feature engagement, AI performance, and operational reliability.

The project distinguishes three evaluation areas:

- Google Analytics frontend and backend event tracking.
- Google Cloud Logging operational metrics.
- Comparative AI processing and recommendation
  evaluation.

Each area provides different measurements and
requires independent verification.

## 2. Frontend Analytics

Frontend analytics are intended to measure user
interactions with the PlatePal application.

Proposed event measurements include:

- Application page views.
- Local meal photo selection.
- Google Photos image imports.
- Audio recording usage.
- Companion style selection.
- Meal analysis requests.
- Meal History interactions.
- Meal saving, correction, and deletion.

Production application testing demonstrated these functional workflows. However, functional testing does not independently establish that the corresponding Google Analytics events were recorded.

### 2.1 Google Analytics Event Verification

<!-- INSERT VERIFIED FRONTEND GOOGLE ANALYTICS
DASHBOARD AND EVENT SCREENSHOTS -->

Final frontend Google Analytics event definitions, event counts, and dashboard evidence require verification.

## 3. Backend Analytics

Backend operational metrics were collected using Google Cloud Logs Explorer during a 24-hour monitoring period ending November 29, 2026.

### 3.1 Production API Activity

| Log Severity | All API Entries | Filtered Functional Entries |
|---|---:|---:|
| Information | 323 | 185 |
| Errors | 29 | 27 |
| Warnings | 3 | 3 |
| Total | 355 | 215 |

The filtered query excluded routine health checks and CORS preflight requests.

**Figure AN-1. Production backend API activity during the 24-hour monitoring period.**

<img width="1701" height="906" alt="L6A-Production-Backend-API-Request-Logs" src="https://github.com/user-attachments/assets/f2d4e04d-3574-4656-89e7-674041474362" />

**Figure AN-2. Filtered functional backend API activity.**

<img width="1723" height="904" alt="L6B-Production-Functional-API-Request-Logs" src="https://github.com/user-attachments/assets/2a2cefea-db56-45b7-b5df-92e3c6d34acf" />


### 3.2 Observed API Operations

| Method | Endpoint | Observed HTTP Status |
|---|---|---|
| POST | /api/profile | 200 |
| POST | /api/analyze | 200, 502 |
| POST | /api/google-photos/import | 200 |
| PATCH | /api/preferences | 200 |
| GET | /api/meals | 200 |
| POST | /api/meals | 201 |
| GET | /api/goals | 200 |
| PUT | /api/goals | 200 |

The observed logs demonstrate authenticated application activity, meal analysis, Google Photos integration, database operations, and personalized goal management.

### 3.3 Analysis Processing Times

Individual successful production analysis requests displayed processing times ranging from approximately 6.356 seconds to 37.705 seconds within the visible logging sample.

A separately examined ADK analysis trace recorded approximately 7.987 seconds of processing time.

These observations are individual measurements and do not establish average response time.

### 3.4 Backend Google Analytics Verification

Cloud Logging metrics represent operational service activity rather than Google Analytics event tracking.

<!-- INSERT VERIFIED BACKEND GOOGLE ANALYTICS
EVENT SCREENSHOTS -->

Backend Google Analytics event collection requires separate verification.

## 4. Analytics Representation and Visualization

The production backend log distribution is
illustrated in Figures AN-1 and AN-2 in Section 3.

### 4.1 Distribution of Log Severity

| Log Severity | All API Entries | Filtered Functional Entries |
|---|---:|---:|
| Information | 91.0% | 86.0% |
| Errors | 8.2% | 12.6% |
| Warnings | 0.8% | 1.4% |

Information-level entries represented the majority of recorded backend activity.

The higher proportion of error entries in the filtered results reflects the exclusion of routine health checks and CORS preflight requests.

These percentages describe log severity rather than application success or failure rates.

### 4.2 Google Analytics Visualizations

<!-- INSERT VERIFIED GOOGLE ANALYTICS CHARTS
AND DASHBOARD VISUALIZATIONS -->

Frontend engagement and backend Google Analytics event visualizations remain pending verification.


## 5. Comparative AI Evaluation

The repository contains an evaluation framework designed to compare four processing approaches.

| Approach | Description |
|---|---|
| Photo Only | Food identification using visual input |
| Audio Only | Food identification using spoken descriptions |
| Photo and Audio | Combined multimodal food identification |
| Gemini and ADK | Combined analysis with structured ADK coaching |

### 5.1 Evaluation Framework

| File | Purpose |
|---|---|
| evaluation/run.py | Executes comparative processing approaches and records measurements |
| evaluation/report.py | Generates a comparative HTML evaluation report |
| evaluation/manifest.example.jsonl | Defines the sample dataset structure |
| evaluation/human-scores.csv | Provides a template for human recommendation evaluation |

The evaluation framework supports measurements including:

- Successful and unsuccessful processing attempts.
- Processing latency.
- Food identification precision, recall, and F1.
- Recommendation usefulness and contextual relevance.
- Companion style consistency.
- Recommendation grounding.
- Token consumption and estimated processing cost.

### 5.2 Evaluation Results

<!-- INSERT COMPLETED AI EVALUATION RESULTS,
COMPARISON CHARTS, AND HUMAN REVIEW FINDINGS -->

The evaluation framework is implemented in the repository. Completed labeled datasets, comparative measurements, and human recommendation scores were not available in the inspected repository.

No numerical accuracy, cost, or comparative performance conclusions are reported without verified evaluation results.

[View Evaluation Framework](https://github.com/GoldDust325/CS651-Project2-PlatePal/tree/main/evaluation)

## 6. Analytics Interpretation

The production Cloud Logging observations demonstrate that the deployed application successfully processed requests across its primary backend workflows.

Information-level entries represented the largest category within both logging queries.

Error and warning entries demonstrate that production testing also encountered unsuccessful requests and integration challenges.

Observed analysis failures included ADK request rejections and corresponding Express upstream service errors.

Variation in individual analysis processing times suggests that processing latency may depend on submitted media, external service conditions, and agent execution requirements.

Additional controlled measurements are required to establish the contribution of each factor.

The available operational evidence supports application functionality and troubleshooting but does not establish typical end-user behavior or the superiority of one AI processing approach.

## 7. Analytics Limitations

The current evaluation has several limitations:

- Limited testing population.
- Short production monitoring period.
- Development and testing requests may not represent normal application usage.
- Intentional invalid requests and authentication tests may contribute to error counts.
- Multiple requests may originate from the same authenticated user or testing session.
- Individual response times do not establish average application performance.
- Gemini service availability may influence processing times and failure counts.
- Exact-label food identification scoring may penalize equivalent food names or synonyms.
- Missing cost measurements must not be treated as zero processing cost.
- Cloud Logging does not replace Google Analytics event and engagement measurements.
- Completed comparative AI evaluation results require separate verification.

The current findings should be interpreted as descriptive observations from development and production testing rather than statistically representative conclusions.

## 8. Related Development Issues

- [AN-01 — Frontend and Backend Analytics Tracking](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/5)
- [AN-02 — AI Comparison Dataset and Evaluation Method](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/6)
- [AN-03 — Compare Processing Approaches](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/7)
- [AN-04 — Analytics Charts and Findings](https://github.com/GoldDust325/CS651-Project2-PlatePal/issues/8)

## 9. Current Status

| Evaluation Area | Status |
|---|---|
| Production operational data collection | Completed |
| Cloud Logging visualization | Documented |
| Operational findings and limitations | Documented |
| AI evaluation framework | Implemented |
| Completed comparative AI results | Pending verification |
| Frontend Google Analytics tracking | Pending verification |
| Backend Google Analytics tracking | Pending verification |

Additional production monitoring evidence is available on the
[Google Cloud Logging](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Google-Cloud-Logging)
page.