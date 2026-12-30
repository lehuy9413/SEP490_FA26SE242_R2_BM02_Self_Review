

![][image1]

**CAPSTONE PROJECT REPORT**

**Report 5 – Software Test Documentation**

– Ho Chi Minh City, December 2026 –

**Table of Contents**

[I. Record of Changes	3](#i.-record-of-changes)

[II. Testing Documentation	**4**](#ii.-testing-documentation)

[1\. Scope of Testing	4](#1.-scope-of-testing)

[1.1. In-Scope	4](#1.1.-in-scope)

[1.2. Out-Scope	4](#1.2.-out-scope)

[1.3. Assumptions and Constraints	4](#1.3.-assumptions-and-constraints)

[2\. Test Strategy	5](#2.-test-strategy)

[2.1 Testing Types	5](#2.1-testing-types)

[2.2 Test Levels	14](#2.2-test-levels)

[2.3 Supporting Tools	16](#2.3-supporting-tools)

[3\. Test Plan	17](#3.-test-plan)

[3.1 Human Resources	17](#3.1-human-resources)

[3.2 Test Environment	19](#3.2-test-environment)

[3.3 Test Milestones	21](#3.3-test-milestones)

[4\. Test Cases & Test Reports	23](#4.-test-cases-&-test-reports)

[5\. AI Model Evaluation & Empirical Study	26](#5.-ai-model-evaluation-&-empirical-study)

[5.1 Experimental Design & Evaluation Metrics	27](#5.1-experimental-design-&-evaluation-metrics)

[5.2 Dataset Construction & Anti-Leakage Splitting	27](#5.2-dataset-construction-&-anti-leakage-splitting)

[5.3 Model Architecture & Fine-Tuning Configuration	28](#5.3-model-architecture-&-fine-tuning-configuration)

[5.4 Quantitative Benchmark Results	29](#5.4-quantitative-benchmark-results)

[5.5 Independent Human Relabelling Study (Inter-Annotator Agreement)	32](#5.5-independent-human-relabelling-study-\(inter-annotator-agreement\))

[5.6 Inference Efficiency & Deployment Cost	33](#5.6-inference-efficiency-&-deployment-cost)

[5.7 Discussion, Operational Telemetry & Limitations	34](#5.7-discussion,-operational-telemetry-&-limitations)

# **I. Record of Changes** {#i.-record-of-changes}

| Date | A\*M, D | In charge | Change Description |
| ----- | ----- | ----- | ----- |
| 16/10/2026 | A | Ho Minh Nghia | Added Section 2.1 Testing Types for Client/Mobile tier (Functional, UI/UX & Responsive, Usability & Accessibility, Network Simulation & Offline Resilience, Security & Permission, Performance & Battery Testing). |
| 16/10/2026 | A | Ho Minh Nghia | Added Section 2.2 Test Levels (Unit, Integration, System, Acceptance/UAT) and Table 2.1 Test Types vs. Test Levels Mapping Matrix. |
| 16/10/2026 | A | Ho Minh Nghia | Added Section 3.2 Test Environment table specifying 3 physical test devices (iPhone 12 Pro Max, Samsung Galaxy A50, iPhone 11 under Viettel 4G/5G) and supporting testing tools/infrastructure. |
| 16/10/2026 | A | Pham Trung Tin | Added Sections 2.1.7 – 2.1.9 Testing Types for the Web Command Center Dashboard (Operator): Functional UI Testing, WebSocket Real-time Testing (SignalR hub) and Cross-browser & Responsive Compatibility Testing.  |
| 20/10/2026 | A |  Vo Hai Hao | Completed Section 2.3 Supporting Tools and Feature 4 Test Levels contribution; synchronized 22 Feature 4 test cases with Excel. All new execution results are Pending / Not executed.  |
| 05/10/2026 | A | Nguyen Minh Tan | Drafted API Integration testing guidelines, SignalR connection setup, and Mock services. |
| 16/10/2026 | M | Nguyen Minh Tan | Completed Section 2.1 Non-Functional Testing (Performance, Stress, Network Latency, Security & Privacy). |
| 16/10/2026 | M | Nguyen Minh Tan | Formulated Section 2.2 Test Levels Matrix mapping all test types across Unit, Integration, System, and Acceptance levels. |
| 16/10/2026 | A | Nguyen Minh Tan | Completed Feature 5 (API, Real-time & Non-Functional) test cases, WebSocket 1–3s sync benchmarks, and raw statistics for QA Lead. |
| 06/12/2026 | M | Nguyen Minh Tan | Synchronized the entire document with the final Capstone Project Document (Report 7): updated all sections, tables and diagrams to match the final revised version; renumbered figures and tables from 1\. |
| 16/10/2026  | A | Le Quoc Huy | Added Section 1 (Scope of Testing): Defined system-wide testing scope covering Web Command Center Dashboard, Mobile Apps (iOS/Android), AI Inference Pipeline, and Real-time WebSocket (SignalR hub), along with project assumptions and constraints.  |
| 22/10/2026  | A | Le Quoc Huy | Added Section 3.1 (Human Resources): Defined QA team structure, roles, and task assignments across modules (Mobile, Web Dashboard, AI Pipeline, and Integration testing).  |
| 28/10/2026  | A | Le Quoc Huy | Added Section 3.2 (Test Environment): Specified AI/Backend testing infrastructure including GPU servers, Google Colab Pro instances, cloud staging servers, and API testing environments.  |
| 04/11/2026  | A | Le Quoc Huy | Added Section 3.3 (Test Milestones): Established project testing schedule, phase deadlines (Unit, Integration, System, UAT), and delivery checkpoints from October to November 2026\.  |
| 15/11/2026  | M | Le Quoc Huy | Updated Section 1 & Section 3.3: Adjusted testing scope constraints for AI Pipeline latency thresholds and updated milestone timelines following mid-phase integration reviews.  |
| 25/11/2026  | A | Le Quoc Huy | Added Section 5 (Test Reports): Compiled preliminary team-wide test execution metrics, defect statistics, and pass/fail rates across all system components.  |
| 30/11/2026  | M | Le Quoc Huy | Finalized Section 5 (Test Reports) & Record of Changes: Consolidated final test execution summary, overall completion rate, quality evaluation remarks, and finalized document sign-off.  |
| 3/12/2026 | M | Ho Minh Nghia | Added Mobile Unit Test cases (12 functions, 90 passed Vitest test cases) to the Unit Test report and updated the 5 Mobile functional test cases in the Test Report. |

\*A \- Added M \- Modified D \- Deleted

# **II. Testing Documentation** {#ii.-testing-documentation}

## **1\. Scope of Testing** {#1.-scope-of-testing}

### **1.1. In-Scope** {#1.1.-in-scope}

Web CAD Dashboard & Admin Portal: Testing of the digitized GIS campus map interface, the CAD priority queue (prioritizing Level 0 and Level 3 incidents), and the incident verification mechanism (a "human-in-the-loop" process for confirming incidents, overriding severity levels, or canceling erroneous entries). This also includes testing the dispatch recommendation engine (comparing "Nearest-Available" vs. "Load-Aware" allocation strategies), Role-Based Access Control (RBAC), and an immutable incident audit trail.

Mobile Applications (Worker App & QRT Rescuer App): Android testing covers SOS reporting, scene evidence capture, road navigation, GPS tracking and completion reports. iOS validation remains planned and is not claimed as completed in this report. 

Evaluation of TriageVL-3B, the team's fine-tuned Qwen2.5-VL-3B model (4-bit QLoRA), served by a FastAPI service (Transformers / bitsandbytes / PEFT) on a Kaggle Tesla T4 GPU, and of the cloud fallback Qwen3-VL-32B via OpenRouter. Key validations include:

• Seven-class triage accuracy (Fire L1–L3, Accident L1–L3, None) on the 2,611-image held-out test split of public fire, accident and road images (Section II.5); congestion evidence is evaluated as a separate flag.

• Severity agreement with the reference labels on the Level 0–3 scale.

• Quality of the Vietnamese incident summary.

• Fallback behaviour when the primary service is unavailable or times out (switch to OpenRouter, then Level 0).

Real-time WebSocket & Notification Layer: Testing of the SignalR WebSocket hub (/hubs/tracking) for transmitting rescue vehicle GPS coordinates with a latency of under 1 second, including automated incident queue synchronization and the delivery of high-priority emergency alerts—featuring a siren sound—via FCM HTTP v1 to mobile devices, even when the screen is locked.

REST API Gateway & Security: Comprehensive testing of all HTTP endpoints, including JWT Bearer authentication, refresh token mechanisms, Single Sign-On (SSO) via Google OAuth 2.0, and input data integrity validation (using FluentValidation).

### **1.2. Out-Scope** {#1.2.-out-scope}

Integration with external public emergency services (such as 114 or 115\) is not tested, as the system’s scope has been narrowed to focus exclusively on the enclosed premises of the High-Tech Park.

Physical IoT sensor hardware, production lines, and electronic actuators on patrol vehicles are not tested.

Financial payment gateways and commercial invoicing systems are excluded.

### **1.3. Assumptions and Constraints** {#1.3.-assumptions-and-constraints}

Network Connectivity: All mobile devices and Web Client workstations must operate within an environment with stable campus Wi-Fi or 4G/5G coverage.

Media Constraints: File uploads to Cloudinary are strictly limited: a maximum of 10 MB for images (JPEG, PNG, WEBP) and 30 MB for videos (MP4, MOV).

AI Timeout Constraint: The primary AI service (TriageVL-3B) is given 120 seconds per request, and each call to the cloud fallback via OpenRouter is capped at 20 seconds (up to 3 retries, 90 seconds in total, with a circuit breaker). If both fail, the incident is set to "Fallback Level 0" (Unclassified). The target is an AI result on the operator queue within 30 seconds (p95).

Geofencing Constraint: All submitted GPS coordinates are cross-referenced against the PostGIS boundary polygon of the High-Tech Park; any coordinates falling outside this area will be flagged with a warning.

## **2\. Test Strategy** {#2.-test-strategy}

The testing strategy for the project is designed to ensure functional integrity, high availability, real-time performance, and data security for the emergency response system within the High-Tech Park. The scope encompasses six core subsystems:

Feature 1: Citizen SOS, Hazard Reporting & Real-time Tracking (Mobile & Web)

Feature 2: Authentication, User Account & Medical Profile (Mobile, Web, Backend)

Feature 3: Command Center Web Dashboard & Real-time Dispatch (Dispatcher CAD)

Feature 4: Rescue Staff App & Back-office Admin Management

Feature 5: REST API Gateway, Real-Time WebSocket, Security & Non-Functional

Feature 6: AI-assisted Hazard Classification & Severity Scoring (Qwen2.5-VL Multimodal)

### **2.1 Testing Types** {#2.1-testing-types}

The mobile client tier (Emergency Dispatch Mobile Client) is engineered usingReact Native 0.88.1 (Expo SDK 58\) and TypeScript , deeply integrating on-device hardware capabilities (GPS Sensor via expo-location, Camera/Media Library via expo-image-picker, Digital Mapping via Leaflet in a WebView, and Local Persistence via @react-native-async-storage/async-storage). It interfaces with backend services via a RESTful Web API (.NET 9.0 Clean Architecture), Firebase Cloud Messaging (FCM), and a dual-tier AI pipeline (YOLO for on-scene hazard detection and Qwen Vision-Language for contextual severity classification).

The system manages 3 specific incident categories: Fire, Traffic Accident, and Traffic Congestion. Traffic Congestion serves as an auxiliary informational alert without severity grading, whereas Fire and Accident incidents undergo multi-level severity classification to mobilize specialized emergency response units.

#### **2.1.1. Functional Testing**

Objective: Verify the behavioral correctness of all mission-critical user workflows for both Citizens and Field Workers / Responders according to the Software Requirements Specification (SRS). Core functionalities include: initiating emergency SOS alarms, capturing and uploading on-scene media (photos/videos), reverse-geocoding GPS coordinates into human-readable street addresses, submitting auxiliary traffic congestion reports, tracking real-time vehicle locations and estimated time of arrival (ETA), and receiving AI processing results (YOLO detects visual entities such as flames, smoke, damaged vehicles, and road obstacles; Qwen Vision-Language classifies severity levels for Fire and Accident emergencies, while Traffic Congestion is recorded as an unranked auxiliary notice).

Technique:

* Black-box Testing: Verifying functionality against end-to-end user operational scenarios without inspecting internal state.  
* Equivalence Partitioning: Segmenting input domains into valid and invalid classes (e.g., valid coordinates vs. null/out-of-bounds coordinates; image file size \<= 10MB vs. \> 10MB).  
* Boundary Value Analysis: Testing behavioral thresholds (e.g., SOS hold duration: 1.9s does not trigger, \>= 2.0s triggers camera immediately; maximum text note length).  
* Decision Table Testing: Validating combinatorial logic for the 3 distinct incident categories (Fire and Traffic Accident with severity levels, and Traffic Congestion without severity grading).

Completion Criteria:

* 100% of Critical and High priority functional test cases are executed with a Pass status.  
* Zero unresolved Blocker, Critical, or Major defects impacting SOS signaling, incident creation, or map visualization.  
* Traffic congestion hotspots (reported by rescue staff or confirmed by the Operator from AI congestion evidence) display on the Live Map as auxiliary alerts without a severity level, while Fire and Accident incidents display their classified severity badges.  
* All error conditions and peripheral states (e.g., camera permission denied, location disabled) gracefully present actionable user guidance.

####  **2.1.2. UI/UX & Responsive Testing**

 Objective: Ensure that the user interface maintains strict visual consistency, adheres to the defined Design System tokens, and seamlessly adapts across heterogeneous screen viewports (ranging from compact displays \< 375px to large displays \> 430px). Ensure comprehensive support for hardware safe areas (display cutouts, notch, Dynamic Island, and Android virtual navigation bars). Crucial touch targets (SOS Pulse button, capture shutter, hotline speed-dial buttons) must strictly reside within the ergonomic thumb-reach zone.

Technique:

* Visual Inspection: Comparing pixel rendering against Figma UI/UX design specifications across diverse aspect ratios (16:9 to 20:9).  
* Dynamic Metric Scaling: Validating layout responsiveness utilizing react-native-size-matters and the custom useResponsive hook (moderateScale, fontScale, isSmallDevice).  
* Orientation Constraint: Enforcing fixed portrait orientation to prevent accidental UI disorientations during distress situations.

Completion Criteria:

* Zero uncontrolled text clippings, overlapping components, or obscured primary action buttons across all target screen densities.  
* Bottom sheets and dialog modals (MediaReportModal, SosSuccessModal, StaffNotificationsModal) render within viewport boundaries and support smooth gesture dismissals.

#### **2.1.3. Usability & Accessibility Testing**

 Objective: Guarantee that under extreme stress and panic, citizens can successfully transmit an emergency SOS beacon within 3 seconds using minimal intuitive interactions. Ensure high visual contrast, clear haptic/vibration sensory feedback, and full compliance with assistive screen readers for visually impaired users.

Technique:

* User Journey Simulation: Measuring cognitive friction, interaction steps, and elapsed time from app cold launch to successful SOS broadcast.  
* Haptic Feedback Verification: Validating urgent rhythmic vibration patterns (Vibration.vibrate(\[0, 250, 100, 250\])) upon emergency trigger.  
* Accessibility Audit: Inspecting accessibility attributes (accessible=true, accessibilityLabel, accessibilityRole='button') across interactive elements.

Completion Criteria:

* First-time users successfully dispatch an emergency alarm within \<= 3 seconds without prior training or reference manual.  
* Assistive screen readers (TalkBack on Android, VoiceOver on iOS) accurately announce the SOS button state and resolved current address.

#### **2.1.4. Network Simulation & Offline Resilience Testing**

 Objective: Verify that connection loss during SOS submission is handled without a crash or a false success message, and that the client recovers when connectivity returns. Persistent offline queueing and automatic background synchronization are outside the implemented scope. 

Technique:

*  Network Throttling: Simulating degraded profiles (Offline, High Latency 2000ms, Packet Loss 20%, Throttled 3G).  
* Sudden State Transition Testing: Switching connectivity states (Online \-\> Offline \-\> Online) mid-submission.  
*  Idempotency Verification: At the API level, repeat an SOS request using the same idempotency key and verify that it returns the existing incident without creating a duplicate. 

Completion Criteria:

*  The application does not freeze, crash, or show an unhandled blank screen upon abrupt connection loss.  
*  Failed offline submissions must not be presented as successfully created incidents. After reconnection, users can check report status and retry as needed. 

#### **2.1.5. Security & Device Permission Testing**

Objective: Ensure that hardware runtime permissions (Foreground Location, Camera, Photo Library, and Push Notifications) conform strictly to Android and iOS platform security standards. Validate secure storage of JWT Access/Refresh tokens and guarantee that sensitive health profile data (blood type, medical history, emergency contacts) remain encrypted in transit and protected against unauthorized leakage.

Technique:

*  Permission Grant/Revocation Matrix: Testing application behavior across Granted, Denied, and 'Never Ask Again' permission states.  
*  Token Refresh Flow: Validating automated silent token refresh cycles via /api/auth/refresh through Axios interceptors.  
*  Log & Transport Leakage Inspection: Verifying that JWT tokens, passwords, and PII are never emitted to production release logs or unencrypted HTTP channels.

Completion Criteria:

*  Denial of camera or location permissions displays informative dialogs prompting navigation to system settings rather than crashing.  
*  All outbound network communication is enforced over HTTPS/TLS with proper Authorization: Bearer \<token\> headers.

####  **2.1.6. Performance & Battery Consumption Testing**

Objective: Measure cold/warm launch latency, frame rate stability during complex map interactions (pan, zoom, multi-marker rendering via Mapbox), media compression and upload throughput, RAM footprint, and battery drain associated with continuous GPS polling.

Technique:

* Profiling: Tracking CPU and memory allocation using Android Studio Profiler and Xcode Instruments.  
* Frame Rate Monitoring: Benchmarking UI rendering thread to ensure consistent 60 FPS across interactive animations.

Completion Criteria:

* Rendering performance sustains \>= 55 \- 60 FPS during normal map interactions and bottom-sheet dragging.  
* On-scene image compression and Cloudinary upload completes within \<= 3.5 seconds over standard 4G networks.  
* App memory consumption remains below 250 MB during active map navigation sessions.

#### **2.1.7. Functional UI Testing (Web Command Center Dashboard)**

Objective: Verify that every Operator workflow on the dashboard behaves correctly. This covers the CAD Live Map (incidents in the Fire and Accident branches color-coded by severity Level 1–3, vehicle and fixed-station positions, traffic-jam markers, marker clustering, drag-and-drop of a vehicle onto an incident); the priority queue (Level 3 and Level 0 / Unclassified incidents together in the first tier, then Level 2, then Level 1, with FIFO ordering inside each tier; congestion hotspots are shown on the Live Map, not in the queue); the 2-minute soft lock when an Operator opens a case; the Human-in-the-Loop AI verification panel (media shown side by side with AI event type, level, confidence % and hazard tags; confirm or override with a mandatory reason of at least 5 characters written to IncidentAuditTrail; masked phone number with an audited "Show number" action; cancellation of false reports and blacklisting in BlockedPhoneNumberList for 7 days / 30 days / 1 year / permanently); the dispatch recommendation panel (vehicle type matched to incident type, Nearest-Available vs. Load-Aware ranking, automatic search expansion according to administrator-configured distance thresholds, 1-click assignment, selection of 2–5 vehicles for Level 3); and the escalation alarm (red border and alert on the whole dashboard).

Technique:

*  Scenario-based Black-box Testing: Executing end-to-end Operator scenarios (receive incident → open case → verify/override AI result → dispatch → monitor → close) against the expected business behavior without inspecting internal code.  
*  Equivalence Partitioning & Boundary Value Analysis: Override reason of 4 characters (rejected) vs. 5 characters (accepted); number of vehicles for a Level 3 incident at 1, 2, 5 and 6; soft lock released at 1:59 vs. 2:00; escalation triggered at 4:59 vs. 5:00 by day and at 2:29 vs. 2:30 at night (22:00–06:00), including the 21:59 / 22:00 and 05:59 / 06:00 switch-over points.  
*  Decision Table Testing: Combinations of incident branch (Fire / Accident / Traffic Jam) × severity level (1–3) × vehicle type (fire truck / ambulance) × vehicle status (Available / OnMission / Recovery / Maintenance) to check which vehicles are suggested and which are blocked.  
*  State Transition Testing: Verify that the UI permits only legal transitions defined separately for incidents, dispatch assignments, and rescue vehicles. Incident statuses include Pending, AiProcessing, AiProcessed, Verified, Dispatched, InProgress, Completed, Cancelled, Escalated, and Linked, as applicable. The normal dispatch assignment sequence is Dispatched → Accepted → EnRoute → OnScene → Completed, with Rejected and Cancelled handled according to business rules. Incident completion must satisfy the required mission completion conditions.   
* Concurrency Testing: Two Operator sessions opening the same case or assigning the same vehicle at the same time; the second action must be refused (soft lock / RowVersion conflict, HTTP 409\) with a clear message.  
*  Role-Based Access Checks: Logging in as Operator, Admin, RescueStaff and Citizen to confirm that only authorized roles can open the dashboard and each action (override, blacklist, show phone number) is visible only to permitted roles.  
*  Automated UI Regression: Re-running the critical Operator scenarios as browser automation scripts (e.g. Playwright) after every build.

Completion Criteria:

*   100% of Critical and High priority dashboard test cases are executed with a Pass status, and at least 95% of all dashboard test cases pass.  
*   Zero open Blocker, Critical or Major defects on queue ordering, soft lock / concurrency, AI override, dispatch assignment or escalation alarm.  
*   Every override, "Show number" action and cancellation produces exactly one matching record in the immutable audit trail.  
*   Every validation error (short override reason, wrong vehicle type, locked case, 409 conflict) shows a clear message and leaves the screen in a consistent state.

#### **2.1.8. WebSocket Real-time Testing (SignalR Hub)**

Objective: Verify that the dashboard receives and displays real-time data from the SignalR Core hubs (/hubs/incidents and /hubs/tracking, per-incident groups incident\_{id}) correctly, quickly and reliably. Events in scope: new incidents pushed into the queue, incident status changes, vehicle GPS updates sent every 4 seconds by the web client and every 15 seconds by the mobile app, soft lock / unlock notifications between Operators, rescue team Accept/Reject responses, and escalation broadcasts. Performance targets: GPS latency through SignalR \< 1000 ms, dashboard synchronization within 1–3 seconds, and at least 200 concurrent WebSocket connections.

Technique:

* Multi-client Event Verification: Running several Operator browsers together with the mobile Staff/Citizen apps (or simulated clients) and checking that one action is reflected on all subscribed screens, in the correct order and exactly once.  
* Latency Measurement: Comparing the server send timestamp with the time each update is rendered on the dashboard over at least 500 GPS messages, and reporting average, p95 and maximum latency.  
* Connection Resilience Testing: Cutting the network with browser DevTools (Offline / slow 3G), switching Wi-Fi, putting the laptop to sleep and restarting the backend container mid-session, then checking automatic reconnection with back-off, a visible connection-status indicator, and re-synchronization of the queue and vehicle positions through REST after reconnecting.  
* Hub Security Testing: Connecting without a token, with an expired JWT and with a non-Operator role; verifying that the connection is refused and that a client cannot join an incident\_{id} group it is not authorized for. Confirming the connection uses WSS only.  
* Load & Soak Testing: Opening 200 concurrent hub connections with simulated vehicles sending GPS every 3 seconds (e.g. k6 or a custom SignalR client script) and running a 30-minute soak session while monitoring dropped connections, memory growth and UI frame rate on the dashboard.

Completion Criteria:

*  p95 GPS update latency \< 1,000 ms (server receipt to client delivery) under normal load.  
* Incident and status changes appear on every subscribed dashboard within 3 seconds.  
* After a connection loss the dashboard reconnects automatically within 5 seconds of network recovery and shows the correct queue and vehicle positions with no lost or duplicated events.  
*  200 concurrent connections are sustained for 30 minutes with no unexpected disconnections and no noticeable UI freeze.  
*  Unauthenticated or unauthorized hub connections are rejected in 100% of test cases.

#### **2.1.9. Cross-browser & Responsive Compatibility Testing (Web)**

Objective: Ensure the dashboard works and looks consistent on the target browsers (Google Chrome, Mozilla Firefox, Apple Safari and Microsoft Edge, latest two stable versions) and across three screen breakpoints: \> 1024 px (desktop layout with 65% map / 35% queue), 600–1024 px (tablet layout with the queue in a Bottom Sheet) and \< 600 px (minimum supported view). Browser-specific features that must be checked: WebGL map rendering, WebSocket transport (and SignalR fallback to Server-Sent Events / Long Polling when WebSockets are blocked), Web Push and Notification API permissions, audio alarm playback under each browser's autoplay policy, localStorage persistence, and drag-and-drop on mouse and touch screens.

Technique:

* Compatibility Matrix Testing: Running the same set of critical dashboard test cases on every browser × operating system pair (Windows 10/11: Chrome, Edge, Firefox; macOS: Safari, Chrome) and recording Pass/Fail per cell.  
* Automated Multi-engine Execution: Running the automated UI scripts on the Chromium, Firefox and WebKit engines, with manual confirmation on real Safari for Web Push and audio behavior.  
* Responsive Layout Inspection: Checking the layout at 1920×1080, 1366×768, 1024×768, 768×1024 and 390×844 viewports with browser DevTools and comparing screenshots with the Figma designs.  
* Front-end Performance Audit: Measuring First Contentful Paint and Live Map load time with Lighthouse / DevTools Performance on each browser using a dataset of 100 vehicles and 50 incidents.

Completion Criteria:

* All Critical and High priority dashboard test cases pass on all four target browsers; any remaining Minor cosmetic difference is documented.  
* No overlapping, clipped or hidden primary controls (queue, verify/override, dispatch buttons) at any of the three breakpoints.  
* Real-time updates, alarm sound and browser notifications work on every target browser, including when SignalR falls back from WebSockets.  
* First Contentful Paint ≤ 1.5 seconds and Live Map load with 100 vehicles \+ 50 incidents \< 2.0 seconds on the reference workstation in every target browser.

#### **2.1.10. Backend REST API & Integration Testing**

Objective: Verify contract fidelity, transaction isolation, error-handling semantics, and seamless integration between the .NET 9 Clean Architecture Web API, Neon Serverless PostgreSQL (with PostGIS spatial extensions), Cloudinary media CDN, and the asynchronous AI processing pipeline.

Technique:

* API Contract Testing: Validating request/response DTO schemas against Swagger/OpenAPI 3.0 specifications using Postman runner collections.  
* Transactional Integrity Verification: Ensuring atomic database rollbacks (Unit of Work pattern) upon unexpected runtime exceptions during complex multi-table mutations (e.g., incident creation with media records and audit history).  
* Multipart Ingestion Testing: Verifying concurrent multipart/form-data upload streams containing GPS coordinates, reporter metadata, and high-resolution JPEG/PNG images or MP4 videos routed to Cloudinary.  
* Channel Queue Backpressure Verification: Validating that incoming incidents are reliably written to IAiAnalysisQueue (in-memory bounded channel) without dropping items under load.

Completion Criteria:

* 100% of REST API endpoints return documented HTTP status codes (200, 201, 400, 401, 403, 404, 409, 500).  
* Zero orphan records in PostgreSQL tables following simulated failure midway through incident submission.  
* All image and video uploads to Cloudinary succeed and store immutable secure HTTPS URLs in the database.

#### **2.1.11. Performance Testing (SLA & Latency Benchmarks)**

Objective: Benchmark server-side processing latency, database query execution times, and throughput (Requests Per Second \- RPS) under steady-state baseline and peak operating loads. Ensure the system strictly fulfills the High-Tech Park emergency operational SLAs (SOS Submission Latency \< 3.0 seconds, \< 300 ms for spatial queries, and sub-second WebSocket telemetry). 

Technique:

* Scripted Load Testing via k6: Simulating stepped virtual users (20 VUs baseline, 100 VUs regular, 200 VUs peak load) over 5-minute sustained durations.  
* Percentile Profiling: Measuring average, median, p90, p95 and p99 latency per endpoint and per load step for the Operator read endpoints (GET /api/incidents, GET /api/incidents/queue, GET /api/stations) and for POST /api/incidents/sos.  
* Database Connection Pool Profiling: Monitoring PostgreSQL serverless connection pool usage, active thread pool workers, and query latency via Neon console and pgAdmin.

Completion Criteria:

* ≥ 95% of standard read REST API requests complete within 300 ms. Measured: at 200 virtual users the p95 was 18.3 ms for GET /api/incidents, 41.3 ms for GET /api/incidents/queue and 11.2 ms for GET /api/stations (Table 7, R1).  
* Incident ingestion (POST /api/incidents/sos) p95 response time is \< 1,500 ms. Measured at 2 SOS per second for 5 minutes: p95 41.8 ms (Table 7, R2).  
* Total HTTP 5xx error rate remains \< 0.5% during sustained peak load. Measured: 0 failed requests out of 104,566 (Table 7, R1).

#### **2.1.12. Stress & Concurrency Testing (Spike Load & Queue Saturation)**

Objective: Identify architectural breaking points, verify system resilience against sudden surge traffic (e.g., major industrial disaster or park-wide chemical leak), and confirm graceful degradation under extreme resource contention.

Technique:

* Extreme Concurrency Spike via k6: ramping from 0 to 500 virtual users in 10 seconds and holding for 20 seconds against POST /api/incidents/sos, with each virtual user sending from its own client IP through the forwarded-for header, while an Operator client refreshes the incident list every second; a separate run from a single IP verifies that the rate limit returns HTTP 429\.  
* Queue Saturation & Memory Profiling: sending 800 SOS reports with photos from 100 virtual users while a simulated AI service takes 2 seconds per image, so that the AI queue (capacity 500\) overflows; verifying that every report is saved and analysed in FIFO order and that memory stays stable.  
* Chaos & Fault Injection: Stopping the primary AI microservice during peak load to verify that the background worker falls back to the OpenRouter cloud API (Polly retry and circuit breaker on the fallback client) and then to Level 0, without losing reports.

Completion Criteria:

* Zero unhandled application crashes or fatal process terminations. Measured: none in the final runs. An earlier run exposed an out-of-memory crash in the Operator queue endpoint, which was fixed by limiting the queue response to 200 items (Section II.4).  
* When the primary AI service is unavailable, the background worker falls back to the cloud VLM after the connection error or the 120-second timeout, and to Level 0 if the fallback also fails, without dropping any SOS report.  
* Requests above the rate limits receive HTTP 429\. Measured: a single IP sending 10 SOS received 5 × HTTP 200 and 5 × HTTP 429 (Table 7, R3).  
* Accepted SOS reports are never lost even when the AI queue is full. Measured: 6,929 of 6,929 accepted spike reports and 800 of 800 queue-saturation reports were stored. The AI queue reached 767 items and drained to zero (Table 7, R4–R5).  
* API latency returns to normal within 30 seconds after the load stops. Measured: Operator list p95 376 ms during the spike, 19.9 ms in the first 30 s after it, and 12.7 ms afterwards (Table 7, R4).

#### **2.1.13. Network Latency & End-to-End Real-Time Synchronization Testing (1–3s SLA)**

Objective: Verify that emergency SOS notifications and vehicle GPS location streams synchronize across distributed clients within the mandatory 1–3 seconds window over WebSocket (WSS/SignalR).

Technique:

* Automated High-Frequency SignalR Benchmarking: a Node.js client built on @microsoft/signalr opens 50 sender connections that each send one GPS update every 3 seconds and 200 Operator connections that receive them, for 30 minutes, and records the send and receive time of every message.  
* Network Degradation Profiling via Chrome DevTools: Emulating Fast 3G (1.6 Mbps down, 750 kbps up, 150 ms RTT), Slow 4G (4 Mbps down, 3 Mbps up, 80 ms RTT), and simulated 2%–5% packet loss on receiver clients.  
* Triangulated Timestamp Logging: Recording exact millisecond timestamps: T\_emit (Rescue vehicle transmits coordinate) \-\> T\_hub (SignalR Hub ingests) \-\> T\_received (Dispatcher Web Map renders pin).

Completion Criteria:

* End-to-End Real-Time Latency: Delta\_T \= T\_received \- T\_emit \<= 3,000 ms across 100% of successful transmissions(Target SLA: 1,000 ms – 2,500 ms). Measured on a local network: p95 21.8 ms, maximum 121.6 ms, 0 of 5,984,600 deliveries above 1,000 ms (Table 7, R7); mobile network latency is not included.  
* SignalR connection automatically re-establishes (withAutomaticReconnect) within 5 seconds upon temporary connection interruption without requiring page reload.  
* Zero out-of-order coordinate rendering or duplicate markers on the Dispatcher live map.

#### **2.1.14. Security, Access Control (RBAC) & Data Privacy Testing (PII & Decree 13/2023/ND-CP)**

Objective: Ensure strict enforcement of Role-Based Access Control (RBAC), verify cryptographic transport security, and protect sensitive Personally Identifiable Information (PII) and emergency medical data in compliance with Vietnam legal standards.

Technique:

* RBAC Penetration Simulation: Generating forged and legitimate JWT tokens for Citizen and RescueStaff roles, attempting horizontal and vertical privilege escalation against restricted endpoints (PUT /api/incidents/{id}/verify, POST /api/users, /api/stations).  
* Transport Cryptography Inspection: Validating TLS 1.3 / HTTPS encryption, WSS enforcement, and password hashing strength using BCrypt (work factor 11).  
* PII Masking & Privacy Audit (Decree 13/2023/ND-CP): Verifying that citizen phone numbers are masked (090\*\*\*567), National IDs (CCCD) are concealed from non-admin roles, and medical profiles (blood type, allergies) remain locked (HTTP 403\) outside of active emergency dispatch missions.  
* Token Invalidation & Session Revocation: Verifying that password changes or explicit logout immediately revokes the active Refresh Token and rejects subsequent access (HTTP 401 Unauthorized).

Completion Criteria:

* 100% of unauthorized endpoint invocations return HTTP 401 Unauthorized or HTTP 403 Forbidden with localized error messages.  
* Zero cleartext passwords or unhashed secrets stored in the database or transmitted across network interfaces.  
* Citizen PII is securely masked in public queues, fully satisfying Vietnam Decree 13/2023/ND-CP compliance.

#### **2.1.15. Bilingual & Localization Verification (vi / en)**

Objective: Confirm that backend response messages and validation errors adapt seamlessly to the user's selected language (vi vs. en).

Technique:

* Sending requests with varying Accept-Language headers (vi, en, vi-VN, en-US), query parameters (?culture=en), and default headers.

Completion Criteria:

* When Accept-Language: en is present, 100% of ApiResponseDto.Message and Errors display grammatically accurate English text.  
* Default behavior falls back reliably to Vietnamese (vi).

### **2.2 Test Levels** {#2.2-test-levels}

| Type of Tests |  | Test Level |  |  |  |
| :---: | :---- | :---: | :---: | :---: | :---: |
|  |  | Unit Test | Integration Test | System Test | Acceptance Test |
| 1 | Functional Testing (Citizen & Responder Mobile Workflows) | X | X | X | X |
| 2 | UI/UX & Responsive Testing (Mobile Breakpoints & Safe Areas) |  | X | X |  |
| 3 | Usability & Accessibility Testing (SOS Ergonomics, Screen Readers) |  |  | X | X |
| 4 | Network Disconnection & Recovery Testing  |  | X | X |  |
| 5 | Mobile Device Security & Permission Testing (Location, Camera, Push) |  | X | X |  |
| 6 | Mobile Performance & Battery Testing (Memory, Frame Rate, Polling) | X | X | X |  |
| 7 | Command Center Web Dashboard Functional UI Testing |  | X | X | X |
| 8 | Real-Time WebSocket Testing (SignalR Core /hubs/incidents, /hubs/tracking) |  | X | X | X |
| 9 | Cross-browser & Responsive Compatibility Testing (Web Dashboard) |  | X | X |  |
| 10 | Rescue Staff Mission Workflow & Back-office Admin Management |  | X | X | X |
| 11 | REST API Contract & Data Schema Validation (.NET 9 Web API) | X | X | X |  |
| 12 | Performance Testing & Latency Benchmarks (k6 / SignalR p95) |  | X | X |  |
| 13 | Stress, Concurrency & Queue Saturation (Spike Load 100–500 CCU) |  | X | X |  |
| 14 | Network Latency & 1–3s Real-Time Sync SLA (WSS Telemetry) |  | X | X |  |
| 15 | Security, Access Control (RBAC) & Token Lifecycle | X | X | X |  |
| 16 | Data Privacy & PII Masking (Decree 13/2023/ND-CP Compliance) |  | X | X | X |
| 17 | AI Vision-Language Inference Pipeline & Circuit Breaker Failover | X | X | X |  |
| 18 | Bilingual Response Localization Verification (vi / en) | X | X | X | X |

Table 1 \- Test Levels

Description of Test Levels

1\. Unit Testing: Verifies the correctness of individual functions, methods, logical expressions, and domain entities in isolation:

 Mobile Client: location.service.ts, mapbox.service.ts, asyncStorage.ts, and Zustand stores (useLocationStore, useAppStore).

 Backend: Domain entity validation, enum parsing, utility helpers (LocalizationCatalog), and repository mocks using xUnit.net and Moq.

2\. Integration Testing: Verifies interactions between subsystem modules, third-party infrastructure, and network protocols:

 Mobile Integration: Device hardware interfaces (GPS via expo-location, Camera via expo-image-picker, offline storage via AsyncStorage).

 API & Service Integration: RESTful API controllers with Neon Serverless PostgreSQL (PostGIS geofencing queries), Cloudinary CDN multipart upload pipeline, and SignalR Core WebSocket hubs (/hubs/tracking, /hubs/incidents).

 AI Microservice Integration: Communication between the backend channel worker and the FastAPI TriageVL-3B service (Kaggle Tesla T4 behind an ngrok tunnel), with fallback to the OpenRouter cloud API, whose calls are guarded by a Polly resilience pipeline.

3\. System Testing: Tests the complete end-to-end emergency response lifecycle in an integrated staging environment:

 Incident lifecycle from citizen 1-tap SOS trigger \-\> Cloudinary image upload \-\> AI triage \-\> Operator CAD verification \-\> Dispatch recommendation \-\> Field responder navigation \-\> Closure report submission.

Non-functional system validation: k6 load testing at 20, 100 and 200 virtual users, a k6 spike to 500 virtual users, AI queue saturation, SignalR GPS synchronisation with 200 connections for 30 minutes, and a 1-hour endurance run (results in Section II.4, Table 7).

4\. Acceptance Testing (UAT): Evaluates usability, operational ergonomics, regulatory compliance (Decree 13/2023/ND-CP), and business readiness under real-world High-Tech Park simulated disaster drills involving all system actor personas.

### **2.3 Supporting Tools** {#2.3-supporting-tools}

The following tools support API, Rescue Staff Mobile, and Admin Back-office testing. Tool versions, application builds, device configurations, and required permissions are documented for each test environment. 

| Purpose | Tool | Vendor/In-house | Version |
| ----- | ----- | ----- | ----- |
| REST API contract, negative-path and RBAC checks for rescue units, stations and media upload | Postman (collections, environments and response assertions) | Postman | v11.20.0 (x64) |
| Rescue Staff mobile UI automation: mission alert, acceptance, status stepper and report form where implemented | Appium with an Android UiAutomator2 or iOS XCUITest driver; use a compatible test build | Appium open-source project | Appium v2.11.4 (UiAutomator2 Driver v3.7.5, Node.js v20.18.0)  |
| Android device/emulator setup, permissions, lifecycle and application logs | Android Studio, Android Emulator, ADB / Logcat | Google / Android tooling | Android Studio Ladybug (2024.2.1), Android SDK Platform 34 (API Level 34), ADB v35.0.2  |
| iOS simulator/device setup and diagnostic logs for platform-specific alert tests | Xcode / iOS Simulator (macOS test host) | Apple | Xcode v16.0 (Build 16A242d), iOS Simulator Runtime 17.5  |
| Admin Back-office route authorization, UI inspection and network assertions | Google Chrome DevTools and browser screenshots | Google | Google Chrome v131.0.6778.86 (Official Build, 64-bit), Vitest v5.1.0  |
| Server-side load, throughput and latency SLA benchmarking (p95 profiling) | Grafana k6 (Scripted Virtual Users Load Testing CLI) | Grafana Labs | k6 v0.54.0 (Windows/amd64) |

Table 2 \- Supporting Tools

## **3\. Test Plan** {#3.-test-plan}

### **3.1 Human Resources** {#3.1-human-resources}

| Worker/Doer  | Role | Specific Responsibilities/Comments |
| :---- | :---- | :---- |
| Lê Quốc Huy | AI Tester | \- Manage overall software testing lifecycle, test plan, milestones, and final test report consolidation. \- Design and execute test cases for Core AI Module (TriageVL-3B and OpenRouter fallback): emergency hazard classification (\#Fire,  \#Traffic\_Accident, \#Traffic\_Jam), 3-tier severity scoring (Level 1–3), and media validation / edge cases (blur, low-light, file size/format limits). \- Consolidate global defect metrics and complete the Test Statistics summary sheet. |
| Hồ Minh Nghĩa | Mobile Client Tester | \- Design and execute test cases for Citizen / Worker Mobile Client: One-touch SOS trigger (GPS coordinate auto-acquisition, camera launch), real-time rescue tracking with live ETA countdown. \- Validate connection-error handling, manual retry, and real-time reconnection. Persistent offline queue synchronization is not included in the current implementation.  \- Provide mobile device test environment specifications for Android and iOS platforms. |
| Phạm Trung Tín | Web CAD & Dispatch Tester | \- Design and execute test cases for Command Center Web Dashboard: real-time CAD Live Map rendering via SignalR/WebSocket, prioritized incident queue with AI-assisted severity tags. \- Validate dispatch workflows: nearest-available rescue unit recommendation, drag-and-drop / 1-click dispatch, multi-vehicle dispatching, and operator human-in-the-loop verification / override. \- Verify incident closure workflows and read-only audit trails. |
| Võ Hải Hào | Rescue Mobile & Admin Tester | \- Design and execute test cases for Rescue Staff Mobile Client: high-priority audible siren alerts upon dispatch, real-time mission status transitions (Accepted → En Route → On Scene → Completed), turn-by-turn routing, and digital closure submission with photo evidence. \- Test System Admin Back-office: asset & station directory management, RBAC permission enforcement, and automated escalation rules (triggering alert when incident unhandled for 3–5 minutes). \- Document testing supporting tools (Postman, mobile test suites) and contribute to test level mappings. |
| Nguyễn Minh Tấn | Integration, API & Non-Functional Tester | \- Design and execute test cases for Backend REST APIs & WebSocket (SignalR): verify strict 1–3s real-time synchronization SLA between server, dashboard, and mobile devices. \- Validate non-functional requirements: RBAC security, transport layer encryption (HTTPS/WSS), PII data masking (phone numbers, personal info), and multi-user concurrency under stress (100–500 CCU). \- Maintain traceability matrix linking Use Cases / User Stories to Test Case IDs across all modules. |

Table 3 \- Human Resources

### 

### **3.2 Test Environment** {#3.2-test-environment}

| Purpose | Tool / Hardware | Provider | Version / Configuration |
| :---- | :---- | :---- | :---- |
| Planned iOS Device — Not Executed  | iPhone 12 Pro Max (6.7-inch OLED, 1284 × 2778 px, A14 Bionic, 6 GB RAM) | Apple | iOS 17.5 |
| Physical Testing Device (Standard-Screen Android) | Samsung Galaxy A50 (6.4-inch AMOLED, 1080 × 2340 px, Exynos 9610, 4 GB RAM) | Samsung | Android 11 (One UI 3.1) |
| Planned iOS Device — Not Executed  | iPhone 11 (6.1-inch LCD, 828 × 1792 px, A13 Bionic, 4 GB RAM) | Apple | iOS 16.6 / 17.2 |
| Mobile Network and Field Offline Testing | 4G/5G SIM Card and Mobile Data Infrastructure | Viettel | 4G / 5G LTE |
| Mobile Application Runtime and Framework | Expo Go / Expo SDK (React Native 0.86) | Expo | v57.0.x |
| Planned iOS Distribution — Not Executed  | TestFlight | Apple | v3.5+ |
| Android Application Installation and Debugging | Standalone APK / Android Debug Bridge (ADB) | Google | v34.0+ |
| Digital Mapping and Coordinate Geocoding | Mapbox GL JS (web) and Leaflet 1.9.4 in a WebView (mobile) on Google Maps / Esri ArcGIS raster tiles; Mapbox Geocoding, Search Box, Directions and Static Images APIs; Nominatim fallback | Mapbox, Google, Esri, OpenStreetMap | Mapbox Geocoding API v5 |
| Road Routing | OSRM (/route, /table) | Public OSRM server or self-hosted Docker (Vietnam map) | osrm-backend (Docker), MLD algorithm |
| Cloud Storage and Media Upload Testing | Cloudinary Media API | Cloudinary | v2.0 |
| Emergency Push Notification Service | Firebase Cloud Messaging (FCM) | Google | HTTP v1 |
| Backend API Host Server | ASP.NET Core 9.0 Web API (Clean Architecture) | Localhost / Staging Docker | Kestrel HTTP/1.1 & HTTP/2 (Port 5000 / 7132\) |
| Relational Database Server | Managed PostgreSQL 16 with PostGIS extension | Neon Cloud (AWS us-east-2) | Serverless connection pooler (SSL Mode=Require) |
| AI Inference Service (deployed) | FastAPI microservice \+ TriageVL-3B (Qwen2.5-VL-3B \+ LoRA, NF4, 512 px) | Kaggle Notebook, NVIDIA Tesla T4 16 GB, public URL via ngrok | Transformers 5.19.0, PEFT 0.21.2, bitsandbytes 0.50.2 (ai-service/requirements.txt); 5.3 GB peak VRAM, 17.1 s mean per image |
| AI Training & Benchmark Server | Fine-tuning and evaluation of TriageVL-3B, 3 CNNs and 3 zero-shot VLMs | Vast.ai, one NVIDIA RTX 5090 32 GB (rented) | Python 3.12.15, PyTorch 2.14.1 \+ CUDA 13.0, Transformers 5.5.0, Unsloth 2026.10.9 |
| Developer Laptop GPU (functional check only) | Same FastAPI service at 384 px | NVIDIA RTX 3050 Ti 4 GB laptop | 26.7 s mean per image; 79.0% Acc7 on 300 test images; 5.7 GB reserved memory, using shared system memory |
| Cloud AI Failover Fallback | Qwen3-VL-32B-Instruct via OpenRouter | OpenRouter Cloud API | Resilient Polly Circuit Breaker Integration |

Table 4 \- Test Environment

### 

### 

### 

### 

### 

### 

### **3.3 Test Milestones** {#3.3-test-milestones}

| Milestone Task | Start Date | End Date |
| ----- | :---: | :---: |
| Test Planning & Strategy Definition (Establish test scope, test environment, resource allocation, and overall test strategy) | 01/10/2026 | 07/10/2026 |
| Test Design & Test Case Specification (Design detailed test cases for AI classification, Worker SOS App, CAD Dashboard, Rescue Staff App, and API integration) | 08/10/2026 | 18/10/2026 |
| Test Execution \- Iteration 1: Backend Core & AI Analysis (Post-Package 1 Release) (Execute unit and API functional tests on Core SOS endpoints, Qwen-VL hazard scoring, and station/fleet registry following Package 1 release on 18/10) | 19/10/2026 | 22/10/2026 |
| Test Execution \- Iteration 2: Dispatcher Web Portal & Live Map (Post-Package 2 Release) (Execute functional tests on incident triage queue, concurrency locks, AI override workflows, and Mapbox live vehicle tracking following Package 2 release on 22/10) | 23/10/2026 | 25/10/2026 |
| Test Execution \- Iteration 3: Mobile Client & Full System E2E Integration (Post-Package 3 Release) (Perform end-to-end operational verification across Citizen SOS trigger, FCM push siren alerts, Rescue Staff 4-step mission stepper, and live GPS streaming following Package 3 release on 26/10) | 26/10/2026 | 27/10/2026 |
| Non-Functional, Stress & Load Testing (Conduct multi-user stress testing under 100–500 CCU, WebSocket latency benchmarks (≤ 2 s), and OWASP-aligned API security verification (20 test cases covering RBAC, JWT/OTP expiry, rate limiting, CORS, HTTPS/WSS, and PII masking)) | 27/10/2026 | 28/10/2026 |
| Test Report Consolidation & Quality Sign-Off (Aggregate final execution metrics, calculate pass/fail statistics across all modules, compile Report 5, and secure formal QA sign-off) | 28/10/2026 | 28/10/2026 |

Table 5 \- Test Milestones

## 

## 

## 

## 

## 

## **4\. Test Cases & Test Reports** {#4.-test-cases-&-test-reports}

| Testing Level | File Name  |
| :---: | :---: |
| System Test | [FA26SE242\_Test Report](https://docs.google.com/spreadsheets/d/1-loRVRSMSm3iCkEKtxWYhJJ9rPBc2QSlQfEC1Q0eOgU/edit?usp=sharing) |

Table 6 \- Test Cases & Test Reports

| ID | Test case | Load | Result | Target | Status |
| :---: | ----- | ----- | ----- | ----- | ----- |
| R1 | TC\_F5\_PERF\_01 Operator read latency | 20, 100 and 200 virtual users, 5 minutes each, 3 endpoints | 104,566 requests, 0 failed. p95 at 200 users: incidents 18.3 ms, queue 41.3 ms, stations 11.2 ms | p95 \< 300 ms, errors \< 0.5% | Passed |
| R2 | TC\_F5\_PERF\_02 SOS creation latency | 2 SOS per second for 5 minutes, half with a photo | 601 SOS, 0 failed. p95 41.8 ms, maximum 62.6 ms | p95 \< 1,500 ms | Passed |
| R3 | Rate limit (single IP) | 10 SOS in a row from one IP | 5 × HTTP 200, 5 × HTTP 429 | HTTP 429 above 5 per minute | Passed |
| R4 | Spike | 0 to 500 virtual users in 10 s, held 20 s | 6,929 SOS accepted and stored, 1 failed request (0.01%). SOS p95 2.09 s. Operator list p95: 376 ms during, 19.9 ms 0–30 s after, 12.7 ms 30–60 s after | No lost report; normal within 30 s | Passed |
| R5 | TC\_F5\_PERF\_04 AI queue saturation | 800 SOS with photos from 100 virtual users, simulated AI 2 s per image | 800 of 800 stored, 0 failed. Queue peaked at 767 items (capacity 500\) and drained in about 8.5 minutes. SOS median 323 ms, p95 4.51 s | p95 \< 1,500 ms | Failed: CPU limit reached |
| R6 | TC\_F5\_PERF\_06 Endurance | 50 virtual users and 1 SOS every 10 s for 60 minutes, 9,560 incidents awaiting review | 118,232 requests, 0 failed. p95 56.5 ms. No restart. Memory 344 MB (first 10 min) to 482 MB (last 10 min), peak 547 MB | Stable; memory \< 350 MB | Stable; memory target failed |
| R7 | SignalR GPS synchronisation | 50 senders every 3 s, 200 receivers, 30 minutes | 5,984,600 deliveries, 0 lost, duplicated or out of order. p95 21.8 ms, maximum 121.6 ms. 0 disconnections | p95 \< 1,000 ms; 200 connections × 30 min | Passed |
| R8 | SignalR reconnection | API container restarted with 50 open connections | 50 of 50 reconnected 1.04–1.08 s after the API was ready (API down 3.4 s) | ≤ 5 s | Passed |
| R9 | TC\_F5\_PERF\_03 AI inference (Kaggle T4) | 3 warm-up and 120 sequential requests, 512 px, real TriageVL-3B | 120 of 120 succeeded. Mean 17.1 s, median 16.4 s, p95 21.7 s, maximum 38.6 s. Peak VRAM 5.3 GB | ≤ 15 s pure / ≤ 30 s p95 E2E | Missed 15 s / Passed 30 s E2E. |

Table 7 \- Measured Non-Functional Results

The load tests found two defects, both fixed before the runs in Table 7\. First, the Operator queue endpoint returned every unverified incident with its media and raw AI output. At 200 users its p95 was 1.15 s, and with 6,574 waiting incidents the API ran out of memory and stopped. The endpoint now returns the 200 highest-priority items and reports the total in the X-Total-Count header. Second, when the AI queue was full an SOS request waited for free capacity, with a p95 of 68 s; jobs above the capacity now go to an in-memory overflow list in FIFO order, and the request returns immediately. Three targets remain unmet. AI inference on the Tesla T4 takes 17.1 s on average and 21.7 s at p95, above the 15 s pure-inference target (30 s p95 end-to-end SLA to Operator Queue); most of the time is spent in the model itself (\~10.9 s pure on-GPU), plus \~6 s of HTTP/ngrok tunnel overhead. Under the saturation burst the SOS p95 is 4.51 s, because 100 users sending without pause keep the 2 vCPU limit busy. During the 60-minute run, memory grew to about 480 MB, above the 350 MB target, without errors or restarts.

| Layer / Test Framework | Functions | Documented UTCIDs | Passed | Failed | Untested | Automated Tests Executed | Pass Rate |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
|  Backend (.NET 9 / xUnit) |  26 |  253 |  251 |  0 |  2 |  1,193 (1,191 passed, 2 skipped) |  99.2% |
|  Frontend Web (React / Vitest) |  43 |  553 |  553 |  0 |  0 |  1,024 (61 test files) |  100.0% |
|  Mobile App (React Native / Vitest) |  12 |  90 |  90 |  0 |  0 |  90 (12 test files) |  100.0% |
|  Total |  81 |  896 |  894 |  0 |  2 |  2,307 (2,305 passed, 2 skipped) |  99.8% |

Table 8 – Unit Test Summary

| Module | Total TCs | Passed | Failed (Open) | Pending | N/A | Pass Rate (of Executed) |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Feature 1: Citizen SOS & Hazard Reporting | 65 | 49 | 2 | 3 | 11 | 96.1% |
| Feature 2: Auth, User Account & Medical Profile | 26 | 23 | 3 | 0 | 0 | 88.5% |
| Feature 3: Command Center Web & Real-time Dispatch | 102 | 90 | 10 | 2 | 0 | 90.0% |
| Feature 4: Rescue Staff App & Back-office Admin | 65 | 60 | 3 | 2 | 0 | 95.2% |
| Feature 5: API, Real-Time WebSocket, Security & NFR | 71 | 56 | 8 | 6 | 1 | 87.5% |
| Feature 6: AI Hazard Classification & Severity Scoring | 22 | 19 | 0 | 3 | 0 | 100.0% |
| Total | 351 | 297 | 26 | 16 | 12 | 92.0% (297 / 323\) |

Table 9 – Functional, Integration & System Test Summary by Module

| Severity | Total Logged | Closed / Fixed | Open | Representative Open Items |
| ----- | ----- | ----- | ----- | ----- |
| Critical / Blocker | 0 | 0 | 0 | None (core SOS, AI fallback, dispatch & closure flows pass) |
| Major | 8 | 4 | 4 | TC\_F5\_SEC\_03 (HSTS header on Render), TC\_F5\_SEC\_17 (CCCD field masking), TC\_F5\_SYS\_07 (duplicate ClosedAt in fresh migration), TC\_F5\_PERF\_03 (17.1 s T4 tunnel vs 15 s target) |
| Medium | 24 | 10 | 14 | Web/Staff UI sync & edge cases (TC\_F4\_O05, TC\_F4\_O06, TC\_WEB\_TRK\_006, TC\_AUTH\_013, TC\_QUE\_005, TC\_QUE\_009, TC\_DSP\_006, TC\_F5\_API\_03, TC\_F5\_WS\_06) |
| Minor | 12 | 4 | 8 | Validation/localization & toast wording (TC\_F5\_API\_04, TC\_F5\_LOC\_05, TC\_LNG\_001/002, TC\_AUTO\_002/003, TC\_OPC\_004) |
| Total | 44 | 18 | 26 | Includes 2 load-test defects fixed prior to Table 7 runs; full logs attached in Appendix (Report5\_Test Report.xlsx and Report5\_Unit\_Test\_FA26SE242\_v1.1.xlsx). |

Table 10 – Defect Summary by Severity

OWASP-Aligned Security Verification Results: Twenty security test cases (TC\_F5\_SEC\_01 to TC\_F5\_SEC\_20 in Feature 5\) were executed against the deployed API covering key OWASP API Security Top 10 controls: role-based access control (TC\_F5\_SEC\_01, 02, 14, 19, 20), object-level authorization (TC\_F5\_SEC\_16), authentication and token/OTP lifecycle (TC\_F5\_SEC\_06, 07, 08, 12), rate limiting and spam blocking (TC\_F5\_SEC\_09, 10, 11), CORS and transport security (TC\_F5\_SEC\_03, 13), and Decree 13/2023/ND-CP PII protection (TC\_F5\_SEC\_04, 05, 17). Eighteen of 20 cases passed (90.0%). Two open findings were recorded for post-capstone remediation: (1) TC\_F5\_SEC\_03 — Render redirects HTTP to HTTPS (301) and WSS works, but the Strict-Transport-Security (HSTS) response header is not yet configured; and (2) TC\_F5\_SEC\_17 — UserResponseDto currently exposes CitizenIdNumber (CCCD) to non-Admin roles rather than masking or restricting it to Administrators. Automated DAST scanning (e.g., OWASP ZAP) was not executed and remains recommended prior to production rollout.

## **5\. AI Model Evaluation & Empirical Study** {#5.-ai-model-evaluation-&-empirical-study}

To rigorously validate the research objectives of the project, this section presents the experimental design, dataset construction, quantitative benchmark results, independent human relabelling study, runtime efficiency measurements, and operational discussion for our distilled severity triage model, TriageVL-3B (fine-tuned from Qwen2.5-VL-3B-Instruct via 4-bit NF4 QLoRA). The student is trained on the teachers' generated labels, a sequence-level form of knowledge distillation \[6\], \[35\]. All evaluations were performed on a leak-free held-out test set of 2,611 incident photographs.

### **5.1 Experimental Design & Evaluation Metrics** {#5.1-experimental-design-&-evaluation-metrics}

Given a citizen-submitted scene photograph and a fixed system instruction, the model outputs a schema-constrained JSON record containing five fields: incident\_type ({fire, accident, none}), severity\_level ({0, 1, 2, 3}), traffic\_jam ({true, false}), hazard tags, and a short natural-language rationale, subject to the consistency invariant (none \<=\> severity\_level \= 0). For evaluation, type and severity are combined into seven mutually exclusive triage classes: F-L1, F-L2, F-L3 (fire/explosion), A-L1, A-L2, A-L3 (traffic accident), and None (non-emergency / controlled flame / normal or congested road without crash). Thus, the system's Level 0–3 severity scale maps directly onto this 7-class taxonomy—Fire & Explosion × {Level 1, 2, 3} (3 classes) \+ Traffic Accident × {Level 1, 2, 3} (3 classes) \+ Level 0 / None (1 class)—while traffic\_jam is stored and evaluated as an independent boolean congestion flag rather than a severity level. Outputs that fail JSON parsing or violate the type-level invariant are scored as errors.

Baselines & Execution Setup: We compare TriageVL-3B against eight baselines evaluated on the identical 2,611 test images (NVIDIA RTX 5090 32 GB on Vast.ai, PyTorch 2.14, Transformers 5.5, Unsloth 2026.10.9, 512 px input, greedy decoding, max 200 new tokens):

Supervised CNN Baselines (3 models): ResNet-50 \[9\] (23.5M), EfficientNet-B0 \[10\] (4.0M), and YOLO11n-cls \[11\] (1.5M), each extended with a 7-class severity head plus a binary traffic-jam head and trained image-for-image on the exact same 15,000 balanced training images and augmentation draws (2 epochs head-only \+ full AdamW fine-tuning with early stopping on validation macro-F1; best epochs 5, 8, and 6).

Rubric-Prompted Baselines (2 models): Qwen3-VL-32B and Qwen3-VL-8B are also run with the fire and accident rubrics of the labelling prompts merged into their instruction and up to 300 new tokens, through the same parser.

Evaluation Metrics: We report 3-class incident recognition accuracy (Acc3), emergency recall (E-Rec), precision (E-Prec), specificity (Spec.), 7-class severity accuracy (Acc7) with 95% bootstrap confidence intervals (2,000 resamples) \[38\], macro-F1, unweighted Cohen's kappa (κ) \[12\], quadratic weighted kappa (QWK) \[13\] for ordinal severity agreement, and schema-validity rate. Following emergency field-triage safety practice, asymmetric risks are quantified via under-triage (share of true emergencies downgraded to a lower level or missed) and over-triage (share of non-L3 scenes upgraded to a higher level). Paired seven-class correctness differences are verified using exact McNemar tests \[36\], with Holm adjustment \[37\].

### **5.2 Dataset Construction & Anti-Leakage Splitting** {#5.2-dataset-construction-&-anti-leakage-splitting}

The corpus totals 25,821 images assembled from public fire benchmarks (Home-fire \[15\], CC BY-NC 4.0; Fire-VN \[16\]), the Roboflow Zihan traffic-accident dataset \[17\] (CC BY 4.0), and web-sourced accident and road-traffic scenes whose individual provenance was not recorded. A total of 21,208 fire and accident images were annotated through OpenRouter using teacher VLMs prompted with our 3-level dispatch rubric Table 28 (Report 3\) (BR-01a) \- Qwen3-VL-32B (13,240 images; 65.7% of test references), Qwen3-VL-8B (6,159; 26.1%), and Qwen2.5-VL-72B (1,809; 8.2%) \- followed by a manual class-by-class verification pass by the project team. An additional 8,415 road-traffic images (4,069 congested, 4,346 free-flowing) serve as training-only hard negatives. Near-identical frames of the same level within a near-duplicate family (dHash distance ≤ 2\) were removed, 3,802 images (17.9%), leaving the 25,821 images used for splitting.

Near-Duplicate Grouped Split & Balancing: Because web and video-frame incident corpora frequently contain near-duplicate frames of the same event, naive random splitting causes severe train-test leakage. Every image was fingerprinted with MD5, 64-bit dHash, and 64-bit pHash; images sharing an MD5 hash or differing by \<= 8 bits in either perceptual hash were grouped into connected families via union-find. Within each family, near-identical frames of the same level (dHash \<= 2\) were removed (3,802 images, 17.9%). Entire families were then assigned 70/15/15% (seed 42\) into Train (20,591), Validation (2,619), and Test (2,611). Post-split verification confirmed zero leakage: the minimum Hamming distance between any test and train/val image is 9 (dHash) and 10 (pHash). To mitigate severe class skew (e.g., 4,048 fire\_L3 vs. 330 accident\_L1), the training split was resampled to 1,500 images per class key (15,000 total) via down-sampling and five label-preserving augmentations (horizontal flip, Gaussian blur, brightness, contrast, \<= 8 deg rotation), while Validation and Test retain the natural distribution (Table 11).

| Class Key | Train (Raw) | Train (Balanced) | Validation | Test |
| :---- | ----: | ----: | ----: | ----: |
| fire\_L1 | 452 | 1,500 | 98 | 97 |
| fire\_L2 | 963 | 1,500 | 207 | 207 |
| fire\_L3 | 4,048 | 1,500 | 869 | 869 |
| fire\_rejected (None) | 1,521 | 1,500 | 330 | 325 |
| accident\_L1 | 330 | 1,500 | 70 | 70 |
| accident\_L2 | 2,092 | 1,500 | 450 | 451 |
| accident\_L3 | 1,495 | 1,500 | 321 | 319 |
| accident\_rejected (None) | 1,275 | 1,500 | 274 | 273 |
| traffic\_jam (train-only) | 4,069 | 1,500 | 0 | 0 |
| traffic\_normal (train-only) | 4,346 | 1,500 | 0 | 0 |
| Total | 20,591 | 15,000 | 2,619 | 2,611 |

Table 11 \- Dataset Distribution per Class Key (Grouped Split, Zero Near-Duplicate Leakage)

### **5.3 Model Architecture & Fine-Tuning Configuration** {#5.3-model-architecture-&-fine-tuning-configuration}

TriageVL-3B builds on Qwen2.5-VL-3B-Instruct \[1\] (native dynamic-resolution ViT encoder \[3\] with 14x14 patches and 2x2 MLP visual merger producing \<= 324 visual tokens at 512 px, coupled to a 36-layer Qwen2.5 decoder). All base weights (3.78B parameters, including the vision tower) are quantised to 4-bit NormalFloat (NF4) \[5\] and frozen. Trainable LoRA adapters \[4\] (r \= alpha \= 16\) are attached to all attention (Wq, Wk, Wv, Wo) and MLP (Wgate, Wup, Wdown) projections of the language model—totalling 29.93M trainable parameters (0.79% of total).

Supervised fine-tuning (SFT) optimises causal language-modelling cross-entropy strictly on assistant JSON tokens (tags and rationale included) \[7\] using Unsloth \[8\] FastVisionModel and TRL SFTTrainer on one RTX 5090 (32 GB), fused AdamW (lr \= 3e-5, cosine decay, 100 warm-up steps, weight decay 0.01, effective batch size 16, seed 3407). Early stopping (patience \= 3\) terminated training at epoch 7 (3.5 hours); the best checkpoint at epoch 4 achieved a validation loss of 0.3913 (Figure 1).

![][image2]

Figure 1 \- Validation Cross-Entropy Loss Curve of TriageVL-3B across Epochs 1–7

### **5.4 Quantitative Benchmark Results** {#5.4-quantitative-benchmark-results}

#### **5.4.1 Incident-Type Recognition (3-Class)**

Table 12 summarises 3-class incident recognition (Fire / Accident / None) across all nine models. TriageVL-3B achieves the highest accuracy (91.6%) and, tied with rubric-prompted Qwen3-VL-32B, the highest macro-F1 (89.9%); the rubric-prompted 32B model has the best emergency precision (94.7%) and specificity (82.3%) but misses 119 emergencies against 66 for the student. Cross-type confusion between fire and accident is virtually eliminated (5 errors out of 2,611 images; 99.7% type accuracy on true emergencies). Although zero-shot Qwen3-VL-32B misses only 16 emergencies, it raises 276 false alarms (53.0% specificity) due to severe over-prediction of non-emergencies.

| Model | Params | Acc3 (%) | Macro-F1 | E-Rec (%) | E-Prec (%) | Spec. (%) | Rationale |
| :---- | ----: | ----: | ----: | ----: | ----: | ----: | ----: |
| ResNet-50 (CNN, fine-tuned) | 23.5M | 86.2 | 83.9 | 90.7 | 91.5 | 71.7 | No |
| EfficientNet-B0 (CNN, fine-tuned) | 4.0M | 89.2 | 87.1 | 94.7 | 92.0 | 72.4 | No |
| YOLO11n-cls (CNN, fine-tuned) | 1.5M | 86.6 | 84.5 | 92.0 | 91.7 | 71.9 | No |
| Qwen2.5-VL-3B (Zero-shot) | 3.75B | 76.7 | 59.5 | 100.0 | 77.9 | 2.9 | Yes |
| Qwen2.5-VL-7B (Zero-shot) | 8.3B | 81.8 | 77.6 | 99.0 | 86.8 | 42.9 | Yes |
| Qwen3-VL-32B (Zero-shot) | 33B | 87.2 | 83.4 | 99.2 | 87.9 | 53.0 | Yes |
| Qwen3-VL-32B \+ rubric (Zero-shot) | 33B | 91.0 | 89.9 | 94.1 | 94.7 | 82.3 | Yes |
| Qwen3-VL-8B \+ rubric (Zero-shot) | 8.8B | 86.4 | 82.1 | 99.3 | 86.5 | 47.9 | Yes |
| TriageVL-3B (Ours, QLoRA) | 3.78B | 91.6 | 89.9 | 96.7 | 92.9 | 75.1 | Yes |

Table 12 \- Incident-Type Recognition (Fire / Accident / None) on 2,611 Held-Out Test Images

#### **5.4.2 Seven-Class Severity Triage & Error Analysis**

On the core seven-class severity triage task (Table 13), TriageVL-3B reaches 76.3% accuracy (95% CI \[74.7, 78.0\]), 68.6% macro-F1, unweighted Cohen's κ \= 0.706, ordinal QWK \= 0.83, and 100.0% schema-valid JSON outputs. Key statistical comparisons (exact McNemar test):

vs. Zero-Shot VLMs: With the short instruction, TriageVL-3B outperforms zero-shot Qwen3-VL-32B (our cloud fallback model, about nine times larger) by \+11.8 percentage points (620 vs. 310 discordant images, p \< 1e-23), and outperforms the untuned Qwen2.5-VL-3B backbone by \+42.8 points (33.5% \-\> 76.3%, p \< 1e-189).

Caveat on references and prompts: 65.7% of the test references were produced by Qwen3-VL-32B before manual verification, and the zero-shot baselines above receive only the student's short instruction without the rubric. The \+11.8-point margin over zero-shot Qwen3-VL-32B therefore measures mainly how well each model follows our rubric, not general visual ability. To compare fairly, Qwen3-VL-32B and Qwen3-VL-8B were also run with the fire and accident rubrics of the labelling prompts. Given the rubric, Qwen3-VL-32B gains 14.2 points and overtakes the student (78.7% vs. 76.3%, Holm-adjusted p \= 0.04), while the student keeps the higher macro-F1 (68.6 vs. 64.8); Qwen3-VL-8B, which fits a free 16 GB T4, reaches only 69.7% (p \< 1e-8). At a size that runs on the free GPU, fine-tuning therefore beats prompting, but a larger prompted model remains slightly more accurate.

Supervised CNNs: TriageVL-3B significantly beats ResNet-50 by \+4.5 points (Holm-adjusted p \< 1e-4) and YOLO11n-cls by \+6.8 points (p \< 1e-10). Its \+1.8-point lead over EfficientNet-B0 is not significant (p \= 0.06), but TriageVL-3B delivers stronger ordinal agreement (QWK 0.83 vs. 0.77), lower over-triage (18.8% vs. 24.8%) and better calibration. All p-values come from exact McNemar tests, Holm-adjusted over the eight comparisons with TriageVL-3B.

Confusion & Failure Modes: As shown in Figure 2(a), errors remain overwhelmingly ordinal within the right branch: 95.4% of all predictions lie within ±1 severity level of the reference. Critical fires (F-L3) achieve 95.1% precision and 86.4% recall (F1 \= 90.5%), whereas minor collisions (A-L1) have the lowest F1 (35.3%) because downgraded A-L2 cases (99 images) inflate A-L1 false positives. Only 2.9% of Level 3 emergencies are misclassified as None; the primary safety weakness is downgrading (17.3% overall under-triage; 22.3% on A-L3 and 10.8% on F-L3). Zero-shot Qwen3-VL-32B exhibits low under-triage (7.1%) only by over-triaging 53.5% of non-L3 scenes—a conservative bias that makes it a safe cloud fallback when the primary model is unavailable. Figure 2(b) is computed on the same 2,611 fire and accident test images. Their reference traffic-jam flag is not an independent label: it is set by a keyword rule when the teacher's tags or rationale mention a blocked lane or congestion. The road-traffic images (4,069 congested, 4,346 free-flowing) are used only for training, so congestion detection on crash-free road scenes has not been evaluated quantitatively. On the keyword reference the student's flag reaches an F1 of 67.6, below the CNN heads at 79.7–83.4.

| Model | Acc7 (%) \[95% CI\] | Macro-F1 | κ | QWK | Under↓ (%) | Over↓ (%) | Valid (%) |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| ResNet-50 (CNN) | 71.8 \[70.1, 73.5\] | 63.9 | 0.639 | 0.68 | 17.0 | 27.3 | 100.0 |
| EfficientNet-B0 (CNN) | 74.5 \[72.8, 76.1\] | 65.0 | 0.678 | 0.77 | 15.3 | 24.8 | 100.0 |
| YOLO11n-cls (CNN) | 69.5 \[67.7, 71.2\] | 61.5 | 0.616 | 0.67 | 19.7 | 27.2 | 100.0 |
| Qwen2.5-VL-3B (Zero-shot) | 33.5 \[31.8, 35.3\] | 19.0 | 0.224 | 0.15 | 47.0 | 54.4 | 99.3 |
| Qwen2.5-VL-7B (Zero-shot) | 59.6 \[57.6, 61.4\] | 48.1 | 0.511 | 0.64 | 9.0 | 55.7 | 95.6 |
| Qwen3-VL-32B (Zero-shot) | 64.5 \[62.5, 66.2\] | 52.3 | 0.550 | 0.73 | 7.1 | 53.5 | 99.5 |
| Qwen3-VL-32B \+ rubric | 78.7 \[77.1, 80.2\] | 64.8 | 0.72 | 0.84 | 16.1 | 15.9 | 100.0 |
| Qwen3-VL-8B \+ rubric | 69.7 \[67.8, 71.4\] | 58.6 | 0.63 | 0.72 | 16.9 | 30.7 | 99.3 |
| TriageVL-3B (Ours, QLoRA) | 76.3 \[74.7, 78.0\] | 68.6 | 0.706 | 0.83 | 17.3 | 18.8 | 100.0 |

Table 13 \- Seven-Class Severity Triage Benchmark on 2,611 Test Images (95% Bootstrap CI)

![][image3]

Figure 2 \- Confusion Matrices of TriageVL-3B on 2,611 Test Images: (a) 7-Class Severity Triage; (b) Traffic-Jam Flag on Fire and Accident Test Images (Reference from a Keyword Rule)

#### **5.4.3 Safety Calibration & Under-Triage Mitigation**

Scoring next-token class probabilities via teacher forcing reveals that TriageVL-3B is well calibrated, achieving an Expected Calibration Error (ECE) \[14\] of 3.9% compared to 7.8–13.4% for the supervised CNNs. Because probability scoring evaluates teacher-forced token argmax rather than free-form greedy decoding, its uncorrected baseline starts at 76.7% Acc7 and 18.1% under-triage (versus 76.3% Acc7 and 17.3% under-triage under greedy decoding in Table 13). Because balanced training (1,500 images/class) shifts class priors away from the natural distribution, applying post-hoc Bayes prior adjustment \[39\] using only the validation split raises this probability-scored Acc7 from 76.7% to 81.3% (ECE drops to 2.4%) and nearly halves under-triage from 18.1% to 9.6% (L3 under-triage 11.5%) without retraining. On the prior-corrected probabilities, adding a 1.5x asymmetric penalty against downgrading further lowers under-triage to 7.6% (Acc7 79.4%, over-triage 27.0%), while deferring the 20% lowest-confidence reports to human operators leaves 5.6% under-triage and 88.6% accuracy on the remaining 80%. Because the split is stratified, the validation prior nearly equals the test prior, which a real deployment would not know; when the prior used for the correction is off by up to ±10% per class, under-triage stays within 9.0–10.8% (95% of 2,000 random draws), and within 9.2–10.1% when the true class mix differs from validation by the same amount.

Auto-dispatch threshold analysis. Using the same teacher-forced class probabilities, an image qualifies for auto-dispatch when its most probable class is a fire or accident level with probability ≥ C. At C \= 0.90, 952 of the 2,611 test images (36.5%) qualify; their mean confidence is 97.8% and 96.8% of them match the reference class exactly (98.9% have the correct incident type). Nine qualifying images (0.9%) are non-emergencies, 10 (1.1%) are under-triaged and 10 (1.1%) over-triaged. At C \= 0.95 the qualifying share falls to 29.7% with 99.1% exact agreement and one non-emergency. The live service computes the same quantity from greedy decoding, whose calibration has not been measured separately, and the CNN agreement check of the ensemble mode was not evaluated jointly; auto-dispatch is therefore disabled by default and offered only as an Administrator option.

### **5.5 Independent Human Relabelling Study (Inter-Annotator Agreement)** {#5.5-independent-human-relabelling-study-(inter-annotator-agreement)}

To verify how much model error stems from intrinsic rubric ambiguity rather than model failure, two project authors independently relabelled a stratified random sample of 300 test images (43 per class, 42 None) blind to both teacher labels and all model outputs using the same severity rubric. Annotators A and B agreed on 51.7% of seven-class labels (Cohen's κ \= 0.44, QWK \= 0.71) and 76.7% of incident types, with disagreements concentrated along two inherently subjective boundaries: whether a small contained flame is F-L1 vs. None (41 of 145 disagreements) and L2 vs. L3 severity (48 disagreements). On the 145 consensus images remaining in the test split (Table 14), the verified reference matches the annotators in 71.7% of cases. TriageVL-3B reaches 64.1% (95% bootstrap CI 56.6–71.7%), on par with the CNNs at 60.0–63.4% (exact McNemar p \= 0.36 to 1.00) and with rubric-prompted Qwen3-VL-8B (63.4%, p \= 1.00), and ahead of zero-shot Qwen3-VL-32B without the rubric (54.5%, p \= 0.08, not significant). Given the rubric, Qwen3-VL-32B reaches 69.7%, not significantly above the student (p \= 0.24). The student's QWK (0.79) is the highest among the models, but its undertriage on this subset (17.9%) is higher than that of the CNNs (15.4–16.2%). On so few images none of these differences is significant, so the subset shows that the student is comparable to the alternatives, not better than them.

| Comparison / Model | n | Acc7 (%) | Cohen's κ | QWK | Under-Triage↓ (%) |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Annotator A vs. Annotator B | 300 | 51.7 | 0.44 | 0.71 | — |
| Verified Reference vs. A / B | 300 | 53.3 / 59\. 3 | 0.46 / 0.53 | 0.64 / 0.65 | — |
| Verified Reference (vs. Consensus) | 145 | 71.7 | 0.66 | 0.79 | 15.4 |
| TriageVL-3B (Ours, vs. Consensus) | 145 | 64.1 | 0.58 | 0.79 | 17.9 |
| YOLO11n-cls (vs. Consensus) | 145 | 63.4 | 0.55 | 0.65 | 15.4 |
| EfficientNet-B0 (vs. Consensus) | 145 | 62.8 | 0.55 | 0.68 | 15.4 |
| ResNet-50 (vs. Consensus) | 145 | 60.0 | 0.52 | 0.58 | 16.2 |
| Qwen3-VL-32B Zero-shot (vs. Consensus) | 145 | 54.5 | 0.45 | 0.67 | 1.7 |
| Qwen3-VL-32B \+ rubric (vs. Consensus) | 145 | 69.7 | 0.63 | 0.74 | 12.8 |
| Qwen3-VL-8B \+ rubric (vs. Consensus) | 145 | 63.4 | 0.55 | 0.61 | 17.9 |

Table 14 \- Blind Two-Annotator Relabelling Study (n \= 300 Total; n \= 145 Consensus Subset)

### **5.6 Inference Efficiency & Deployment Cost** {#5.6-inference-efficiency-&-deployment-cost}

All TriageVL-3B measurements use the same quantised configuration: the Unsloth pre-quantised base checkpoint unsloth/Qwen2.5-VL-3B-Instruct-unsloth-bnb-4bit (bitsandbytes 4-bit NF4, with a few sensitive layers kept unquantised) with the TriageVL-3B LoRA adapter loaded through PEFT, fp16 compute, greedy decoding and at most 512 new tokens; input images are resized to a longest side of 512 px on the Tesla T4 and 384 px on the 4 GB laptop GPU, because the 5.3 GB peak at 512 px does not fit into 4 GB.

Table 15 reports measured single-image inference latency and peak GPU VRAM across deployment hardware. On our deployed Kaggle Tesla T4 FastAPI service (Transformers / bitsandbytes / PEFT, NF4, 512 px, greedy decoding), 120 sequential requests sent after three warm-up requests all completed, with a mean latency of 17.1 s (median 16.4 s, p95 21.7 s, maximum 38.6 s) and a peak of 5.3 GB VRAM reported by nvidia-smi. Images that contain an incident took longer than images without one: 18.5 s for fire and 19.5 s for accidents, against 15.2 s. This end-to-end benchmark (including HTTP/ngrok transport) was re-run on 28/11/2026 during post-delivery hardening and defense preparation after core implementation closed on 31/10/2026 (Table 5 (Report 2)); an earlier pure on-GPU T4 notebook run without tunnel overhead averaged 10.9 s (median 10.6 s, p95 13.0 s across 120 requests, 4.5 GB VRAM). The identical service also runs on a consumer 4 GB laptop GPU (RTX 3050 Ti at 384 px): on 300 test images it averages 26.7 s per image and matches the reference on 79.0% (78.3% at 512 px on the same images, p \= 0.86), but it reserves 5.7 GB and therefore uses shared system memory. CNN classifiers run orders of magnitude faster (10–18 ms), while TriageVL-3B generates structured JSON with a rationale. Citizen reports appear in the dispatcher queue immediately and the AI runs asynchronously in a background channel worker, so a p95 of 21.7 s still leaves room within the 30 s queue target. It does, however, miss the 15 s inference target of TC\_F5\_PERF\_03.

| Model & Resolution | Hardware | Precision | Peak VRAM | Mean Latency |
| ----- | ----- | ----- | ----- | ----- |
| TriageVL-3B @512 px (Deployed) | Tesla T4 (16 GB) | NF4 \+ LoRA | 5.3 GB | 17.1 s (p95 21.7 s) |
| TriageVL-3B @512 px (Evaluation) | RTX 5090 (32 GB) | NF4 \+ LoRA | n/m | 4.3 s |
| TriageVL-3B @384 px (Local Laptop) | RTX 3050 Ti (4 GB) | NF4 \+ LoRA | 5.7 GB reserved (shared memory) | 26.7 s (300 images) |
| ResNet-50 @512 px | RTX 5090 (32 GB) | bf16 | n/m | 10 ms |
| EfficientNet-B0 @512 px | Tesla T4 (16 GB) | fp16 | 0.2 GB | 18 ms |
| YOLO11n-cls @512 px | Tesla T4 (16 GB) | fp16 | 0.8 GB | 17 ms |
| Qwen3-VL-32B Zero-shot @512 px | RTX 5090 (32 GB) | NF4 | 19.4 GB | 5.0 s |

Table 15 \- Measured Inference Latency and Peak VRAM Footprint per Image (Batch Size \= 1\)

### **5.7 Discussion, Operational Telemetry & Limitations** {#5.7-discussion,-operational-telemetry-&-limitations}

Answer to RQ1. TriageVL-3B matches the verified references on 76.3% of seven-class decisions, significantly above ResNet-50 and YOLO11n-cls but not above EfficientNet-B0, and well above zero-shot VLMs given only the short instruction. Given the severity rubric, Qwen3-VL-32B grades slightly better (78.7%), while Qwen3-VL-8B, the only teacher that fits a free T4, reaches 69.7%. Agreement between two annotators (κ \= 0.44) shows that the references themselves are uncertain near the L1/None and L2/L3 boundaries, so RQ1 is answered positively for deployability on a free GPU but not as a replacement for operator judgement.

VLM vs. CNN Trade-Off: Lightweight CNNs (1.5–23.5M parameters) train cheaply, run in 10–18 ms, and outperform the VLM on the keyword-derived traffic-jam flag. However, TriageVL-3B wins on incident-type accuracy (+2.4 to \+5.4 points), seven-class accuracy (significantly above ResNet-50 and YOLO11n-cls), ordinal QWK (0.83 vs. 0.67–0.77) and probability calibration (ECE 3.9% vs. 7.8–13.4%), and it also writes a natural-language rationale; on 100 checked images the rationale supports the predicted level in about 91% of cases, although whether operators use it has not been measured. Our platform therefore adopts TriageVL-3B as a pre-filling aid with mandatory operator sign-off.

Label Noise & Rationale Reliability: Two annotators agree on only 51.7% of a class-balanced sample (κ \= 0.44), and the verified reference matches each of them on 53.3% and 59.3% of images. The seven-class accuracy of every model is therefore bounded by label uncertainty: a gap of a few points between models lies within the disagreement between people, and an Acc7 of 76.3% should be read as agreement with one verified labelling rather than as correctness. The disagreements concentrate on two boundaries, small contained fires (F-L1 versus None) and L2 versus L3, which suggests concrete improvements to the rubric: merging or redefining the F-L1/None boundary for controlled flames, adding visual examples and decision rules for the L2/L3 boundary (for example trapped occupants, number of vehicles, spread to structures), and having fire and medical professionals label and validate a reference subset. Until then the seven-class grade is presented to the Operator as a suggestion with confidence, and the incident type, on which agreement is higher, carries most of the operational value. Moreover, two annotators judged the outputs for 100 further test images: A finds an invented detail in 6 of 98 rationales and B in 11 of 99 (κ \= 0.30), and the rationale supports the predicted level in about 91% of cases. Consequently, operator confirmation remains mandatory, and AI rationales are presented strictly as visual hints.

Dispatch Heuristics & Operator-Speed Telemetry Scope (RQ2 & RQ3): Both Nearest-Available and Load-Aware dispatch scoring (Cost(u) \= w1·min(1, D/R) \+ w2·LoadRatio(S) \+ w3·min(1, ActiveMissions(S)/3), BR-11; implemented in DispatchScoring.cs and unit-tested in DispatchScoringTests.cs) are fully operational in the backend, alongside a dedicated benchmark telemetry module (GET /api/benchmark/telemetry-summary and GET /api/benchmark/incidents?format=csv). This module automatically records per-incident timestamps (T\_AI, T\_Operator, T\_Dispatch, T\_Response, T\_Resolution), the dispatch algorithm tag, override flags, and the live AI–Operator Cohen's κ. However, controlled large-scale stress simulations comparing Nearest-Available vs. Load-Aware under peak synthetic HTP workloads, and controlled human-dispatcher A/B speed trials (AI-assisted vs. manual baseline), were not executed within the 7-week capstone window and remain prioritized future work.

Threats to Validity & Limitations: (1) Reference labels underwent a single manual review pass by authors other than the two relabelling annotators, rather than by certified fire or EMS specialists, and the rubric has not been validated by professionals; (2) the zero-shot VLM baselines with the short instruction did not see the rubric, and only Qwen3-VL-32B and Qwen3-VL-8B were rerun with it; (3) the post-hoc prior adjustment and confidence deferral rules evaluated offline are not yet wired into the live FastAPI service; (4) the 384 px laptop configuration was scored on 300 test images rather than the full 2,611-image split, and it reserves 5.7 GB, more than the 4 GB of the laptop GPU, so it relies on shared system memory; (5) road-traffic negatives exist only in training, leaving crash-free congested scenes outside formal test evaluation; and (6) 12.3% of generated rationales appear in English rather than Vietnamese; and (7) part of the accident and road-traffic images were collected from web sources whose individual provenance and licence were not recorded, and the Home-fire dataset is licensed CC BY-NC 4.0, which allows this academic study but not commercial deployment; the project therefore releases only file names, labels and predictions (https\://github.com/Shinzan-04/TriageVL-3B), not the images, and a production system would need training data with documented provenance and commercial licences.

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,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>

[image3]: <data:image/png;base64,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>