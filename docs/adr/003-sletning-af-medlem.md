# ADR 003: Bookinger når et medlem slettes

**Status:** Besluttet (7. december 2026, jf. #12)

**Kontekst:** Når MemberService sletter et medlem (BR09), har medlemmet måske aktive bookinger, der optager pladser (BR11).

**Beslutning:** MemberService sender `MemberDeleted` via RabbitMQ. BookingService annullerer medlemmets bookinger på hold, der ikke er startet, med årsagen `MemberDeleted`, og frigiver pladserne. Bookinger på afholdte hold bevares som historik. Bookinger slettes aldrig, de får status `Cancelled`.

**Alternativer:** Slette bookingerne (fravalgt: historikken går tabt). Synkront kald fra MemberService til BookingService (fravalgt: tæt kobling, og sletningen fejler, hvis BookingService er nede).

**Konsekvenser:** Løs kobling, og pladser frigives, selv om BookingService var nede, da medlemmet blev slettet. Der går et kort øjeblik, før pladserne er ledige (eventual consistency). Samme besked kan komme to gange, så håndteringen skal tåle det (idempotens).
