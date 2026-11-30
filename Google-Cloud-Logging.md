# Google Cloud Logging

## 1. Logging Overview

PlatePal uses Google Cloud Run to host its deployed
application services.

Google Cloud Logging provides a platform for monitoring
deployed service activity, API requests, application
errors, and operational performance.

Logging supports application troubleshooting and helps
identify integration issues involving Express, Firebase,
Google Photos, Firestore, Gemini, and Google ADK.

## 2. API Request Monitoring

The application's backend API endpoints include:

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/health | Backend health verification |
| POST | /api/profile | Initialize or retrieve user profile |
| POST | /api/analyze | Meal photo and audio analysis |
| GET | /api/meals | Retrieve meal history |
| POST | /api/meals | Save reviewed meal results |
| PATCH | /api/meals/:id | Update a saved meal |
| DELETE | /api/meals/:id | Delete a saved meal |
| PATCH | /api/preferences | Update companion preferences |
| GET | /api/goals | Retrieve personalized goals |
| PUT | /api/goals | Save or update personalized goals |

The Python ADK service also provides endpoints
for service health verification and meal analysis.

Production request logs provide information about
HTTP methods, request URLs, response status codes,
processing latency, and deployed service revisions.

### 2.1 Backend API Request Logs

Google Cloud Logs Explorer was used to examine production backend API activity during a 24-hour monitoring period ending November 29, 2026.

The following query retrieved backend API requests:

```
resource.type="cloud_run_revision"
resource.labels.service_name="platepal-backend"
httpRequest.requestUrl:"/api/"
```

The query returned 355 log entries.

**Figure L-1A. Production backend API request activity over a 24-hour monitoring period.**

<img width="1701" height="906" alt="L6A-Production-Backend-API-Request-Logs" src="https://github.com/user-attachments/assets/56218597-4cc5-4582-b1b2-54afe4d0017d" />


A second query excluded routine health checks and CORS preflight requests to focus on functional application operations.

```
resource.type="cloud_run_revision"
resource.labels.service_name="platepal-backend"
httpRequest.requestUrl:"/api/"
httpRequest.requestMethod!="OPTIONS"
NOT httpRequest.requestUrl:"/api/health"
```

**Figure L-1B. Filtered production functional
API request logs.**

<img width="1723" height="904" alt="L6B-Production-Functional-API-Request-Logs" src="https://github.com/user-attachments/assets/9e18e909-59d8-4960-b922-f7f74123706a" />


### 2.2 API Logging Results

| Log Severity | All API Entries | Filtered Entries |
|---|---:|---:|
| Information | 323 | 185 |
| Errors | 29 | 27 |
| Warnings | 3 | 3 |
| Total | 355 | 215 |

The visible production logs documented the following API operations:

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
| POST | /api/google-photos/import | Import selected Google Photos media |

Successful analysis requests displayed processing times ranging from approximately 6.356 seconds to 37.705 seconds in the visible sample.

The logs demonstrate successful application API communication, meal creation, preference updates, Google Photos integration, goal management, and upstream service error detection.

The reported counts represent log entries rather than unique users or independent meal analyses. The displayed processing times are individual observations rather than an overall average.

Cloud Run request logs document requests received by deployed services but do not independently capture every outbound external API operation.

## 3. Logging and Error Handling

Application logging assists with identifying:

- Successful and unsuccessful API requests.
- HTTP response status codes.
- Authentication and authorization failures.
- External API availability issues.
- Meal analysis processing times.
- ADK identification and coaching stages.
- Request timeouts.
- Production deployment revisions.

Sensitive credentials, API keys, authentication
tokens, and private user information should not
be exposed through application logs.

### 3.1 HTTP Response Interpretation

| Status Code | Interpretation |
|---|---|
| 200 | Successful request |
| 201 | Resource successfully created |
| 400 | Invalid request or rejected input |
| 401 | Missing or invalid authentication |
| 403 | Forbidden operation |
| 404 | Requested resource not found |
| 502 | Upstream service failure |
| 503 | Service unavailable |

The status codes above describe expected API
response categories and are not intended to imply
that every status was observed in production.

## 4. Local Integration Logging

During local integration testing on November 28,
2026, the Python ADK service recorded analysis
identifiers, processing stages, provider errors,
and elapsed processing times.

The logs assisted in diagnosing Gemini authentication
failures, billing restrictions, provider availability
issues, and analysis timeouts.

One live analysis attempt successfully completed
food identification before timing out during coaching.

**Figure L-2. Local ADK diagnostic logs illustrating
identification, coaching, and timeout events.**

<img width="763" height="226" alt="Live_ADK_Timeouts" src="https://github.com/user-attachments/assets/b3a931ec-16b9-4753-b311-0c4ec224cbfb" />

These results represent local application logging
rather than production Google Cloud Logging.

## 5. Cloud Run Service Verification

The deployed Express backend returned HTTP 200 OK
from its health endpoint on November 28, 2026.

