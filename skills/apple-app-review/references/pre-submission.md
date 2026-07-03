# Metadata & pre-submission checks

Maps to "Before You Submit", guideline 2.1 (completeness) and 2.3 (accurate
metadata) plus App Store Connect submission requirements. Much of this lives in App
Store Connect, not the repo — if you can't see it, list it as **Needs
verification** with the exact field to check.

ASC submission reference:
https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/overview-of-submitting-for-review/

## Build & functionality
- [ ] Tested on a real device; no crashes/obvious bugs (2.1).
- [ ] Backend services live and reachable during review.
- [ ] All features reachable by the reviewer.
- [ ] IAPs are submitted **with** the build, complete, and functional (2.1(b)).

## Reviewer access
- [ ] **Demo account** (username + password) provided in App Review notes, OR an
      approved built-in demo mode that shows full functionality.
- [ ] Any hardware/resources needed (sample QR, BLE device, test cards) provided.
- [ ] Steps to reach non-obvious features documented in review notes.

## Review notes (Notes for Review)
- [ ] Explain non-obvious features and **every** IAP with specificity (generic notes
      are rejected — 2.3.1).
- [ ] Disclose use of special entitlements, background modes, or restricted
      categories (VPN/MDM license info, gambling licenses, etc.).
- [ ] Contact info up to date so App Review can reach you (1.5).

## Store metadata accuracy (2.3)
- [ ] App name/subtitle: accurate, no competitor/trademark/spam terms (2.3.7,
      2.3.8); no "Kids/For Children" unless Kids Category.
- [ ] Description matches actual functionality; no undocumented features (2.3.1).
- [ ] Screenshots show the app **in use** on correct device sizes (2.3.3).
- [ ] App preview uses real in-app capture (2.3.4).
- [ ] Age rating questionnaire answered honestly (2.3.6).
- [ ] No references to other mobile platforms / external pricing that conflicts
      (2.3.10).
- [ ] "What's New" accurately describes the update (2.3.12).

## Privacy metadata
- [ ] Privacy policy URL set in ASC and reachable; also linked in-app (5.1.1).
- [ ] App Privacy "nutrition label" answers match real data collection (incl. SDKs).
- [ ] Tracking declared consistently with ATT implementation.

## Legal / category specifics (only if applicable)
- [ ] Export compliance / encryption questions answered.
- [ ] Content rights / licenses available on request (5.2).
- [ ] Regulated categories (finance, health, gambling, VPN, MDM) include required
      licensing/permissions and geo-restrictions.

## Final go/no-go
- [ ] Every 🔴 Blocker resolved.
- [ ] 🟠 High-risk items resolved or justified in review notes.
- [ ] Demo access verified end-to-end.
