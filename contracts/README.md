# FitLife Digital – Servicekontrakter (v0.1.0)

Kontrakterne er skrevet **contract-first**: de er afledt direkte af DDD-analysen (bounded contexts, ubiquitous language og BR01–BR11), *før* servicesene implementeres. På den måde kan alle i gruppen udvikle parallelt og bygge Postman-mocks ud fra de samme filer.

> Status: **v0.1.0**. Designbeslutningerne nederst er besluttet af gruppen (issue #12) og dokumenteret som ADR'er i `docs/adr/`.

## Indhold

| Fil | Service | Bounded context | Type |
|---|---|---|---|
| `openapi/auth-service.yaml` | AuthService | Identity (generisk) | OpenAPI 3.1 |
| `openapi/member-service.yaml` | MemberService | Membership (støttende) | OpenAPI 3.1 |
| `openapi/class-service.yaml` | ClassService | Class Management (støttende) | OpenAPI 3.1 |
| `openapi/booking-service.yaml` | BookingService | Booking (kerne) | OpenAPI 3.1 |
| `events/member-deleted.v1.schema.json` | MemberService → BookingService | – | JSON Schema 2020-12 |
| `events/examples/member-deleted.example.json` | Eksempelbesked | – | JSON |

## Kommunikation (context map)

| Udbyder | Forbruger | Kanal | Endpoint / hændelse | Regel |
|---|---|---|---|---|
| AuthService | Alle services | JWT (valideres lokalt) | `POST /api/auth/login` | BR01 |
| MemberService | BookingService | REST (synkron) | `GET /api/members/{id}/membership` | BR02 |
| ClassService | BookingService | REST (synkron) | `GET /api/classes/{id}` | BR03, BR07 |
| MemberService | BookingService | RabbitMQ (asynkron) | `MemberDeleted` på `fitlife.members` / `member.deleted` | BR11 |
| BookingService | UI | REST | `GET /api/bookings/classes/{id}/availability` | BR04, BR10 |

## Fælles konventioner

- **Gateway:** Nginx på `http://localhost:8080` med præfiks per service: `/auth`, `/members`, `/classes`, `/bookings`.
- **Sti:** alle endpoints ligger under `/api/...` med små bogstaver og flertal (`/api/classes`).
- **Id'er:** MongoDB ObjectId som 24 tegns hex-streng.
- **Tidspunkter:** ISO 8601 med tidszone (`2026-12-10T17:00:00+01:00`). Gemmes i UTC.
- **Sikkerhed:** alle endpoints kræver `Authorization: Bearer <JWT>`, undtagen `POST /api/auth/login` og `GET /health`.
- **Roller:** `Member`, `Trainer`, `Admin`.
- **Statuskoder:** `200` hent/opdater · `201` oprettet (med `Location`-header) · `204` slettet · `400` validering · `401` ikke logget ind · `403` ingen adgang · `404` findes ikke · `409` forretningsregel brudt · `503` afhængighed nede.
- **Fejl:** altid i ProblemDetails-format (RFC 9457, standard i ASP.NET Core) med et ekstra felt `code`, fx `CLASS_FULL`. UI og Postman-tests tjekker `code` frem for teksten.
  - Bemærk: i kontrakterne står fejlsvar som `application/json`, fordi Postmans OpenAPI-validator ikke accepterer `application/problem+json`. ASP.NET sender i praksis `Content-Type: application/problem+json`, men indholdet er det samme JSON. Postman-tests skal derfor tjekke body og ikke den præcise content-type.
- **Health:** alle services har `GET /health` til Nginx og overvågning.

## Fejlkoder koblet til forretningsreglerne

| Regel | Situation | HTTP | `code` |
|---|---|---|---|
| BR01 | Ikke logget ind | 401 | – |
| BR02 | Medlemskab ikke aktivt | 403 | `MEMBERSHIP_INACTIVE` |
| BR03 | Holdet findes ikke | 404 | `CLASS_NOT_FOUND` |
| BR04 / BR10 | Holdet er fuldt | 409 | `CLASS_FULL` |
| BR05 | Allerede booket | 409 | `ALREADY_BOOKED` |
| BR06 / BR07 | Holdet er startet | 409 | `CLASS_STARTED` |
| BR08 / BR09 | Ikke Admin | 403 | – |

Tabellen kan bruges direkte som grundlag for Postman-testenes edge cases.

## Versionering

Kontrakterne følger **semantisk versionering** (M8.02):
- **MAJOR** – breaking change (felt fjernet/omdøbt, ny påkrævet parameter)
- **MINOR** – nyt valgfrit felt eller nyt endpoint
- **PATCH** – rettelse i beskrivelser eller eksempler

Under `1.0.0` må kontrakterne ændre sig frit. Vi sætter `1.0.0` ved kodefrys (uge 51).

## Designbeslutninger (besluttet i issue #12)

1. **Aktivt medlemskab er påkrævet for at booke** (BR02). Status `Paused` og `Cancelled` afvises.
2. **Afmelding er tilladt indtil holdet starter** (BR06). Ingen frist før start.
3. **Når et medlem slettes**, får dets aktive bookinger på hold, der ikke er startet, status `Cancelled` med `cancellationReason = MemberDeleted`. Bookinger slettes ikke, så historikken bevares. Se [ADR 003](../docs/adr/003-sletning-af-medlem.md).
4. **Kapacitet:** ClassService ejer `capacity`. BookingService ejer `bookedCount` og ledige pladser. Se [ADR 001](../docs/adr/001-ejerskab-af-kapacitet.md).
5. **Samtidige bookinger** håndteres i BookingService med én atomisk MongoDB-operation (kun hvis `bookedCount < capacity`) og et unikt index på `{memberId, classId}` for aktive bookinger. Se [ADR 002](../docs/adr/002-samtidige-bookinger.md).
6. **Trænerfunktionalitet** er begrænset til at se deltagerlister. `trainerName` er bare tekst på holdet.
7. **Kobling mellem login og medlem:** Admin opretter først medlemmet i MemberService og derefter login i AuthService med `memberId`. Tokenet bærer `memberId` som claim.

## Sådan bruges filerne

- **Se dem:** indsæt en YAML-fil på <https://editor.swagger.io>, eller åbn den i Rider/VS Code med en OpenAPI-plugin.
- **Postman:** *Import* → vælg YAML-filen. Det giver en collection med alle endpoints, og *Mock servers* → *Create* giver en mock til integrationstest, før servicen findes.
- **I .NET:** brug kontrakten som tjekliste, når I skriver controllers og DTO'er. Den genererede `/openapi/v1.json` (`MapOpenApi()`) kan sammenlignes med kontrakten.
