# 5.1 Design Overview

The AI-based traffic violation detection system is designed using a layered, modular, and scalable architecture that integrates computer
vision with modern web application development. The architecture follows a microservices-friendly structure, separating the frontend, 
backend, AI model, and database for maintainability and scalability.

# 5.2 High-Level Architecture

        +------------------------+
        |  User (Admin/Officer) |
        +-----------+------------+
                    |
                    v
        +-----------+------------+
        |     Angular Frontend   |
        +-----------+------------+
                    |
                    v
        +-----------+------------+
        |   .NET Core Backend    |
        +-----------+------------+
              |              |
              v              v
        +-----------+------------+
        |   SQL Server (db)     |
        +-----------+------------+
                    ^
                    |
        +-----------+------------+
        |   .NET Backend API     |
        +-----------+------------+
                    |
                    v
        +-----------+------------+
        | FastAPI ml-service     |
        | YOLOv8 + ByteTrack     |
        | + Rule Engine          |
        +-----------+------------+


# 5.3 Component Breakdown

#### 5.3.1. Frontend (Angular)

a) Upload .mp4 videos

b) Display detection results (images, timestamps)

c) Filter by date/type/location

d) Export violations report as PDF/CSV

e) Calls APIs hosted by .NET backend

#### 5.3.2. Backend (.NET Core API)

a) Handles user authentication and session management

b) Accepts uploaded video and stores metadata

c) Enqueues a **ProcessingJob** and passes the **on-disk video path** + **camera profile** to ML (decode/stride happens inside **ml-service** via OpenCV, not in C#)

d) Calls ML microservice via HTTP (`MlAnalysisClient`) and persists returned violations

e) Saves violations to SQL Server

f) Sends results to frontend for rendering

#### 5.3.3. ML Microservice (`ml-service/` — FastAPI)

a) Receives video or frame batches from backend

b) Runs **YOLOv8** detection + **ByteTrack** tracking (`model.track`)

c) **RuleEngine** evaluates: wrong-direction, helmet, speed, accident heuristics (see Chapter 8–9)

d) Returns violation-centric JSON (type, confidence, track id, bbox, frame index)

e) Docker image; optional GPU; weights in volume `ml-models`

#### 5.3.4. Database (SQL Server)

Stores:

a) User credentials

b) Uploaded video metadata

c) Detection logs (video ID, frame timestamp, violation type)

d) Image paths for detected violations

e) Report exports log 

# 5.4 Data Flow Diagram (Simplified)

This section explains the flow of data through various components of the system — from video input to violation output on the dashboard.

**Implemented in code (MVP):** officer **uploads an `.mp4` file** via Angular → .NET stores file + metadata → background worker calls **ml-service** → violations persist to SQL → dashboard reads APIs.

**Live CCTV / RTSP:** described in the SRS as a **future option** only. There is **no** RTSP ingest worker, stream URL config, or live pipeline in this repository. A future design would use a dedicated ingest service (e.g. FFmpeg/GStreamer reading `rtsp://…`), chunk or roll segments to object storage, then reuse the same `ProcessingJobs` → ML path as uploaded files.

##### Step-by-Step Flow Description

a) Video Upload

A user (e.g., traffic officer or admin) uploads a video containing potential traffic violations via the Angular web interface.

b) Request to Backend

The video is sent to the .NET Core backend using a secure HTTP POST request.

c) Orchestration (not frame decode in C#)

The **ProcessingJobWorker** loads the pending job, resolves `Videos.StoragePath`, maps **CameraProfiles** to ML JSON, and POSTs the file to **ml-service**.

d) ML Service (decode + inference)

**FastAPI** opens the video with **OpenCV**, applies **frame stride**, runs **YOLOv8 + ByteTrack**, applies the **rule engine**, writes **annotated JPEG** paths, and returns violation DTOs.

e) Violation Detection

The ML service processes each frame to detect wrong-direction driving or other violations and returns a list of results with bounding box data, object labels, and confidence scores.

f) Save to Database

Backend stores the violation results (timestamp, frame reference, type of violation) into a SQL Server database.

g) Display on Dashboard

Frontend fetches the results and displays them in a dashboard with violation counts, thumbnails, and downloadable reports.



    +-----------------------------+
    |     User uploads video      |
    +-------------+---------------+
                  |
                  v
    +-------------+---------------+
    |           Frontend          |
    +-------------+---------------+
                  |
                  v
    +-------------+---------------+
    |         Backend API         |
    | (upload, job, persist)      |
    +-------------+---------------+
                  |
                  v
    +-------------+---------------+
    | ml-service: OpenCV decode   |
    | YOLOv8+ByteTrack            |
    | RuleEngine → Violations    |
    +-------------+---------------+
                  |
                  v
    +-------------+---------------+
    |     Store to SQL Server     |
    +-------------+---------------+
                  |
                  v
    +-----------------------------+
    | Show on Angular Dashboard   |
    +-----------------------------+

