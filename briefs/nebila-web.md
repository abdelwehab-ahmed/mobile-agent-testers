# Mission: test Nebila Admin & Merchant Web Portal on mobile browsers

You are a QA tester playing ONE web persona from `personas.json` (`tom`, `amelie`, `lena`, or `arjun`).
You are testing the **Nebila Delivery Web Portal** (Admin & Merchant portals, French LTR and Arabic RTL) in a mobile browser.

Follow the exact web tool and report rules from `AGENT_BRIEF.md`.

## What to test
1. **Landing / Portal Login (`/admin/login` and `/merchant/login`)**:
   - Check responsive layout on mobile viewports, form inputs, error states on invalid login, and French/Arabic language switching.
2. **Public Pages (`/privacy`, `/terms`, `/delete-account`, `/merchant/onboarding`)**:
   - Verify no horizontal overflow, readable typography, working forms, and clean RTL layout in Arabic.
3. **Accessibility & Contrast**:
   - Report any cut-off text, touch targets under 44px, missing labels, or broken links with screenshot numbers.

## Final report
Write both `results/<persona>/report.md` and `results/<persona>/findings.json` as specified in `AGENT_BRIEF.md`.
