# Privacy & App Tracking Transparency deep dive

Privacy (guideline 5.1) is the densest rejection area. Audit all five items below.

## 1. Purpose strings (`NS*UsageDescription`)
Every protected resource the app touches needs a clear, specific purpose string.
Generic strings ("This app needs access") are rejected.

Common keys to verify in `Info.plist` (or Expo `app.config`/`infoPlist`):
- `NSCameraUsageDescription`, `NSMicrophoneUsageDescription`
- `NSPhotoLibraryUsageDescription`, `NSPhotoLibraryAddUsageDescription`
- `NSLocationWhenInUseUsageDescription`,
  `NSLocationAlwaysAndWhenInUseUsageDescription`
- `NSContactsUsageDescription`, `NSCalendarsUsageDescription`,
  `NSRemindersUsageDescription`
- `NSBluetoothAlwaysUsageDescription`, `NSLocalNetworkUsageDescription`
- `NSFaceIDUsageDescription`
- `NSHealthShareUsageDescription`, `NSHealthUpdateUsageDescription`
- `NSMotionUsageDescription`, `NSSpeechRecognitionUsageDescription`
- `NSUserTrackingUsageDescription` (required if using ATT)

Checks:
- [ ] Each capability the code actually uses has a matching, **specific** string.
- [ ] No purpose strings for capabilities the app doesn't use (over-requesting).
- [ ] Permission is requested **in context** (when the feature is used), not all at
      launch (HIG + reviewer expectation).
- [ ] String honestly describes the real use (mismatch with behavior = rejection).

## 2. App Tracking Transparency (ATT) — guideline 5.1.2
**Tracking** = linking user/device data with data from other companies' apps/sites
for ads or sharing with data brokers (e.g. IDFA use, ad attribution, cross-app ad
targeting).
- [ ] If any SDK tracks (ad networks, attribution SDKs, some analytics), the app
      **must** call `ATTrackingManager.requestTrackingAuthorization` **before**
      tracking, with `NSUserTrackingUsageDescription`.
- [ ] App must function and **not** withhold features if the user denies tracking.
- [ ] Don't track before the prompt; don't use a custom pre-prompt that's misleading
      or coercive.
- [ ] If the app does **not** track, confirm no tracking SDK is silently collecting
      IDFA — otherwise the App Privacy answers will mismatch.

## 3. App Privacy nutrition labels — guideline 2.3 + 5.1
Configured in App Store Connect → App Privacy. Must match real behavior.
- [ ] Every data type collected (by the app **and its SDKs**) is declared.
- [ ] "Used to Track You" is set correctly if any tracking occurs.
- [ ] Linked-to-identity vs not-linked is accurate.
- [ ] Health/financial/precise-location/contacts are flagged when collected.
Mismatch between actual data flows and the labels is a common rejection. Cross-check
each third-party SDK's known data collection.

## 4. Privacy manifest & required-reason APIs
Apps and many SDKs must ship a **privacy manifest** (`PrivacyInfo.xcprivacy`).
- [ ] App includes `PrivacyInfo.xcprivacy` declaring collected data types, tracking
      domains, and **required-reason API** usage.
- [ ] Each use of a "required reason" API category declares an approved reason:
  - `NSPrivacyAccessedAPICategoryFileTimestamp`
  - `NSPrivacyAccessedAPICategorySystemBootTime`
  - `NSPrivacyAccessedAPICategoryDiskSpace`
  - `NSPrivacyAccessedAPICategoryActiveKeyboards`
  - `NSPrivacyAccessedAPICategoryUserDefaults`
- [ ] Third-party SDKs that are on Apple's list ship their own signed privacy
      manifest (and signature) — missing ones cause submission errors/rejections.
- [ ] `NSPrivacyTrackingDomains` listed if tracking; ATT present accordingly.

## 5. Account deletion & data control — guideline 5.1.1(v)
- [ ] If the app supports **account creation**, it offers **in-app account
      deletion** (full deletion, not just "deactivate" or "email support").
- [ ] Deletion is reachable from within the app and actually deletes the account +
      data (may confirm/queue, but must be user-initiated end-to-end).
- [ ] Privacy policy explains data retention and how to request deletion.
- [ ] If the account is created with Sign in with Apple, also revoke the SiwA token
      on deletion (uses the REST endpoint) — failing this is increasingly flagged.

## Quick recon for privacy
Search the project for: usage-description keys, ATT calls, IDFA/`advertisingIdentifier`,
known tracking SDKs, `PrivacyInfo.xcprivacy`, and any "delete account" UI. See
[recon.md](recon.md) for concrete searches.
