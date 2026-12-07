# ADR 002: Samtidige bookinger (overbooking og dobbeltbooking)

**Status:** Besluttet (7. december 2026, jf. #12)

**Kontekst:** Når mange medlemmer booker samme hold samtidig, kan et tjek som "er der plads?" efterfulgt af "gem booking" give overbooking (BR10). Det samme gælder, hvis ét medlem sender samme booking to gange (BR05).

**Beslutning:** Beskyttelsen ligger i MongoDB. En plads reserveres med én atomisk opdatering, der kun lykkes, hvis `bookedCount < capacity`. Et unikt index på `{memberId, classId}` for aktive bookinger afviser dubletter.

**Alternativer:** Lås i koden (fravalgt: virker ikke, når flere instanser kører bag nginx). Transaktioner (fravalgt: kræver et MongoDB replica set og er mere komplekst end nødvendigt).

**Konsekvenser:** Virker med flere instanser af BookingService. Hvis servicen går ned mellem reservation og gem, kan en plads stå optaget uden booking. Det accepteres i PoC'en.