The response included Google Cloud response headers,
a trace context identifier, and the configured
frontend CORS origin.

**Figure L-3. Initial Cloud Run backend health
verification and response headers.**

<img width="1452" height="220" alt="Screenshot 2026-11-28 125444" src="https://github.com/user-attachments/assets/55ad279f-5ef4-4e7c-ba28-2353fb40b2e8" />

Following updated production deployment on
November 29, 2026, backend health and authentication
verification were repeated successfully.

**Figure L-4. Updated backend health verification
and unauthorized preference request rejection.**

<!-- INSERT CL4 -->

The health endpoint returned HTTP 200, while an
unauthenticated preference request returned HTTP 401.

These results confirm service availability and
authentication enforcement for the tested endpoint.

## 6. Production Google Cloud Logging

### 6.1 Meal Analysis Request Initiation

Production Cloud Logging captured the initiation
of meal analysis requests forwarded to the ADK
service.

Analysis identifiers assist with correlating events
associated with an individual meal analysis.

**Figure L-5. Production ADK analysis request
initiation and processing information.**

<!-- INSERT L3 -->

### 6.2 ADK Agent Execution

Production logging demonstrated execution of the
multi-agent meal analysis workflow, including:

- Food identification.
- Meal coaching.
- Personalized goal planning.

**Figure L-6. Production Cloud Logging evidence
of ADK agent execution.**

<!-- INSERT L1 -->

These logs demonstrate that the deployed application
uses actual ADK agent execution to process meal
information and generate personalized recommendations.

### 6.3 Successful Analysis and Response Validation

A successful production analysis trace was examined
on November 29, 2026.

The trace demonstrated completed agent execution,
structured response validation, and an elapsed
processing time of approximately 7.987 seconds.

**Figure L-7. Successful production ADK analysis
trace, response validation, and elapsed time.**

<!-- INSERT L2 -->

The recorded processing time represents one
observed analysis request rather than an average
application performance measurement.

### 6.4 Production Error Monitoring

Independent mobile application testing identified
an image analysis request that failed during ADK
processing.

Google Cloud Logging recorded HTTP 400 responses
from the ADK service and corresponding HTTP 502
responses from the Express backend.

**Figure L-8. Production Cloud Logging evidence
of ADK request rejection and corresponding
Express upstream service errors.**

<!-- INSERT L4 -->

Inspection of the ADK source code identified
request validation procedures involving:

- Base64 image decoding.
- Supported media types.
- Image size limitations.
- Image dimension limitations.
- Image content verification.

**Figure L-9. ADK request validation source code
examined during error investigation.**

<!-- INSERT L5 -->

The precise cause of the initial JPEG rejection
was not established.

A subsequent PNG image submitted through the same
mobile application completed meal analysis
successfully.

The incident demonstrates how Cloud Logging and
source code inspection can assist with isolating
integration failures.

Figure L-9 represents source code inspection,
not a Cloud Logging entry.

## 7. Production Deployment Monitoring

An integration issue involving companion preference
persistence was corrected through PR #64.

Updated backend and frontend containers were
successfully deployed to Google Cloud Run on
November 29, 2026.

| Service | Production Revision | Traffic |
|---|---|---|
| Backend | platepal-backend-00004-v4n | 100% |
| Frontend | platepal-frontend-00008-kth | 100% |

**Figure L-10. Updated backend production revision
and traffic migration.**

<!-- INSERT CL5 -->

**Figure L-11. Updated frontend production revision
and traffic migration.**

<!-- INSERT CL9 -->

Previous revisions remain available for rollback.

Deployment records support the identification of
the production revisions associated with
application behavior and request logs.

## 8. Logging Findings and Limitations

Google Cloud Logging contributed to several
important development and operational activities:

- Verification of deployed service availability.
- Identification of authentication failures.
- Confirmation of actual ADK agent execution.
- Validation of successful analysis processing.
- Investigation of image analysis failures.
- Verification of updated production revisions.

Logging also identified opportunities for future
improvements, including:

- More detailed, non-sensitive media validation
  error reporting.
- Consistent request correlation across services.
- Expanded endpoint-level monitoring.
- Aggregated latency and error-rate measurements.
- Improved external service failure diagnostics.

Individual request logs provide diagnostic evidence
but do not independently establish average
performance, overall reliability, or comprehensive
external API usage.

## 9. Final Logging Status

As of November 29, 2026, local diagnostic logging,
production Cloud Run request monitoring, ADK
execution logging, error investigation, and
deployment verification have been demonstrated.

Google Cloud Logging supports the monitoring
and troubleshooting of the deployed PlatePal
application throughout its integrated workflow.

Additional functional and database evidence
is available on the following Wiki pages:

- [Demonstration of Application Working](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Demonstration-of-Application-Working)
- [Google Database](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Google-Database)
- [Description](https://github.com/GoldDust325/CS651-Project2-PlatePal/wiki/Description)