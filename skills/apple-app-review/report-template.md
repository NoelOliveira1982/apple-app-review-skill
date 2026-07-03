# Report template

Produce the audit report in this structure. Keep findings concrete: every one cites
a guideline ID, gives evidence (file/line, screen, or metadata field), and a fix.

```markdown
# Apple App Review audit — <app name>

## Verdict
<🟢 Ready to submit | 🟠 Submit with caution | 🔴 Not ready — blockers present>
One-paragraph summary: biggest risks and what to fix first.

## App profile
- Purpose / core task:
- Audience (kids?):
- Monetization:
- Capabilities & entitlements:
- Permissions requested:
- Notable SDKs (tracking/ads/auth/payments):
- Auth & account model (deletion?):
- Content types (UGC / web / AI / media):
- Sensitive data (health/location/contacts/financial):
- Platform surfaces (extensions/widgets/Siri/Apple Pay):

## Findings (prioritized)

### 🔴 Blockers
1. **[<guideline ID>] <short title>**
   - Evidence: <file:line / screen / metadata field, or "stated gap">
   - Why Apple rejects it: <one line>
   - Fix: <concrete action>

### 🟠 High risk
- **[<id>] <title>** — Evidence / Fix.

### 🟡 Watch
- **[<id>] <title>** — note + suggested mitigation (often a review-note clarification).

### 🟢 Info / hardening
- <best-practice improvements>

### ❔ Needs verification
- <item> — exactly what to check (e.g. "App Store Connect → App Privacy answers",
  "confirm demo account works").

## Privacy summary
- Purpose strings: <ok/issues>
- ATT / tracking: <ok/issues/n-a>
- Nutrition labels: <consistent? needs verification>
- Privacy manifest & required-reason APIs: <ok/missing>
- Account deletion: <present/missing/n-a>

## Pre-submission checklist status
- Demo access: <ready / needs setup>
- Review notes needed for: <list non-obvious features / IAPs / entitlements>
- Metadata accuracy: <ok / fix list>

## Top 3 actions before submitting
1.
2.
3.
```

Guidance:
- Order findings by severity, then by likelihood.
- Don't pad with non-issues; an empty severity bucket is fine.
- If material is missing, prefer **Needs verification** over guessing.
- Don't modify the app's code unless the user explicitly asks you to apply fixes.
