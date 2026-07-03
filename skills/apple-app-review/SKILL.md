---
name: apple-app-review
description: >-
  Audit any iOS/iPadOS app end-to-end against Apple's public App Store Review
  Guidelines, Human Interface Guidelines, and App Privacy rules to predict and
  prevent App Review rejections. Use when preparing an App Store submission,
  when the user asks "will Apple reject this?", to triage an actual rejection /
  Resolution Center message, or to review code, metadata, privacy, or UX for
  App Store compliance.
---

# Apple App Review Audit

Predict why **Apple App Review** might reject an iOS/iPadOS app, and how to fix it
*before* submitting. This skill encodes Apple's **public** review system (App Review
Guidelines sections 1–5, Human Interface Guidelines, App Privacy rules). It is
**product-agnostic**: it works for any app in any tech stack (native Swift/UIKit/
SwiftUI, React Native, Expo, Flutter, Capacitor, Unity, etc.). Do not bake in
assumptions about a specific app.

## Authoritative sources

Apple's rules change often. When the audit touches an edge case, a recent rule,
or a contested rejection, fetch the live source instead of relying on memory:

- App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Guidelines updates / changelog: https://developer.apple.com/news/ (filter "App Review Guidelines")
- Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- App Privacy Details (nutrition labels): https://developer.apple.com/app-store/app-privacy-details/
- App Review process: https://developer.apple.com/distribute/app-review/
- Submitting for review (ASC): https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/overview-of-submitting-for-review/

The guideline numbering in this skill (e.g. `2.3.1`, `5.1.1(i)`, `4.8`) mirrors
Apple's. Always cite the exact guideline ID in findings so the user can map a
finding to the official text.

## How to run an audit

Follow `review-prompt.md` — it is the end-to-end teardown procedure. The short
version:

```
Audit progress:
- [ ] 1. Recon: gather app facts (capabilities, SDKs, IAP, auth, permissions, metadata)
- [ ] 2. Map facts → applicable guideline sections
- [ ] 3. Section-by-section audit (Safety, Performance, Business, Design, Legal)
- [ ] 4. Privacy deep-dive (purpose strings, ATT, nutrition labels, privacy manifest)
- [ ] 5. HIG / UX pass
- [ ] 6. Metadata & pre-submission pass
- [ ] 7. Write report using report-template.md
```

Be evidence-driven: every finding must point to a concrete file/line, screen,
metadata field, or a stated gap. Never invent issues; if something can't be
verified from the available material, mark it **Needs verification** and say what
to check (e.g. "open App Store Connect → App Privacy").

### Source of truth (critical)

- **Audit from code and native config first** — use `references/recon.md` searches
  (grep/read `Info.plist`, `PrivacyInfo.xcprivacy`, `package.json`, entitlements,
  payment/auth/delete-account screens, etc.). Do **not** treat the repo's internal
  compliance markdown (`docs/architecture/*review*`, `*privacy*`, checklists with
  `[ ]`) as proof of current behavior; those files are often stale operational notes.
- Use project docs only for **copy-paste templates** (e.g. App Review Notes text)
  after you have verified the described flows still exist in code.
- Do **not** ask the user to run helper scripts unless the repo already documents
  one they maintain (e.g. env verification). Your job is to read the codebase.

## Severity scale (use consistently)

- **🔴 Blocker** — Will almost certainly be rejected (clear guideline violation,
  crash, broken IAP, missing privacy policy, missing required login option, etc.).
- **🟠 High risk** — Commonly rejected; reviewer discretion but likely flagged.
- **🟡 Watch** — Sometimes flagged or depends on metadata/review-notes/context.
- **🟢 Info** — Best practice / hardening; not a rejection on its own.
- **❔ Needs verification** — Can't confirm from available material; tells the
  user exactly what to check.

## Reference files (read the ones relevant to the app)

Core guideline checklists (one file per Apple section):

- [guidelines/01-safety.md](guidelines/01-safety.md) — objectionable content, UGC, kids, physical harm, data security
- [guidelines/02-performance.md](guidelines/02-performance.md) — completeness, crashes, metadata accuracy, software/API rules
- [guidelines/03-business.md](guidelines/03-business.md) — payments, IAP vs external purchase, subscriptions, "reader" apps
- [guidelines/04-design.md](guidelines/04-design.md) — copycats, minimum functionality, spam, login services, sign in with Apple, Apple Pay
- [guidelines/05-legal.md](guidelines/05-legal.md) — privacy, IP, gambling, VPN, MDM, code of conduct

Cross-cutting deep dives:

- [references/privacy-and-att.md](references/privacy-and-att.md) — purpose strings, App Tracking Transparency, privacy nutrition labels, privacy manifest & required-reason APIs, account deletion
- [references/hig-ux.md](references/hig-ux.md) — UX/design checks that get apps rejected under 4.x
- [references/recon.md](references/recon.md) — stack-agnostic commands/searches to extract app facts
- [references/common-rejections.md](references/common-rejections.md) — the most frequent real-world rejection reasons, by guideline
- [references/pre-submission.md](references/pre-submission.md) — App Store Connect metadata, demo account, review notes, "Before You Submit"

Output:

- [report-template.md](report-template.md) — the report format to produce

## Output contract

Always end with a written report using `report-template.md`: a prioritized list
of findings (severity + guideline ID + evidence + concrete fix) plus a
go/no-go readiness verdict. Do not edit the audited app's code unless the user
explicitly asks you to apply fixes.
