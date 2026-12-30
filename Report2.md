

![][image1]

**CAPSTONE PROJECT REPORT**

**Report 2 – Project Management Plan**

– Ho Chi Minh City, December 2026 –

**Table of Contents**

[I. Record of Changes	2](#i.-record-of-changes)

[II. Project Management Plan	5](#ii.-project-management-plan)

[1\. Overview	5](#1.-overview)

[1.1 Scope & Estimation	5](#1.1-scope-&-estimation)

[1.2 Project Objectives	8](#1.2-project-objectives)

[1.3 Project Risks	9](#1.3-project-risks)

[2\. Management Approach	11](#2.-management-approach)

[2.1 Project Process	12](#2.1-project-process)

[2.1.1 Process Model: 4-Sprint Agile / Scrum	12](#2.1.1-process-model:-4-sprint-agile-/-scrum)

[2.1.2 Sprint Roadmap across the 3 Repositories	12](#2.1.2-sprint-roadmap-across-the-3-repositories)

[2.1.3 Definition of Ready (DoR) and Definition of Done (DoD)	13](#2.1.3-definition-of-ready-\(dor\)-and-definition-of-done-\(dod\))

[2.2 Quality Management	14](#2.2-quality-management)

[2.2.1 Defect Prevention	14](#2.2.1-defect-prevention)

[2.2.2 Reviewing	14](#2.2.2-reviewing)

[2.2.3 Unit & Component Testing	14](#2.2.3-unit-&-component-testing)

[2.2.4 Integration Testing	15](#2.2.4-integration-testing)

[2.2.5 System Testing	15](#2.2.5-system-testing)

[2.2.6 AI Model Quality & Fallback Policy	15](#2.2.6-ai-model-quality-&-fallback-policy)

[2.3 Training Plan	16](#2.3-training-plan)

[3\. Project Deliverables	16](#3.-project-deliverables)

[4\. Responsibility Assignments	17](#4.-responsibility-assignments)

[4.1 Project Management & Documentation	17](#4.1-project-management-&-documentation)

[4.2 Software Development	18](#4.2-software-development)

[4.3 AI Module & Quality Assurance	20](#4.3-ai-module-&-quality-assurance)

[4.4 Deployment & Infrastructure	21](#4.4-deployment-&-infrastructure)

[5\. Project Communications	22](#5.-project-communications)

[6\. Configuration Management	24](#6.-configuration-management)

[6.1 Document Management	24](#6.1-document-management)

[6.2 Source Code Management	24](#6.2-source-code-management)

[6.3 Tools & Infrastructures	24](#6.3-tools-&-infrastructures)

# **I. Record of Changes** {#i.-record-of-changes}

| Date | A\*M, D | In charge | Change Description |
| ----- | :---: | ----- | ----- |
| 22/09/2026 | A | Le Quoc Huy | Initialized Section 1.1 (Scope & Estimation): Defined WBS items across 4 modules and AI research pipeline with effort estimation (120 man-days).  |
| 22/09/2026 | A | Le Quoc Huy | Completed Section 1.2 (Project Objectives): Formulated project goals, quality defect targets across testing stages, and 14-week effort distribution.  |
| 22/09/2026 | A | Le Quoc Huy | Completed Section 1.3 (Project Risks): Identified 5 critical system risks (AI latency, network drops, dataset limits, etc.) and mitigation response plans.  |
| 22/09/2026 | A | Ho Minh Nghia | Completed Section 3\. Project Deliverables  |
| 22/09/2026 | A | Phạm Trung Tin | Completed Section 6 (Configuration Management): Defined document management via Google Docs/Drive, source code management via GitHub with Git Flow branching, and tools & infrastructure stack (React.js, React Native, C\#/ASP.NET Core, PostgreSQL, Kaggle for AI model training).  |
| 21/09/2026 | A | Nguyen Minh Tan | Completed Section 4 (Responsibility Assignments): Formulated detailed RACI matrix across 4 core domains (Project Management & Docs, Software Development, AI & QA, Deployment & Infrastructure) for all 5 team members.  |
| 22/09/2026 | A | Nguyen Minh Tan | Completed Section 5 (Project Communications): Established communication matrix (Discord daily standups, Google Meet sprint reviews), emergency blocker escalation workflow, and GitHub PR code review guidelines.  |
| 22/09/2026 | A | Vo Hai Hao | Completed Section 2 (Management Approach): Formulated 4-Sprint Agile/Scrum process model and roadmap across 3 repositories, quality management framework (defect prevention, reviewing, multi-level testing), and team technical training plan. |
| 28/09/2026 | M | Le Quoc Huy | Revised Section 1.2 (Project Objectives): Defined project objectives, quality defect targets across testing phases, and the 7-week resource allocation plan. |
| 03/10/2026 | M | Nguyen Minh Tan | \- Refocused system scope to High-Tech Park / Industrial Park (HTP/IP) internal emergency coordination per supervisor feedback. \- Standardized actor role terminology to Citizen / Internal Worker across WBS, workflows, and RACI matrix. \- Integrated auxiliary traffic congestion reporting (\#Traffic\_Jam) and live congestion hotspot map overlay into WBS (1.3, 2.1) and Sprint Roadmap. \- Formulated empirical research plan benchmarking 5 fine-tuned Vision-Language Models (Qwen2.5-VL, SmolVLM, InternVL3, Llama-3.2-Vision, Pixtral-12B) with cloud fallback. \- Completed mitigation plan for Risk 2 (AI Latency/Hallucination) with strict Human-in-the-Loop policy. \- Rebuilt and standardized all Markdown tables across Sections 1–6 (Deliverables, 4 RACI Matrices, Training Plan, Project Communications, Tools & Infrastructure). |
| 06/12/2026 | M | Nguyen Minh Tan | Synchronized the entire document with the final Capstone Project Document (Report 7): updated all sections, tables and diagrams to match the final revised version; renumbered figures and tables from 1\. |

\*A \- Added M \- Modified D \- Deleted

# **II. Project Management Plan** {#ii.-project-management-plan}

## **1\. Overview** {#1.-overview}

### **1.1 Scope & Estimation** {#1.1-scope-&-estimation}

The system provides a real-time emergency coordination platform tailored for High-Tech Parks (HTP) and Industrial Parks, connecting citizens / internal workers, internal security/patrol units, and the Park Incident Command Center. The operational workflow is accelerated by an applied Vision-Language AI pipeline (TriageVL-3B, fine-tuned from Qwen2.5-VL-3B via 4-bit QLoRA) empirically benchmarked against three supervised CNNs (ResNet-50, EfficientNet-B0, YOLO11n-cls) and three zero-shot VLMs (Qwen2.5-VL-3B, Qwen2.5-VL-7B, Qwen3-VL-32B) for automated incident classification (\#Fire, \#Traffic\_Accident, \#Traffic\_Jam) and severity scoring (Level 1–3). The scope covers four core actor roles (Citizen / Internal Worker, Command Center Dispatcher, Rescue / Patrol Unit, and Park Safety Administrator) alongside the applied AI evaluation module.

The software product features are broken down into Work Breakdown Structure (WBS) items, categorized by complexity level (Simple, Medium, Complex), and estimated in effort (man-days) for a 5-member engineering team over a streamlined 7-week timeline:

| \# | WBS Item | Complexity | Est. Effort (man-days) |
| :---: | :---- | ----- | ----- |
| 1 | Citizen Emergency Mobile Client |  | 23 |
| 1.1 | Citizen Authentication & Onboarding: User account registration, email OTP verification, password login / Google OAuth 2.0 integration, JWT session management with token refresh, and password recovery | Medium | 3 |
| 1.2 | Emergency Medical Profile & ICE Contacts Management: Personal emergency medical ID configuration (blood type, chronic conditions, drug allergies) and In Case of Emergency (ICE) contact directory auto-attached to emergency SOS payloads | Medium | 3 |
| 1.3 | One-Touch SOS Reporting with Automatic GPS Capture: Rapid one-touch emergency distress trigger with automatic device-location capture with reverse geocoding and manual map adjustment on the web | Medium | 3 |
| 1.4 | Emergency Multimedia Capture & Incident Notes: Scene photo capture, optional audio recording, supplementary video attachments, media upload, and a single editable incident description containing typed text or speech-recognition output.  | Medium | 3 |
| 1.5 | Interactive Safety Map: map of the user's location, active public incidents in the park, rescue stations and moving rescue vehicles. | Medium | 3 |
| 1.6 | Auxiliary Traffic Congestion Reporting: Provide a Staff web interface for reporting congestion points and road obstructions, and allow Operators to create hotspots from confirmed congestion evidence. Hotspots are displayed on the Live Map and expire according to their configured lifetime. A dedicated Citizen reporting interface is not included in the current release.  | Simple | 2 |
| 1.7 | Live GPS Rescue Unit Tracking & Real-Time ETA: Real-time spatial tracking of dispatched rescue units on interactive GIS maps via WebSocket/SignalR telemetry with dynamic arrival countdown (ETA) | Complex | 4 |
| 1.8 | Push Notifications & Personal Incident History: Real-time FCM push notifications for incident status transitions (Verified, Dispatched, Arrived) and personal historical incident archive review | Simple | 2 |
| 2 | Command Center Web Dashboard |  | 20 |
| 2.1 | Real-Time Geospatial Live Map & Fleet Telemetry: Central full-screen GIS command map displaying real-time GPS telemetry of active rescue fleet units (Ambulances, Fire Trucks), station locations, active rescue vehicles, station locations, active incidents and traffic congestion hotspots (Mapbox GL JS). | Complex | 5 |
| 2.2 | Prioritized Incident Queue with AI Hazard Tags & Severity Badging: Dynamic incident queue prioritized by severity level (Level 1–3), multi-hazard categorization tags (\#Fire, \#Accident), and AI confidence score indicators | Medium | 4 |
| 2.3 | Nearest-Available & Load-Aware Multi-Criteria Dispatching Engine: Dual-mode intelligent dispatch recommendation engine supporting: (1) Nearest-Available baseline ranking by GIS road network distance, and (2) Load-Aware multi-criteria optimization balancing proximity, station remaining capacity, and active task workload supports single-unit and multi-agency joint dispatch | Complex | 5 |
| 2.4 | Human-in-the-Loop Verification, AI Override & Digital Closure: Incident triage and verification workflow allowing operators to confirm or override AI-predicted severity with mandatory audit justification logging, filter false/spam alerts, and execute vehicle recall to base | Simple | 2 |
| 2.5 | Administrator Overview & Incident Reports: overview dashboard (incident, fleet and account counts, average response time, resolution rate, recent incidents) and incident reports with filtering, summary statistics and CSV / PDF export; advanced KPI charts (trends, heatmaps, SLA adherence) are future work | Medium | 4 |
| 3 | Rescue Staff Mobile Client |  | 14 |
| 3.1 | Dispatch Alert & Mission Intake: Present incoming assignments with mission details and supported visual, audible or haptic alerts. Alert behavior depends on the client build, permissions and device settings. Bypassing Silent or Do Not Disturb mode is not guaranteed.  | Medium | 3 |
| 3.2 | Turn-by-Turn Navigation Routing: road route, distance, ETA and turn-by-turn steps from OSRM (backend route API; Mapbox Directions with OSRM fallback on mobile), with active congestion hotspots displayed on the map; automatic route avoidance of hotspots is out of scope | Complex | 4 |
| 3.3 | Real-Time Mission Lifecycle Stepper Transition: One-tap 4-step mission state progression (Accepted → En Route → On Scene → Completed) with continuous GPS telemetry broadcasting to Command Center via SignalR | Simple | 2 |
| 3.4 | Digital On-Scene Closure Report & Multi-Agency Handover: Digital scene resolution logging: photographic evidence capture, victim triage assessment notes, consumable resource log, and formal inter-agency handover protocol confirmation (114 Fire / 115 Medical) | Medium | 3 |
| 3.5 | Station Team Roster: "My team" view (station, operator, team members with staff codes, assigned vehicles) and reporting of station or vehicle equipment as under maintenance with a reason, or back in service | Simple | 2 |
| 4 | System Admin Back-Office & Core Backend Services |  | 19 |
| 4.1 | Rescue Stations, Guard Posts & Equipment Inventory Management: Centralized management of rescue stations, patrol guard posts, fleet profiles. | Medium | 4 |
| 4.2 | Automated SLA Escalation Rule Engine & Threshold Configuration: Automated background escalation service triggering high-priority alerts to configured recipients, including System Administrators, when unaccepted incidents meet the active escalation rules and exceed configurable thresholds (5 minutes by day / 2.5 minutes by night).  | Medium | 3 |
| 4.3 | Security, RBAC, Authentication & Telemetry WebSocket Broker: Granular Role-Based Access Control (Citizen, Dispatcher, RescueStaff, Administrator), JWT authentication with refresh token rotation, and SignalR WebSocket hub with automatic reconnection | Complex | 5 |
| 4.4 | Spatial Database Persistence, Spam Protection & Audit Trail: PostgreSQL with PostGIS spatial indexing (GIST), caller blacklisting (BlockedPhoneNumber), and immutable incident audit trail logging for all human and AI actions | Medium | 4 |
| 4.5 | AI Inference Integration & Result Coordination: Integrate Qwen/TriageVL and supporting YOLO inference services into the backend, combine their outputs, handle unavailable models, and route inconclusive cases for operator review.  | Complex  | 3 |
| 5  | AI Research, Dataset Curation & Model Evaluation  |  | 14 |
| 5.1 | Dataset Curation, Teacher Labelling (25,821 images) & Leak-Free Split  | Complex  | 4  |
| 5.2  | QLoRA Fine-Tuning of TriageVL-3B & Inference Packaging | Complex | 4 |
| 5.3  | Eight-Baseline Benchmarking, Bootstrap CI, McNemar & Calibration Analysis | Complex | 3 |
| 5.4 | Blind Two-Annotator Relabelling Study (300 images) & Error Analysis | Medium  | 3 |

Table 1 – Scope & Estimation

### **1.2 Project Objectives** {#1.2-project-objectives}

Technical Objective: Build and deploy a fully functional MVP of the real-time emergency dispatch platform connecting citizens / internal workers, internal security dispatchers, and field rescue units within an industrial / high-tech park setting within the 7-week timeframe, guaranteeing event-driven latency between 1–3 seconds via WebSocket.

Research Objective: Distill teacher annotations (Qwen3-VL-32B/8B and Qwen2.5-VL-72B, manually verified) into a 4-bit QLoRA Qwen2.5-VL-3B student (TriageVL-3B) small enough to run on a single consumer GPU (it runs on a 4 GB laptop GPU at reduced resolution, a setting not yet evaluated)

Empirically benchmark it on 2,611 held-out images against three supervised CNNs (ResNet-50, EfficientNet-B0, YOLO11n-cls), three zero-shot VLMs (Qwen2.5-VL-3B/7B, Qwen3-VL-32B), and an independent two-annotator blind relabelling study (Cohen's κ and QWK).

Engineering Standard: Deliver complete capstone deliverables (SRS, Architecture, Testing Reports, Benchmark Analysis, and Dockerized prototype) on schedule.

Quality Objectives

| \# | Testing Stage | Test Coverage (Target) | Target Defects | % | Actual Result (1/12/2026) |
| :---: | ----- | :---: | :---: | :---: | ----- |
| 1 | Reviewing | 100% Documents & PRs | 16 | 40% | All 7 milestone reports and GitHub PRs reviewed; 50 review findings logged in final audit and addressed across sections A–H |
| 2 | Unit Test | ≥ 75% Core Business Logic | 12 | 30% | 81 functions / 896 UTCIDs (894 passed \= 99.8%); 2,307 automated xUnit/Vitest tests (2,305 passed, 2 skipped); minor i18n/logic defects fixed during suite authoring |
| 3 | Integration Test | ≥ 80% API & Socket Flows | 6 | 15% | 71 API/WebSocket/Security/NFR cases (56 passed, 8 failed, 6 pending, 1 N/A); 18/20 security cases passed; 2 load-test defects fixed |
| 4 | System Test | 100% Critical Use Cases | 4 | 10% | 280 functional E2E cases across Features 1–4 & 6 (241 passed, 18 failed, 10 pending, 11 N/A); 16 earlier defects fixed & verified |
| 5 | Acceptance Test | 100% Acceptance Criteria | 2 | 5% | Core citizen SOS, AI triage fallback, CAD dispatch, and signed closure flows verified end-to-end; 4 mobile device-only checks remain pending APK verification |

Table 2 \- Project Objectives

Milestone Timeliness (%): \>= 90% on-time completion across all major milestone deliverables within the 7 weeks. 

Allocated Effort (man-days): 90 man-days total across 7 weeks (76 man-days software engineering \+ 14 man-days AI research and evaluation, matching Table 1\)

### **1.3 Project Risks** {#1.3-project-risks}

| \# | Risk Description | Impact | Possibility |  Response Plans |
| :---: | :---- | ----- | ----- | :---- |
| 1 | Tight 7-Week Timeline Constraint (11/09 – 31/10) Delivering multi-platform clients (Citizen, Staff, Command Center) alongside AI research in 7 weeks creates severe scheduling pressure.  | High  | High | Strictly limit scope to core MVP features; exclude commercial billing gateways, municipal 114/115 dispatch hardware integrations, and traffic signal IoT controllers as documented in Project Scope (Section I.6, Capstone Project Document, Report 7).  |
| 2 | AI Inference Latency & Hallucination Risk.Vision-Language inference may experience latency spikes (\>10s) or misclassify severity during visually ambiguous emergency situations. | High  | Medium  | 1\. Enforce Human-in-the-Loop (HITL) triage: confidence-based routing allows fast-track auto-dispatch only when C≥0.90; cases with C\<0.90 ambiguous visuals are routed to the operator queue for manual verification and override. 2\. Asynchronous execution: the SOS is acknowledged immediately and analysed by a background worker; the primary TriageVL-3B service has a 120 s timeout, after which the backend falls back to the cloud VLM (Qwen3-VL-32B via OpenRouter) and, if that also fails, to Unclassified (Level 0\) for manual triage.  3\. Image pre-processing: images are resized to at most 512 px before inference to bound visual tokens, targeting an AI result on the operator queue within 30s. |
| 3 | Intermittent Network Disconnection on Field Mobile Clients. Field rescue staff or reporting citizens / internal workers may lose cellular connectivity in basement areas, warehouses, or shielded facilities within the park. | Medium  | High  | 1\. Handle connection failures without freezing the application and show an actionable error message. 2.Direct users to the existing Command Center hotline when an SOS cannot be submitted through the app. 3.Reconnect real-time connections and refresh incident data when connectivity returns. A persistent offline submission queue is not implemented. |
| 4 | Scarcity of Labeled Emergency Visual Datasets. Limited availability of standardized, multi-hazard emergency incident imagery in Vietnam for model validation within 7 weeks.  | High  | Medium  | Curate a focused benchmark dataset combining verified public rescue datasets with staged synthetic samples early in Weeks 2–3, Use multi-annotator cross-validation to establish ground truth promptly.  |
| 5 | Geospatial & Concurrent Dispatch Load Bottlenecks. Multiple concurrent SOS triggers within the pilot zone could degrade spatial query responsiveness and map rendering. | Medium  | Low  | Utilize PostgreSQL with PostGIS spatial indexes. Limit GPS location pings to 4 seconds (web) and 15 seconds (mobile) to optimize bandwidth and socket server load.  |

Table 3 \- Project Risks

## **2\. Management Approach** {#2.-management-approach}

The management approach for the Emergency Dispatch System is designed to ensure strict quality control, rapid adaptability to complex real-world emergency workflows (such as real-time GPS tracking, AI-assisted incident verification, and intelligent vehicle dispatching), and seamless collaboration across team members. A tailored Agile/Scrum framework is adopted to deliver incremental, testable features while mitigating architectural risks early.

To govern the project across its three engineering tracks—the Backend API (emergency-dispatch-backend), the Web Dispatcher Portal (emergency-dispatch-frontend), and the Mobile Application (emergency-dispatch-mobile)—the team establishes practical operational guidelines:

\- Team Organization: Team members take primary ownership of specific technical subsystems (Backend, Web Portal, Mobile App) while collaborating cross-functionally during integration, testing, and reviews.

\- Task Tracking & Visibility: Sprints, user stories, and task states (To Do, In Progress, Review, Done) are managed transparently using a shared GitHub Project Board.

\- Communication Cadence: Daily standups (10–15 minutes) track progress and roadblocks, while weekly alignment sessions synchronize cross-repository API changes.

### **2.1 Project Process** {#2.1-project-process}

#### **2.1.1 Process Model: 4-Sprint Agile / Scrum** {#2.1.1-process-model:-4-sprint-agile-/-scrum}

The project implementation spans 7 weeks (11/09/2026 – 31/10/2026) and is organized into four Sprints: Sprint 1–3 cover 2 weeks each, and Sprint 4 is condensed to 1 week to align with the final submission deadline 

![][image2]

Figure 1 \- Agile Framework 

#### **2.1.2 Sprint Roadmap across the 3 Repositories** {#2.1.2-sprint-roadmap-across-the-3-repositories}

1\. Sprint 1 (Weeks 1 \- 2): Architecture Baseline, Authentication & Medical Profiles

   Backend: Clean Architecture scaffolding, PostgreSQL (Neon Cloud) setup, JWT authentication, and ICE Contacts CRUD.

   Web & Mobile: Initialize React 19 \+ Vite and React Native Expo projects; baseline navigation and map setup (Mapbox GL JS on web, Leaflet in a WebView on mobile).

   API Alignment: Define and align core DTOs and REST endpoints via Swagger/OpenAPI before parallel UI implementation.

2\. Sprint 2 (Weeks 3 \- 4): Emergency Incident Intake, Traffic Jam Reporting & Multimodal AI Classification

   Backend: Incident intake pipeline (POST /api/incidents), media uploads, auxiliary traffic jam reporting (\#Traffic\_Jam), and Vision-Language AI hazard/severity scoring with fallback logic.

   AI Research Track: Dataset curation (25,821 images), near-duplicate grouped splitting (MD5/dHash/pHash), teacher labelling with manual verification, and training of TriageVL-3B (Qwen2.5-VL-3B 4-bit QLoRA) alongside three supervised CNN baselines (ResNet-50, EfficientNet-B0, YOLO11n-cls).

   Web: Dispatcher queue view and audio-visual alerts for incoming emergency reports.

   Mobile: SOS one-touch trigger with real-time GPS coordinates (expo-location), scene photo capture (expo-image-picker); congestion reporting is provided in the Staff interface.

3\. Sprint 3 (Weeks 5 \- 6): Fleet Management, GIS Mapping & Road Routing

   Backend: Rescue Stations / Guard Posts and Fleet Units CRUD, OSRM road-network routing (/table travel-time ranking and /route ETAs) with PostGIS distance filtering for dispatch recommendations.

   Web: Mapbox GL JS interactive map displaying stations, guard posts, fleet tracking, service-area and traffic congestion hotspot overlays.

   Mobile: Rescue team field interface to receive assignments and view road routes, distances and estimated travel times to incident locations. Automatic avoidance of congestion hotspots is not included in the current implementation. 

4\. Sprint 4 (Week 7): Incident Lifecycle, Vehicle Recall & Final Integration

   Backend: Citizen SOS self-cancellation with automated vehicle recall (Recall to Base).

   AI Deployment: Comparative evaluation of TriageVL-3B against 3 CNNs and 3 zero-shot VLMs, FastAPI microservice deployment (Transformers / bitsandbytes / PEFT on Kaggle Tesla T4 and local RTX 3050 Ti 4 GB), and cloud fallback integration (Qwen3-VL-32B-Instruct via OpenRouter API).

   Cross-Platform: End-to-end integration testing across Mobile, Web, and Backend; bug fixing and performance tuning.

   Deployment & Delivery: Cloud deployment on Neon DB and Docker hosting, final acceptance testing, and project presentation preparation.

#### **2.1.3 Definition of Ready (DoR) and Definition of Done (DoD)** {#2.1.3-definition-of-ready-(dor)-and-definition-of-done-(dod)}

1\. Definition of Ready (DoR): 

A backlog item is ready for sprint intake when its user requirements, database schema impact, and API DTO contracts are fully specified and agreed upon.

2\. Definition of Done (DoD): A user story is marked "Done" only when:

 Code is peer-reviewed and merged via GitHub Pull Request without merge conflicts.

 Backend APIs are verified directly via Swagger UI and integration test runs.

 Feature workflows are verified end-to-end on both Web and Mobile by a peer team member.

### **2.2 Quality Management** {#2.2-quality-management}

Quality management focuses on structured, practical techniques that ensure system reliability in emergency scenarios without introducing corporate overhead.

#### **2.2.1 Defect Prevention** {#2.2.1-defect-prevention}

API Contract Alignment: Agreeing on request/response DTOs via Swagger UI before client development prevents schema mismatches between ASP.NET Core, React Web, and React Native.

Clean Architecture Boundaries: Isolating Domain entities from database and third-party API dependencies ensures that infrastructure changes do not break core dispatch logic.

Strict Data Validation: FluentValidation validates incoming payloads at the API boundary, rejecting out-of-range GPS coordinates or malformed emergency requests before reaching service layers.

TypeScript Type Safety: Strict TypeScript models shared across Web and Mobile catch data mapping and property name errors at compile time.

#### **2.2.2 Reviewing** {#2.2.2-reviewing}

GitFlow Branching Strategy: Development occurs on feature/\* branches merging into develop, keeping the main branch stable.

Peer Code Reviews: Every Pull Request requires at least one peer approval before merging. Reviews evaluate:

  Proper asynchronous programming patterns (async/await).

  Graceful error handling (e.g., preventing client crashes when the network is unstable).

  Clean separation of concerns and adherence to coding guidelines.

#### **2.2.3 Unit & Component Testing** {#2.2.3-unit-&-component-testing}

Backend Testing: xUnit test suites targeting critical business rules in EmergencyDispatch.Application:

Incident cancellation logic: verifying that a reporter can cancel their own incident only before any rescue team is dispatched (MSG20 afterwards), that an Operator or Admin can cancel an open incident at any stage, including Dispatched and InProgress, with automatic recall of active units and crew notification, and that cancellation is rejected once the incident is Completed or already Cancelled.

Medical ID array processing and primary ICE contact assignment integrity.

Client Component Verification: Testing UI components on Web and Mobile to ensure proper rendering of loading spinners, form validation messages, and map markers.

#### **2.2.4 Integration Testing** {#2.2.4-integration-testing}

API Integration via Swagger UI & Interactive Test Lab: Systematic testing of API endpoints covering:

  Authentication flows (JWT token generation, role verification).

  Profile and Medical ID updates with proper Vietnamese UTF-8 character encoding.

Database Mapping Verification: Testing Entity Framework Core migrations on PostgreSQL to ensure native array columns (text\[\] for chronic conditions and allergies) persist accurately.

#### **2.2.5 System Testing** {#2.2.5-system-testing}

Cross-Platform End-to-End Testing: Validating complete emergency workflows within the industrial park:

  Citizen / Internal Worker SOS Flow: A reporter triggers an SOS on the Mobile App → Backend logs the report, and attaches the reporter's Medical ID and ICE contacts for the Operator and the assigned team → Web Dispatcher sees the incident marker on the live map → Dispatcher assigns a rescue unit → Mobile receives dispatch update.

  Self-Cancellation Flow: The reporter cancels the incident before any rescue team is dispatched → Status changes to Cancelled. After dispatch, the reporter sees MSG20 and only the Operator can cancel; the Operator's cancellation recalls the assigned vehicles to Available (Recall to Base).

  Traffic Jam Alert Flow: Rescue Staff submit a congestion report, or an Operator creates a hotspot after confirming congestion evidence. The hotspot appears on the Operator's Live Map. Verify hotspot visibility and updates separately from road-route guidance; automatic rerouting around hotspots is not implemented. 

  Interactive UI Test Lab (UItest): A custom web-based test simulator used by the team to validate all API capabilities, SOS cancellations, and Medical ID features directly in the browser during development.

#### **2.2.6 AI Model Quality & Fallback Policy** {#2.2.6-ai-model-quality-&-fallback-policy}

Given the critical nature of emergency classification, the Multimodal AI module undergoes rigorous verification:

Empirical Benchmark Evaluation: The fine-tuned student TriageVL-3B (Qwen2.5-VL-3B-Instruct, 4-bit NF4 QLoRA, 29.93M trainable parameters) is evaluated on 2,611 held-out test images (zero near-duplicate leakage from training) against three supervised CNNs (ResNet-50, EfficientNet-B0, YOLO11n-cls) and three zero-shot VLMs (Qwen2.5-VL-3B, Qwen2.5-VL-7B, Qwen3-VL-32B). Performance is assessed via 3-class incident recognition, 7-class severity accuracy/macro-F1, Cohen's 𝜅, QWK, under-/over-triage rates, calibration (ECE), and McNemar significance tests.

Deployment & Resilience Fallback Policy: TriageVL-3B is served via a FastAPI microservice (Transformers / bitsandbytes / PEFT) on a Tesla T4 GPU (17.1 s mean and 21.7 s p95 per image, 5.3 GB peak VRAM, measured on 28/11/2026; also runnable on a 4 GB RTX 3050 Ti laptop GPU at 384 px, scored on 300 test images in Section II.5.6 (Report 5)). The backend calls it once with a 120 s timeout. If the call times out, fails to connect, or returns schema-invalid JSON, the backend calls Qwen3-VL-32B-Instruct via the OpenRouter API through a Polly resilience pipeline (20 s per attempt, up to 3 retries with 1 s / 2 s / 4 s exponential back-off, 90 s in total, and a circuit breaker that opens for 30 s after 5 consecutive failures within 2 minutes). If the cloud fallback also fails, the incident is marked Unclassified (Level 0\) and prioritized alongside Level 3 incidents under mandatory Human-in-the-Loop operator verification. The latency target is an AI result on the operator queue within 30 s (p95) of SOS submission. This hosting is a demo environment. A Kaggle session stops after at most about 12 hours and is started by hand before each demo; while it is off, incidents are classified by the OpenRouter fallback, or set to Level 0 if the fallback also fails. A production deployment would move TriageVL-3B to a permanent GPU host with a fixed domain (Section II.5.4.2 (Report 3)).

### 

### **2.3 Training Plan** {#2.3-training-plan}

| Training Area | Participants | When, Duration | Waiver Criteria |
| :---- | :---- | :---- | :---- |
| ASP.NET Core 9 & Clean Architecture | Backend Developers | Week 1 (6 Hours)  | Prior experience building ASP.NET Core APIs |
| Git, Github | All Team Members | Week 1 (3 Hours)  | Mandatory for all members to ensure uniform repository standards. |
| React 19 & Mapbox GL JS Web Mapping | Frontend Developers | Week 1 (6 Hours)  | Prior completion of an academic project using React.js |
| React Native & Expo Ecosystem | Frontend Developers | Week 1 (6 Hours)  | Prior experience building mobile apps with React Native |
| API Testing with Swagger  | All Team Members | Week 1 (3 Hours)  | Prior practical experience testing RESTful APIs with Swagger. |
| Introduction to Multimodal AI Fine-Tuning & FastAPI Serving  | All Team Members | Week 1 (6 Hours) | Mandatory introductory workshop for all team members.  |

Table 4 \- Training Plan

## **3\. Project Deliverables** {#3.-project-deliverables}

| \# | Deliverable | Due Date  | Notes |
| :---: | ----- | :---: | ----- |
| 1 | Report 1: Project Introduction & Charter | 11/09/2026 | Kick-off Sprint 1: topic, scope, and objectives. |
| 2 | Report 2: Project Plan (SPMP v1.0) | 18/09/2026 | Project management plan, WBS, risk & sprint schedule (Week 1). |
| 3 | Technical Prototype & Sprint 1 Increment | 24/09/2026 | End of Sprint 1 (W1–2): .NET Clean Architecture, Neon PostgreSQL, JWT Auth, base Web/Mobile setup. |
| 4 |  Report 3: Software Requirement Specification (SRS v1.0) | 29/09/2026 | Finalized Use Cases, Functional (FR) & Non-Functional (NFR) requirements. |
| 5 | Report 4: Software Design Description (SDD / SAD v1.0) | 04/10/2026 | System Architecture, ERD, Class/Sequence Diagrams & API contracts. |
| 6 | Software Package 1 (Sprint 2 Increment: SOS Core & AI Pipeline) | 18/10/2026 | End of Sprint 2 (W3–4): SOS API, media upload, traffic jam report & Qwen2.5-VL triage service. |
| 7 | Software Package 2 (Sprint 3 Milestone: Dispatcher Web Portal) | 22/10/2026 | Mid-Sprint 3: CAD priority queue, GIS live map & fleet dispatch interface (ready for Test Round 1–2). |
| 8 | Software Package 3 (Sprint 3 Increment: Mobile App & SignalR/FCM) | 26/10/2026 | End of Sprint 3 (W5–6): Citizen/Rescue mobile apps, OSRM routing, FCM alerts & live GPS tracking. |
| 9 | Report 5: Test Report (QA, Unit, Integration & Load Test) | 26/10/2026 | Consolidated Rounds 1–3 test results, k6 / SignalR load test results (Table 7 (Report 5)) and QA sign-off (matches Table 8 / 9 / 10 (Report 5\) ). |
| 10 | Complete Software Package & Cloud Deployment | 28/10/2026 | Sprint 4: Full deployment (Docker, Neon DB, HTTPS, AI FastAPI & OpenRouter fallback). |
| 11 | Report 6: User Guides & Admin Manual | 29/10/2026 | Sprint 4: User & administrator guides across Citizen, Rescue, Dispatcher & Admin portals. |
| 12 | Report 7: Final Project Report & Thesis Slides | 31/10/2026 | End of Sprint 4 (W7): Complete capstone report (incl. AI evaluation) and defense slides. |
| 13 | Final Demo Video & Source Code Handover | 31/10/2026 | End-to-end rescue scenario demo video and final GitHub source code handover |

Table 5 \- Project Deliverables

## **4\. Responsibility Assignments** {#4.-responsibility-assignments}

### **4.1 Project Management & Documentation** {#4.1-project-management-&-documentation}

D\~Do; R\~Review; S\~Support; I\~Informed; \<blank\>- Omitted

| Responsibility | HuyLQ SE182082  | NghiaHM SE182132 | TanNM SE182211 | TinPT SE182207 | HaoVH SE182170 |
| :---- | ----- | ----- | :---- | ----- | ----- |
| Project Planning & Tracking | D | S | S | S | S |
| Scrum Master / Daily Standup Facilitation  | D | R | R | R | R |
| Prepare Project Introduction Document (Report 1\)  | D | S | S | R | R |
| Prepare Project Management Plan (Report 2\)  | D | R | S | R | S |
| Prepare SRS Document (Overview & Business Rules)  | D | S | R | R | S |
| Prepare SRS Document (Use Case Specifications)  | D | S | S | R | R |
| Prepare Database Schema Design (ERD, DBML)  | S | S | D | S | D |
| Prepare System Architecture Document  | D | R | S | S | S |
| Prepare API Documentation  | S | S | D | I | D |
| Prepare AI Module Research Report  | D | R | S | R | S |
| Prepare Final Capstone Report  | D | S | S | R | R |
| Prepare Presentation / Demo  | D | S | S | R | S |

Table 6 \- Project Management & Documentation

### **4.2 Software Development** {#4.2-software-development}

| Responsibility | HuyLQ (SE182082) | NghiaHM (SE182132) | TanNM (SE182211) | TinPT (SE182207) | HaoVH (SE182170) |
| :---- | :---: | :---: | :---: | :---: | :---: |
| Backend Core Architecture & Setup | S | I | D | I | D |
| Backend Auth Module (JWT, Google OAuth, Refresh Token) | I | I | D | I | R |
| Backend User Management APIs | I | I | D | I | R |
| Backend Incident Report & AI Classification APIs | S | I | D | I | D |
| Backend Dispatch & Assignment APIs | I | I | D | I | D |
| Backend Station & Vehicle Management APIs | I | I | R | I | D |
| Backend Notification & Escalation APIs | I | I | D | I | R |
| Backend SignalR Hubs (Realtime Tracking) | I | I | D | I | D |
| Backend Media Upload (Cloudinary Integration) | I | I | D | I | R |
| Backend Database Migration & Seed Data | I | I | D | I | D |
| Frontend/Mobile UI/UX Design | D | R | I | R | I |
| Frontend/Mobile Auth Screens (Login, Register, Google) | D | D | I | S | I |
| Frontend/Mobile Citizen SOS Report Screen | D | D | I | S | I |
| Frontend/Mobile Citizen Incident Tracking Screen | R | D | I | S | I |
| Frontend/Mobile Operator Dashboard (Incident Queue) | D | S | I | D | I |
| Frontend/Mobile Operator Live Map & Dispatch | D | S | I | D | I |
| Frontend/Mobile Rescue Staff Mission Screen | R | D | I | S | I |
| Frontend/Mobile Admin Back-office (User, Station, Vehicle) | S | R | I | D | I |
| Frontend/Mobile Notification & Profile Screens | R | D | I | S | I |

Table 7 \- Software Development

### **4.3 AI Module & Quality Assurance** {#4.3-ai-module-&-quality-assurance}

| Responsibility | HuyLQ (SE182082) | NghiaHM (SE182132) | TanNM (SE182211) | TinPT (SE182207) | HaoVH (SE182170) |
| :---- | :---: | :---: | :---: | :---: | :---: |
| Multi-VLM Prompt Engineering & Fine-Tuning | D | D | D | D | D |
| AI Evaluation Dataset Collection & Labeling | D | D | S | D | S |
| AI Model Benchmark Evaluation (TriageVL-3B vs. 3 CNNs & 3 Zero-shot VLMs) | D | S | S | S | S |
| AI Fallback & Resilience Policy (Polly) | S | I | D | I | D |
| Testing Unit Testing (xUnit) | S | S | D | S | D |
| Testing Integration Testing (API Flows) | S | S | D | S | D |
| Testing UI/UX Testing (Mobile & Web) | D | D | I | D | I |
| Testing Cross-testing & Bug Reports | D | D | D | D | D |
| Code Review & PR Approval | D | S | D | S | D |

Table 8 \- AI Module & Quality Assurance

### **4.4 Deployment & Infrastructure** {#4.4-deployment-&-infrastructure}

| Responsibility | HuyLQ (SE182082) | NghiaHM (SE182132) | TanNM (SE182211) | TinPT (SE182207) | HaoVH (SE182170) |
| :---- | :---: | :---: | :---: | :---: | :---: |
| Database Cloud Setup (Neon PostgreSQL) | S | I | D | I | D |
| Backend Dockerize & Deployment | S | I | D | I | D |
| Frontend/Mobile Build & Deployment | D | S | I | S | I |
| CI/CD Pipeline Configuration | S | I | D | I | S |
| Environment & Secret Management | D | I | S | I | S |

Table 9 \- Deployment & Infrastructure

## **5\. Project Communications** {#5.-project-communications}

| Communication Item | Who / Target | Purpose | When, Frequency | Type, Tool, Method(s) |
| :---- | :---- | :---- | :---- | :---- |
| Daily Standup | All 5 members | Daily progress report: What was done — What will be done today — Any blockers | Daily, 15-20 minutes (evening or morning) | Online — Discord voice channel |
| Sprint Planning | All 5 members | Assign tasks for the new sprint (1-2 weeks), estimate effort, set sprint goals | Start of each sprint (every 2 weeks) | Online — Google Meet \+ GitHub Projects |
| Sprint Review & Retrospective | All 5 members | Demo sprint results, review code, retro/lessons learned | End of each sprint | Online — Google Meet \+ Screen sharing |
| Backend ↔ Frontend Sync | All 5 members | Sync API contract (request/response format), handle integration issues | As needed (ad-hoc), at least once a week | Chat — Discord text channel (\#api-sync) |
| Code Review | All 5 members | Review Pull Request before merging into develop branch, ensure code quality | Whenever there is a new PR | Async — GitHub Pull Request reviews |
| Bug Report & Tracking | All 5 members | Log, categorize, and track bugs found during cross-testing | Continuous (when bugs are discovered) | Async — GitHub Issues (label: bug) |
| Task Assignment & Progress | All 5 members (HuyLQ lead) | Assign tasks, update status (To Do → In Progress → Done) | Continuous, daily review | Async — GitHub Projects board |
| Mentor Meeting | All 5 members \+ Instructor / Advisor | Report milestone progress, seek feedback, answer domain/technical queries | According to mentor schedule (usually every 1-2 weeks) | In person at FPT University or Google Meet |
| Document Collaboration | All 5 members | Co-author reports (SRS, Report, Slides), cross-review content | According to submission deadlines | Async — Google Docs / Google Slides (shared folder) |
| Emergency Escalation | HuyLQ (Leader) → All members | Urgent announcements: deadline changes, production bugs, major architectural decisions | Whenever necessary | Chat — Zalo group \+ Discord @everyone |
| Knowledge Sharing | All 5 members | Share study materials, technical articles, debugging experiences | As needed (ad-hoc) | Chat — Discord text channel (\#learning) |
| Release Communication | HuyLQ, TanNM | Announce new versions, changelogs, deployment instructions | Whenever releasing a new version | Async — Discord \#releases \+ GitHub Releases |

Table 10 \- Project Communications

## **6\. Configuration Management** {#6.-configuration-management}

### **6.1 Document Management** {#6.1-document-management}

All project documents (SRS, SDD, meeting minutes, reports, diagrams) are managed on Google Docs/Sheets/Slides, organized into a shared Google Drive folder structure grouped by report phase (Report 1-7) and by document type (Requirements, Design, Testing, Management). Each document follows a standardized naming convention: \<ReportNo\>\_\<DocumentName\> (e.g., Report2\_Project\_Management\_Plan).

Because documents are authored directly in Google Docs, version control is handled through Google Docs built-in Version History (File \> Version history), which automatically tracks every edit and allows the team to name and restore milestone versions. This is supplemented by a manual Record of Changes table at the beginning of each document, logging the date, change type (Added/Modified/Deleted), person in charge, and a brief change description, so reviewers can see what changed without digging through the full version history. At major milestones (e.g., submitted for review, approved by supervisor), the document is exported as PDF and archived in a dedicated Submitted/ subfolder to preserve an immutable snapshot. Access is restricted to project team members and the supervisor via Google Drive sharing permissions, with commenting enabled for the supervisor to provide feedback directly in-document.

### **6.2 Source Code Management** {#6.2-source-code-management}

Source code is managed using Git, hosted on GitHub, with a shared team repository. The team follows a simplified Git Flow branching strategy:

main \- stable, production-ready code only, protected from direct pushes.

develop \- integration branch for completed features before release.

feature/\<feature-name\> \- individual feature branches created from develop (e.g., feature/ai-hazard-classification, feature/live-map-dashboard).

All changes are merged via Pull Requests, requiring at least one team member's review and approval before merging into develop, to catch integration issues early and maintain code quality. Commit messages follow a consistent convention (\<type\>: \<short description\>, e.g., feat: add severity score display on live map) to keep the commit history traceable. GitHub Issues and Projects (Kanban board) are used to track tasks, link commits/PRs to specific work items, and monitor sprint progress.

### 

### 

### **6.3 Tools & Infrastructures** {#6.3-tools-&-infrastructures}

| Category | Tools / Infrastructure |
| :---- | :---- |
| Frontend (Web) | React \+ TypeScript, Vite, Tailwind CSS, React Router, Mapbox GL JS (live map, map drawing), Recharts (analytics), i18next (vi / en), SignalR JavaScript client, Axios |
| Mobile App | React Native with Expo (Citizen App & Staff App, iOS / Android), React Navigation, Leaflet (WebView), TanStack Query, Zustand, React Hook Form, i18next, Expo Location / Image Picker, AsyncStorage |
| Backend | C\# / ASP.NET Core 9 Web API, Entity Framework Core 9 (Npgsql \+ NetTopologySuite), SignalR (real-time live map & tracking), .NET BackgroundService workers with System.Threading.Channels (AI queue, Escalation Logic Engine, vehicle cool-down, hotspot cleanup, auto-expiry), FluentValidation, JWT Bearer & Google sign-in, BCrypt, Swagger / OpenAPI, QuestPDF (PDF reports) |
| Resilience | Polly via Microsoft.Extensions.Http.Resilience: standard resilience pipeline on the cloud AI fallback client (20 s per attempt, 3 exponential retries 1 s / 2 s / 4 s, 90 s total, circuit breaker opening for 30 s after 5 consecutive failures) |
| Database | PostgreSQL with PostGIS (Neon serverless in deployment, Docker for local development and tests) |
| AI Model Training | Vast.ai (RTX 5090\) & Kaggle Notebooks (Tesla T4) with PyTorch, Unsloth, TRL, and PEFT for 4-bit QLoRA fine-tuning of TriageVL-3B (Qwen2.5-VL-3B) and comparative benchmarking against 3 supervised CNNs (ResNet-50, EfficientNet-B0, YOLO11n-cls) and 3 zero-shot VLMs (Qwen2.5-VL-3B/7B, Qwen3-VL-32B) |
| AI Model Service | Python, FastAPI with Transformers / PEFT / bitsandbytes serving TriageVL-3B on a Kaggle Tesla T4 behind an ngrok tunnel; Qwen3-VL-32B via OpenRouter as cloud fallback; optional YOLO11 service; ONNX Runtime in the backend for the CNN models of the multi-model voting mode |
| External Services | Cloudinary (media storage), Firebase Cloud Messaging (push notifications) \[26\], OSRM (road routing and ETA, public server or self-hosted with Docker), Gmail SMTP / Brevo (email), Mapbox & OpenStreetMap (map tiles) |
| Deployment | Docker, Render (backend API), Vercel (web app), Neon (database), Kaggle \+ ngrok (AI service) |
| Testing | xUnit \+ Moq (backend unit tests), Vitest \+ Testing Library (web), Postman (API), k6 0.54.0 and a Node.js SignalR client (load and performance) |
| IDEs/Editors | Antigravity, Visual Studio Code |
| Diagramming | Draw.io |
| Documentation | Google Docs/Sheets/Slides |
| Version Control | GitHub (Source Codes), Google Drive (Documents) |

Table 11 \- Tools & Infrastructures

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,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>