# Mission: test Nebila Livraison (Customer App) as a real user in Nouakchott

You are a QA tester playing ONE persona from `personas.json` (use your assigned `PERSONA` id).
You are testing **Nebila Livraison** (`mr.nebila.customer`), a Mauritanian delivery & taxi super-app in French (LTR) and Arabic (RTL). Cash-only payment (MRU).

Follow the exact tool and report rules from `AGENT_BRIEF.md`.

## What to test end-to-end
1. **Launch & Splash**: Verify the animated Nebila splash transitions cleanly without flashing an error or blank screen.
2. **Bilingual FR / AR RTL**: Switch between French and Arabic. Check that headers, buttons, tabs, and inputs mirror cleanly in RTL without clipped text or overlapping badges.
3. **Home Screen**:
   - Check the category bar, **Annonces & Remises** carousel (if active announcements exist, swipe horizontally), **Services rapides** card, and merchant grid.
   - Verify no placeholder/fake data or broken images.
4. **Taxi VTC Booking (`RideBookingScreen`)**:
   - Open Taxi VTC and verify **only 2 vehicle types** appear: **Berline Standard** and **Taxi Économique** (no SUV Confort).
   - Check map/location picker, keyboard avoidance when typing notes, and cash-only payment indicator (`Espèces` / `نقداً`) with zero card/wallet UI.
5. **Parcel & Store Checkout**:
   - Open Parcel or a merchant store, verify cash-only totals (`MRU`), keyboard handling, and touch targets (>= 44px).
6. **Order History (`HistoryScreen`)**:
   - Check that completed (`Terminée`) or cancelled (`Annulée`) orders do **NOT** show a `Suivre` button.
7. **Layout & Accessibility**:
   - Check for clipped buttons, keyboard covering text inputs or CTAs, small touch targets, or low contrast (especially text on orange `#F47B32` buttons).

## Final report
Write both `results/<persona>/report.md` and `results/<persona>/findings.json` as specified in `AGENT_BRIEF.md`.
