# FitLife Digital – Dokumentation (`fitlife-docs`)

Fælles dokumentationsrepo for **FitLife Digital** (PoC med microservice-arkitektur). Her samles servicekontrakter (contract-first), event-skemaer og arkitekturbeslutninger (ADR'er), så alle services og frontend kan udvikles parallelt mod samme aftaler.

> **Status:** Kontrakterne er i version `v0.1.0` (semantisk versionering, M8.02). Målet er `1.0.0` ved kodefrys i uge 51.

---

## Indhold i dette repository

| Sti | Beskrivelse |
|---|---|
| [`contracts/README.md`](contracts/README.md) | Fælles API-konventioner, context map, fejlkoder (BR01–BR11) og designbeslutninger |
| [`contracts/openapi/auth-service.yaml`](contracts/openapi/auth-service.yaml) | OpenAPI 3.1-kontrakt for AuthService |
| [`contracts/openapi/member-service.yaml`](contracts/openapi/member-service.yaml) | OpenAPI 3.1-kontrakt for MemberService |
| [`contracts/openapi/class-service.yaml`](contracts/openapi/class-service.yaml) | OpenAPI 3.1-kontrakt for ClassService |
| [`contracts/openapi/booking-service.yaml`](contracts/openapi/booking-service.yaml) | OpenAPI 3.1-kontrakt for BookingService |
| [`contracts/events/member-deleted.v1.schema.json`](contracts/events/member-deleted.v1.schema.json) | JSON Schema 2020-12 for `MemberDeleted`-eventet |
| [`contracts/events/examples/member-deleted.example.json`](contracts/events/examples/member-deleted.example.json) | Eksempelpayload til `MemberDeleted` |
| [`docs/adr/001-ejerskab-af-kapacitet.md`](docs/adr/001-ejerskab-af-kapacitet.md) | ADR 001: Ejerskab af holdkapacitet og ledige pladser |
| [`docs/adr/002-samtidige-bookinger.md`](docs/adr/002-samtidige-bookinger.md) | ADR 002: Håndtering af overbooking og dobbeltbooking i MongoDB |
| [`docs/adr/003-sletning-af-medlem.md`](docs/adr/003-sletning-af-medlem.md) | ADR 003: Annullering af bookinger ved sletning af medlem via RabbitMQ |

---

## Services og repositories

| Service | Bounded context | Ansvar | Stack | Lokal port (`launchSettings`) | Container-port | Database |
|---|---|---|---|---|---|---|
| **AuthService** | Identity (generisk) | Login, brugeradministration (`Member`, `Trainer`, `Admin`) og udstedelse af HS256 JWT-tokens (60 min.). Seeder evt. initial Admin ved opstart. | .NET 10 Web API, MongoDB, BCrypt, VaultSharp, NLog/Loki | `5279` (`https: 7242`) | `8080` | `AuthDb` (`users`) |
| **MemberService** | Membership (støttende) | Medlemmer og medlemskabsstatus (`Active`, `Paused`, `Cancelled`). Publicerer `MemberDeleted` på RabbitMQ. *(Kun dokumenteret via kontrakt)* | Dokumenteret som MongoDB + RabbitMQ | Kontrakt: `5002` *(dev i BookingService: `5298`)* | – | Egen MongoDB |
| **ClassService** | Class Management (støttende) | Hold, `TimeSlot` og maksimal kapacitet (`capacity`: 1–200). Kender ikke til bookinger. | .NET 10 Web API, MongoDB, VaultSharp, NLog/Loki | `5062` (`https: 7021`) | `8080` | MongoDB (`classes`) |
| **BookingService** | Booking (kerne) | Bookinger, afmeldinger, ledige pladser (`classSeats`) og deltagerlister. Forbruger `MemberDeleted`. | .NET 10 Web API, MongoDB, RabbitMQ.Client, VaultSharp, NLog/Loki | `5179` (`https: 7099`) | `8080` | `BookingDb` (`bookings`, `classSeats`) |
| **FitLifeFrontend** | UI | Holdplan, login, mine bookinger/medlemskab, træneroversigt (samt `Admin`-side). | Blazor WebAssembly (.NET 10), Nginx (`nginx:alpine`) | `5009` (`https: 7192`) | `80` | – |

---

## Arkitektur og kommunikation

```mermaid
flowchart TD
    %% Styling: fuldt optrukket = verificeret i kode, stiplet = kun kontrakt/antaget
    classDef verified fill:#eef6ff,stroke:#2563eb,stroke-width:1.5px,color:#0f172a
    classDef unverified fill:#f8fafc,stroke:#64748b,stroke-width:1.5px,stroke-dasharray: 5 5,color:#334155
    classDef db fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px,color:#0f172a
    classDef dbUnverified fill:#f8fafc,stroke:#16a34a,stroke-width:1.5px,stroke-dasharray: 5 5,color:#334155
    classDef broker fill:#fff7ed,stroke:#ea580c,stroke-width:1.5px,color:#0f172a
    classDef infra fill:#fefce8,stroke:#ca8a04,stroke-width:1.5px,color:#0f172a

    subgraph CLIENT["Klient & Adgang"]
        UI["FitLifeFrontend<br/>Blazor WASM / Nginx (:80)"]:::verified
        GW["Nginx Reverse Proxy<br/>(antaget – config ikke i eksport)"]:::unverified
    end

    subgraph SERVICES["Microservices (.NET 10 Web API)"]
        AUTH["AuthService<br/>Identity · port 5279 / :8080"]:::verified
        BOOK["BookingService<br/>Booking · port 5179 / :8080"]:::verified
        CLS["ClassService<br/>Class Mgmt · port 5062 / :8080"]:::verified
        MEM["MemberService<br/>Membership · kun kontrakt/ADR"]:::unverified
    end

    subgraph MSG["Event Bus (asynkron)"]
        RMQ[["RabbitMQ<br/>exchange: fitlife.members (topic)<br/>queue: booking.member-deleted"]]:::broker
    end

    subgraph DATA["Databaser (MongoDB)"]
        ADB[("AuthDb<br/>users")]:::db
        BDB[("BookingDb<br/>bookings, classSeats")]:::db
        CDB[("MongoDB (ClassService)<br/>classes · DB via env var")]:::db
        MDB[("MemberDb<br/>(kontrakt)")]:::dbUnverified
    end

    subgraph PLATFORM["Secrets & Logging"]
        VAULT[("HashiCorp Vault<br/>secret/jwt · secret/mongodb")]:::infra
        LOKI[("Loki<br/>http://loki:3100")]:::infra
    end

    %% Klient -> Gateway -> Services
    UI -->|"HTTP / Bearer JWT"| GW
    GW --> AUTH
    GW --> BOOK
    GW --> CLS
    GW --> MEM

    %% Synkrone service-kald (Bearer forward)
    AUTH -->|"GET /api/members/{id}"| MEM
    BOOK -->|"GET /api/classes/{id} (BR03, BR07)"| CLS
    BOOK -->|"GET /api/members/{id}/membership (BR02)"| MEM

    %% Asynkront event-flow (BR09, BR11, ADR 003)
    MEM -.->|"publish: member.deleted"| RMQ
    RMQ -.->|"deliver (manuel ack, prefetch 1)"| BOOK

    %% Databaseforbindelser
    AUTH -->|"via env var"| ADB
    BOOK -->|"via Vault (fallback: env)"| BDB
    CLS -->|"via env var"| CDB
    MEM --> MDB

    %% Vault
    AUTH -->|"hent secret/jwt"| VAULT
    CLS -->|"hent secret/jwt"| VAULT
    BOOK -->|"hent secret/jwt + secret/mongodb"| VAULT

    %% Logging (NLog)
    AUTH -->|"NLog"| LOKI
    CLS -->|"NLog"| LOKI
    BOOK -->|"NLog"| LOKI

