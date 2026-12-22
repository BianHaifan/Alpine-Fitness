# Alpine Fitness

![Kotlin](https://img.shields.io/badge/Kotlin-2.4.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.12-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-2.10-1F88C0?logo=caddy&logoColor=white)

**Alpine Fitness** is a full-stack Android health and fitness management platform powered by **Kotlin / Jetpack Compose** and **Java 21 / Spring Boot**. It integrates multi-dimensional wellness tracking, multimodal AI food photo recognition, a streaming Hybrid-RAG & tool-calling AI Health Advisor, and coach-client training plan workflows.

---

## Tech Stack

### Overview

| Layer | Technologies |
| :--- | :--- |
| **Android Client** | Kotlin 2.4.0, Jetpack Compose (BOM `2025.12.01`), Material 3, Navigation Compose 2.9.8, ViewModel & `StateFlow` (MVVM), Android Gradle Plugin 9.0.0 (`minSdk 26`, `targetSdk 36`) |
| **Networking & Media (Android)** | Retrofit 3.0.0, Moshi 1.15.2, OkHttp (REST & SSE streaming), CameraX 1.6.1, Coil 3.5.0, Multiplatform Markdown Renderer |
| **On-Device Security & System** | Android Keystore (`AES-GCM` encrypted JWT session persistence), `AlarmManager` & `BroadcastReceiver` (`BOOT_COMPLETED` persistent local reminders) |
| **Backend API** | Java 21, Spring Boot 3.5.12 (Modular Monolith), Spring Web MVC (`SseEmitter`), Spring Data JPA / Hibernate, Jakarta Bean Validation, Spring Boot Actuator, Maven |
| **Authentication & Security** | Spring Security, OAuth2 Resource Server, Stateless HS256 JWT, BCrypt password hashing, Role-based access control (`CLIENT` / `COACH`) |
| **Database & Migrations** | MySQL 8.4, Flyway (22 versioned SQL migrations, `V1`–`V22`), Hibernate `ddl-auto=validate`, H2 (in-memory test database) |
| **AI, RAG & Agent Pipeline** | OpenAI-compatible Chat & Vision LLM APIs, `text-embedding-3-small` (512-dim embeddings), Hybrid RAG (MySQL JSON vector storage + in-memory cosine similarity + 30-day statistical anomaly detection), Custom Tool-Calling Agent Orchestrator with confirmation workflow |
| **Deployment & DevOps** | Multi-stage Docker builds (Temurin 21 JRE Alpine, non-root runtime), Docker Compose, Caddy 2.10 (auto-HTTPS, zstd/gzip, unbuffered SSE reverse proxy) |
| **Testing** | JUnit 4, `kotlinx-coroutines-test`, Spring Boot Test (`MockMvc` / H2) |

---

## System Architecture

```text
┌─────────────────────────────────────┐
│       Android App (Kotlin)          │
│  Jetpack Compose · MVVM · CameraX   │
│  Retrofit/Moshi · Keystore AES-GCM  │
└──────────────────┬──────────────────┘
                   │ HTTPS / JSON + JWT + SSE
                   ▼
┌─────────────────────────────────────┐
│        Caddy 2.10 Reverse Proxy     │
│   Auto TLS · Unbuffered SSE Stream  │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────────┐
│          Spring Boot 3.5 Modular Monolith (Java 21)      │
│  auth · onboarding · tracker · food · plan · chat        │
│  advisor (Hybrid RAG + Tool-Calling Agent + SseEmitter)  │
└───────────────┬──────────────────────────┬───────────────┘
                │                          │ Backend-Only Keys
                ▼                          ▼
┌───────────────────────────┐  ┌───────────────────────────┐
│   MySQL 8.4 + Flyway      │  │   External AI Providers   │
│  Relational Data + JSON   │  │  Chat LLM · Vision LLM ·  │
│  512-dim Vector Storage   │  │  Embedding API            │
└───────────────────────────┘  └───────────────────────────┘
```

### Architectural Highlights

- **Modular Monolith Backend**: Clean domain boundaries across `auth`, `onboarding`, `tracker`, `food`, `plan`, `chat`, `advisor`, and `common` packages, enforcing server-side JWT ownership checks so the client never supplies or spoofs `userId`.
- **Hybrid RAG + Streaming AI Agent**:
  - **Semantic + Structured Retrieval**: Incrementally generates weekly reports, monthly reports, and conversation summaries, embeds them into 512-dim vectors (`text-embedding-3-small`) stored in MySQL `JSON` columns, and combines Top-K cosine similarity search with 30-day tracker aggregations and ±2σ anomaly detection. Includes silent graceful degradation when embedding services are unavailable.
  - **Tool-Calling Agent**: Custom `AiAgentOrchestrator` with `ToolRegistry` and `ToolConfirmationRegistry` supporting 7 tools (querying/updating profile and CRUD on tracker/food entries), streamed over Server-Sent Events (`SseEmitter`) with Caddy `flush_interval -1`.
- **Multimodal Food Recognition**: Android `CameraX` captures meal photos and uploads them to the backend Vision LLM pipeline for dish identification, portion estimation, and macronutrient calculation with a user review-before-save flow.
- **Security by Design**: API keys for LLM/Embedding providers remain strictly server-side; Android encrypts persisted JWT sessions using non-exportable Android Keystore `AES-GCM` keys; release builds enforce HTTPS (`usesCleartextTraffic="false"`).

---

## Core Features

- **7 Health Trackers**: Food, Weight (BMI, body fat, goal trajectory), Workout (31 activities across 9 categories with calorie estimation), Steps, Water, Sleep, and Medication — unified under a global date picker with 7-day trend charts.
- **AI Food Photo Analysis & Nutrition Catalog**: CameraX photo capture for AI macro estimation alongside a searchable bilingual food catalog.
- **AI Health Advisor**: Multi-session Markdown-rendered streaming chat with personalized RAG context and executable agent tools.
- **Coach & Training Plans**: Role-based workflows where coaches publish multimedia workout plans (images/videos) and communicate with subscribed clients via in-app messaging.
- **Health Profile & Reminders**: BMR, target heart-rate zone, BMI scale, and reboot-persistent local notifications for daily check-ins and sleep/wake schedules.

---
