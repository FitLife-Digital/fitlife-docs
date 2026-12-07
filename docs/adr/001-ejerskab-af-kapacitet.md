# ADR 001: Ejerskab af kapacitet

**Status:** Besluttet (7. december 2026, jf. #12)

**Kontekst:** Både ClassService og BookingService har brug for at kende et holds kapacitet. Hvis begge ejer tallet, kan de komme ud af trit.

**Beslutning:** ClassService ejer holdets maksimale kapacitet (`capacity`). BookingService ejer antallet af optagne pladser (`bookedCount`) og beregner ledige pladser. En admin kan ikke sænke kapaciteten til under antallet af aktive bookinger (`409 CAPACITY_BELOW_BOOKINGS`).

**Alternativer:** ClassService tæller også bookinger (fravalgt: så kender ClassService til bookinger, og grænsen mellem bounded contexts brydes). Delt database (fravalgt: strider mod database per service).

**Konsekvenser:** Klar ansvarsfordeling. UI skal kalde to services for at vise "8 ledige pladser", og ClassService skal spørge BookingService, før kapaciteten sænkes.
