# Most common real-world rejections (calibration)

Use this as a final cross-check so the audit doesn't miss high-frequency issues.
These are the patterns Apple flags most, with the guideline they cite. If the app
matches a row, make sure the audit explicitly addressed it.

| # | Guideline | Pattern | What to verify |
|---|---|---|---|
| 1 | 2.1 | Crashes / bugs / broken features during review | Tested on device; no crash on launch; backend live |
| 2 | 2.1 / 2.3.1 | Reviewer can't access features (login wall, no demo) | Working demo account or demo mode + review notes |
| 3 | 5.1.1(v) | No in-app **account deletion** when accounts exist | Reachable in-app full deletion |
| 4 | 4.8 | Third-party/social login without an equivalent private option | Add Sign in with Apple (or qualify for exemption) |
| 5 | 5.1.1 | Missing/empty/unreachable **privacy policy** | Link in ASC **and** in-app; content complete |
| 6 | 5.1.2 | Tracking SDK without **ATT** prompt / mismatched labels | ATT call + `NSUserTrackingUsageDescription` + correct nutrition labels |
| 7 | 5.1.1(ii) | Generic/missing **purpose strings** | Specific strings; requested in context |
| 8 | 2.3.x | Privacy nutrition labels don't match real data flows | Reconcile app + SDK data collection |
| 9 | 3.1.1 | Digital goods sold **outside IAP** / steering to web | Use IAP; remove external CTAs (unless entitlement/US) |
| 10 | 3.1.2 | Subscription terms not disclosed before purchase | Title, duration, price, what's included, Terms/Privacy, Restore |
| 11 | 4.2 | **Repackaged website** / thin WebView wrapper | Native value beyond the website |
| 12 | 4.3 | Spam / duplicate apps / saturated low-value category | Consolidate; add unique value |
| 13 | 2.3.3 | Screenshots don't show the app in use | Real in-app screenshots |
| 14 | 1.2 | UGC without filter/report/block + contact + EULA | Add all moderation controls |
| 15 | 1.4.1 | Health measurement claims that can't be validated | Remove unsupported sensor-based vitals claims |
| 16 | 4.0 / HIG | Layout broken, dead links, placeholder content | Polish UI; remove placeholders |
| 17 | 2.5.1 | Private API use / downloading executable code | Public APIs only |
| 18 | 3.2.2 / 4.5.4 | Required push/marketing without opt-in | Make optional; opt-in consent |
| 19 | 5.6.1 | Custom rating prompt / gating on reviews | Use `requestReview` API |
| 20 | 2.3.8 / 5.1.4 | "Kids" terms or kid appeal outside Kids Category rules | Fix metadata; meet kids privacy rules |
| 21 | Privacy manifest | Missing `PrivacyInfo.xcprivacy` / SDK manifests / required-reason API declarations | Add manifest + reasons |
| 22 | 4.0 | iPad build broken / unsupported device or orientation | Test on iPad / declared devices |

## Triaging an actual rejection
If the user pastes a Resolution Center message:
1. Identify the cited guideline number(s).
2. Open the matching `guidelines/0X-*.md` (and privacy reference if 5.1.x).
3. Map Apple's stated reason to concrete code/metadata.
4. Propose the minimal change that resolves it + what to write back in Resolution
   Center (be specific; generic replies prolong review).
