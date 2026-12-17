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
flowchart LR
    UI[FitLifeFrontend<br/>Blazor WASM / Nginx]
    GW[Nginx Reverse Proxy]

    AUTH[AuthService]
    MEM[MemberService]
    CLS[ClassService]
    BOOK[BookingService]

    RMQ[(RabbitMQ<br/>fitlife.members)]
    VAULT[(HashiCorp Vault<br/>secret/jwt, secret/mongodb)]
    LOKI[(Loki<br/>http://loki:3100)]

    ADB[(AuthDb)]
    MDB[(MemberDb)]
    CDB[(ClassDb)]
    BDB[(BookingDb)]

    UI --> GW
    GW --> AUTH
    GW --> MEM
    GW --> CLS
    GW --> BOOK

    AUTH -- "GET /api/members/{id}<br/>(Bearer forward)" --> MEM
    BOOK -- "GET /api/members/{id}/membership<br/>(BR02, Bearer forward)" --> MEM
    BOOK -- "GET /api/classes/{id}<br/>(BR03, BR07, Bearer forward)" --> CLS

    MEM -. "publish: member.deleted" .-> RMQ
    RMQ -. "queue: booking.member-deleted<br/>(BR11)" .-> BOOK

    AUTH --> ADB
    MEM --> MDB
    CLS --> CDB
    BOOK --> BDB

    VAULT -. "JWT issuer/secret & DB creds" .-> AUTH
    VAULT -.-> CLS
    VAULT -.-> BOOK

    AUTH -. "NLog" .-> LOKI
    CLS -. "NLog" .-> LOKI
    BOOK -. "NLog" .-> LOKI
