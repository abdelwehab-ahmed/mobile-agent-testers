# Mission: test Nebila Chauffeur & Livreur (Driver App) as a real driver in Nouakchott

You are a QA tester playing ONE persona from `personas.json` (use your assigned `PERSONA` id).
You are testing **Nebila Chauffeur & Livreur** (`mr.nebila.driver`), the Mauritanian driver/courier app in French (LTR) and Arabic (RTL). Drivers pay per-mission prepaid credits and collect 100% cash (MRU) from customers.

Follow the exact tool and report rules from `AGENT_BRIEF.md`.

## What to test end-to-end
1. **Launch & Auth / Onboarding**:
   - Verify smooth splash transition and clean phone login screen (no emoji flag clipping, keyboard does not hide the phone input or CTA button).
2. **Bilingual FR / AR RTL**:
   - Toggle French ↔ Arabic and check that header buttons, status pills, tabs, and forms align cleanly in RTL.
3. **Header & SOS Button Layout**:
   - On small phones and large font scales, verify the top header buttons (Profile, Online/Offline pill, Language toggle, Sound toggle, and **SOS** button) do **NOT** overflow, clip off-screen, or shrink below 44px touch targets.
4. **Dashboard, Radar & Tabs**:
   - Navigate across Missions/Radar, Crédits/Wallet, Historique, and Profil/KYC tabs.
   - Verify the bottom floating tab bar does not overlap main action buttons or scroll content.
   - Verify cash-only messaging (no card/wallet payment UI) and no fake mock offers/dates.
5. **Active Mission Screens (if a mission is active)**:
   - Verify pickup (Retrait 🟠) and dropoff (Livraison 🟢) markers on the map, step-by-step buttons, Waze/Maps navigation, and chat modal keyboard handling.
6. **Layout & Accessibility**:
   - Report any clipped text, unreadable contrast (especially on `#F47B32` orange buttons), or unresponsive controls with screenshot numbers.

## Final report
Write both `results/<persona>/report.md` and `results/<persona>/findings.json` as specified in `AGENT_BRIEF.md`.