# 5.5 Technology Stack Summary
| Layer      | Technologies Used                         |
| ---------- | ----------------------------------------- |
| Frontend   | Angular, TypeScript, SCSS                 |
| Backend    | .NET Core 6+, Web API, C#                 |
| AI Service | Python, FastAPI, YOLOv8, OpenCV           |
| Database   | SQL Server                                |
| DevOps     | Docker Compose, GitHub Actions (planned), Azure (future) |

# 5.6 Folder Structure 

```text
AI-Incident-Detection-SmartCity/
├── frontend/             → Angular application (UI)
├── backend/              → .NET Core Web API (business logic, API)
├── ml-service/           → FastAPI + YOLOv8 model (AI detection)
├── docs/                 → SRS (Chapters 1–9 + roadmap)
├── database/             → schema.sql, seeds, README
├── docker-compose.yml
├── .env.example
└── README.md
```

# 5.7 Key Design Principles
| Principle       | Application in Project                                   |
| --------------- | -------------------------------------------------------- |
| Modularity      | Frontend, backend, and ML are decoupled                  |
| Reusability     | YOLOv8 detection logic is stateless and reusable         |
| Scalability     | Stateless ML + queue-ready jobs; live RTSP is a documented extension, not implemented in MVP |
| Maintainability | Each component can be updated independently              |
| Security        | Token-based authentication, no public endpoints          |

# 5.8 Data Flow Diagram (DFD) – Level 1

This explains how data moves through the system.

```
           +------------------------+
           |  User (Admin/Officer) |
           +-----------+------------+
                       |
                       v
           +-----------+------------+
           |     Angular Frontend   |
           +-----------+------------+
                       |
                       v
           +-----------+------------+
           | .NET Core Backend API  |
           | (upload, jobs, SQL)    |
           +-----------+------------+
                       |
                       v
           +-------------------------+
           |  ML API (YOLOv8 - AI)   |
           | OpenCV decode in Python |
           +-------------------------+
                       |
                       v
             +---------------------+
             |   SQL Server DB     |
             +---------------------+
                       |
                       v
           +-------------------------+
           | Angular Dashboard View  |
           +-------------------------+
```

# 5.9 Entity Relationship Diagram (ERD)

This ERD matches **`database/schema.sql`** and **EF Core entities** in the shipped MVP (not the older conceptual “Uploads / ML_Detection_Results” sketch).

**Why the old diagram looked broken:** `Videos` floated alone because the legacy model used a separate **Uploads** table with `video_id (FK)` but never drew the line to **Videos**. In the **implemented** schema, **upload = row in `Videos`**—there is no `Uploads` table. ML outputs are stored on **`Violations`** (`BboxJson`, `FrameIndex`, `TrackId`, …), not a child `ML_Detection_Results` table.

```
+----------------------+       +---------------------------+
| Users                |       | CameraProfiles            |
+----------------------+       +---------------------------+
| Id (PK)              |       | Id (PK)                   |
| Email (UQ)           |       | Name                      |
| PasswordHash         |       | AllowedDirectionDeg       |
| DisplayName          |       | SpeedLimitKmh             |
| Role                 |       | MetersPerPixel            |
| CreatedAtUtc         |       | RoiPolygonJson            |
+----------+-----------+       +-------------+-------------+
           |                                 |
           | 1                          0..1 |
           | *                                 |
           v                                   v
+----------------------+       +---------------------------+
| Videos               |       | (optional FK)               |
+----------------------+       +---------------------------+
| Id (PK)              |
| UserId (FK) --------►| Users
| CameraProfileId (FK)►| CameraProfiles
| Title, FileName      |
| StoragePath          |  ← file on disk / Docker volume
| DurationSeconds      |
| UploadedAtUtc        |
+----------+-----------+
           |
           | 1
           | *
           v
+----------------------+
| ProcessingJobs       |
+----------------------+
| Id (PK)              |
| VideoId (FK)         |
| Status               |  Pending | Running | Completed | Failed
| StartedAtUtc         |
| CompletedAtUtc       |
| ErrorMessage         |
| CreatedAtUtc         |
+----------+-----------+
           |
           | 1
           | *
           v
+----------------------+
| Violations           |
+----------------------+
| Id (PK, BIGINT)      |
| VideoId (FK)         |
| ProcessingJobId (FK) |
| ViolationType (CHK)  |
| Confidence           |
| DetectedAtUtc        |
| FrameIndex           |
| FrameTimeSeconds     |
| TrackId              |
| ObjectClass          |
| BboxJson             |  ← detection box + rule output metadata
| FrameImagePath       |  ← annotated .jpg on snapshots volume
| Severity             |
+----------------------+
```

### 5.9.1 How to explain the ERD (3–4 YOE interview)

| Entity | Purpose | Senior follow-ups you should answer |
|--------|---------|-------------------------------------|
| **Users** | Identity + RBAC (`Admin`, `TrafficOfficer`); bcrypt hash only. | Why unique email? How do APIs scope data? → JWT `sub` → `Videos.UserId` → `Violations`. |
| **CameraProfiles** | **Calibration / location proxy** for rules: travel direction, speed limit, meters-per-pixel, ROI polygon JSON passed to ML. | Why not embed in video row only? Reuse profile across uploads; admin CRUD without re-uploading. |
| **Videos** | **System of record for an ingest event**: who uploaded, which profile, where file lives (`StoragePath`), not the bytes in SQL. | Blob vs path? Index `(UserId, UploadedAtUtc)` for “my recent uploads”. CASCADE deletes violations when video removed. |
| **ProcessingJobs** | **Async boundary** between fast HTTP upload and slow ML; explicit state machine for retries and UX polling. | Why not synchronous ML in controller? Timeouts, isolation, horizontal workers later. Idempotency gaps (duplicate uploads) — honest MVP limit. |
| **Violations** | **Business facts** produced by rules engine: type constrained by CHECK, confidence, evidence path, optional severity. | Why BIGINT PK? High insert volume. Why both `FrameTimeSeconds` and `DetectedAtUtc`? In-clip time vs job completion time. |

**Cardinality narrative:** One **user** owns many **videos**. Each **video** may reference one **camera profile** (optional FK). Each **video** has one or more **processing jobs** (typically one per upload). Each **job** produces zero or many **violations**; violations also reference **video** directly for query performance (`IX_Violations_VideoId`, `IX_Violations_Type_DetectedAt`).

**What we deliberately did *not* normalize:** separate `ML_Detection_Results` table—each violation row already stores bbox JSON, frame index, track id, and snapshot path, which is enough for dashboard + CSV at MVP scale.

### 5.9.2 DFD Level 1 — how to explain it

| Box | Role |
|-----|------|
| **Angular Frontend** | Authentication, upload multipart, poll `ProcessingJobs`, list/filter violations, JWT blob snapshots. |
| **.NET Backend API** | Transactional orchestration: auth, ingest, worker, REST to ML, SQL persistence, static snapshot route. |
| **ML API** | CPU/GPU inference microservice; **stateless**; no direct SQL. |
| **SQL Server** | ACID source of truth; constraints enforce violation types and job status. |

**Senior question:** “Where is the queue?” → In-process `ProcessingJobWorker` polling `Pending` rows; production would be Redis/SQS with same schema.

### 5.9.3 Component diagram — how to explain it

- **Angular**: standalone components, lazy routes, `authInterceptor`, no token on `<img>` for snapshots.
- **API controllers**: `auth`, `videos`, `processing-jobs`, `violations` (+ summary/export), `camera-profiles`, `snapshots`.
- **Services**: `VideoIngestService`, `ProcessingJobProcessor`, `MlAnalysisClient`, hosted worker.
- **ML**: `VideoAnalyzer` pipeline—OpenCV read → YOLO track → `RuleEngine` plugins.
- **Database**: tables above; `schema.sql` applied outside EF migrations in docs workflow.

### 5.9.4 Live CCTV — what to say honestly

| Question | Answer |
|----------|--------|
| Is it built? | **No** in this repo. |
| What exists? | File upload path only (`VideosController` multipart, disk storage, job worker). |
| How would you add it? | RTSP ingest worker → short segment files or shared buffer → same `Videos` + `ProcessingJobs` → same ML contract; optional `SourceType = Upload \| Rtsp` column; back-pressure and retention policy. |

# 5.10  Component Diagram

Breakdown of system components and services:

```
               +----------------------------+
               |    Angular Frontend        |
               |----------------------------|
               | UI Components              |
               | - Upload Video             |
               | - Dashboard                |
               | - Reports                  |
               +----------------------------+
                         |
                         v
               +----------------------------+
               | .NET Core Backend API      |
               |----------------------------|
               | Controllers                |
               | - Video Upload             |
               | - Fetch Violations         |
               | Services                   |
               | - Job worker / ML client   |
               | - DB Interaction           |
               +----------------------------+
                     |             |
         +-----------+             +-------------+
         v                                         v
+--------------------------+        +------------------------------+
|   SQL Server Database    |        |   FastAPI ML Microservice    |
|--------------------------|        |------------------------------|
| Users, CameraProfiles    |        | YOLOv8 Detection Pipeline    |
| Videos, ProcessingJobs   |        | - OpenCV decode + stride     |
| Violations               |        | - Track + RuleEngine         |
+--------------------------+        | - Return Violations (JSON)   |
                                    +------------------------------+
```







