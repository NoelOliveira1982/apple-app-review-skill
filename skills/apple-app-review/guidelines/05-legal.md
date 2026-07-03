# Guideline 5 — Legal

Goal: comply with law everywhere the app ships, and respect privacy, IP, and the
Developer Code of Conduct. Privacy (5.1) is the single richest rejection area — see
[../references/privacy-and-att.md](../references/privacy-and-att.md) for the deep
dive; this file is the index of legal rules.

## 5.1 Privacy
### 5.1.1 Data collection and storage
- **(i) Privacy policy**: required link in App Store Connect **and** accessible
  in-app. It must state what data is collected, how, all uses; confirm third parties
  give equal protection; and explain retention/deletion + how to revoke consent /
  request deletion.
- **(ii) Permission**: request access to private data via the OS prompt with a clear
  **purpose string**; only what's needed; only when needed.
- **(iii) Data minimization**: only request access to data relevant to core
  functionality, and only when relevant.
- **(iv) Access**: only request access (Contacts, Photos, etc.) when the app needs
  it; respect "Limited Photos" / partial access.
- **(v) Account sign-in**: apps may not require sign-in unless central to features;
  if account creation is offered, you must offer **account deletion in-app**
  (not just a deactivation/contact-support flow).
- **(vi) Don't** require unnecessary registration data.

### 5.1.2 Data use and sharing
- [ ] No use/transmit/share of personal data without permission; disclose where it
      goes (incl. third-party AI), get explicit permission.
- [ ] **App Tracking Transparency**: must use ATT to track across apps/sites owned
      by other companies. (See privacy reference.)
- [ ] Can't require enabling push/location/tracking to use the app or get rewards.
- [ ] No surreptitious user profiling; no re-identifying anonymized data; don't
      build a contact DB from Contacts/Photos; don't collect the list of installed
      apps for ads/analytics.
- [ ] Data from HomeKit, HealthKit, Clinical Health Records, MovementDisorder,
      ClassKit, ARKit/Camera/Photo depth-mapping may **not** be used for ads/
      marketing/use-based data mining.

### 5.1.3 Health and health research
- [ ] Health/fitness/medical data not used/disclosed for ads/marketing/data mining.
- [ ] Don't write false data into HealthKit; don't store health data in iCloud.
- [ ] Human-subject research needs informed consent (and parent/guardian for
      minors) and ethics-board approval.

### 5.1.4 Kids
- [ ] Comply with COPPA/GDPR-K and applicable children's privacy law.
- [ ] Birthdate/parental-contact only for legal compliance; apps for kids should
      avoid third-party analytics/ads.
- [ ] (2.3.8) "For Kids"/"For Children" terms reserved for Kids Category.

### 5.1.5 Location services
- [ ] Use location only when relevant to features; notify and get consent; don't use
      it for emergency services or autonomous vehicle control (small toys/drones
      excepted). Explain purpose in-app.

## 5.2 Intellectual property
- [ ] Only ship content you created or are licensed to use.
- **5.2.1** No third-party material without authorization.
- **5.2.2** Use of a third party's product/brand requires permission.
- **5.2.3** No facilitating illegal downloads (music/video piracy, etc.).
- **5.2.4** Don't imply Apple is a source/endorser; don't fake "Editor's Choice".
- **5.2.5** Use Apple Inc. assets/UI/features only as permitted (e.g. no fake system
  UI, no misusing Apple's marks).

## 5.3 Gaming, gambling, and lotteries
- [ ] Sweepstakes/contests sponsored by the developer; official rules in-app; clear
      that Apple isn't a sponsor.
- [ ] No IAP to buy credit/currency for real-money gaming.
- [ ] Real-money gaming/lotteries: licensed + geo-restricted to legal locations +
      **free** on the App Store.

## 5.4 VPN apps
- [ ] Use `NEVPNManager`; only by **organization**-enrolled developers; declare data
      collection/use on-screen before use; no selling/sharing user data; provide
      license info where required.

## 5.5 Mobile Device Management
- [ ] MDM/config-profile apps need Apple's MDM capability; only commercial/edu/gov
      (or limited parental-control/security); declare data use; no selling/sharing
      data.

## 5.6 Developer Code of Conduct
- [ ] Treat users/Apple respectfully (reviews responses, support).
- **5.6.1** Use the system review-prompt API (`SKStoreReviewController` /
  `requestReview`); custom rating prompts are disallowed; don't gate functionality
  on leaving a review.
- **5.6.2** Provide accurate developer identity.
- **5.6.3** No discovery fraud (manipulating charts/search/reviews/referrals).
- **5.6.4** Maintain app quality (excessive crashes/refunds/negative reviews are
  signals).

## Reviewer mindset for §5
"Is this legal everywhere it ships, does it protect user privacy by default, does it
respect others' IP, and is the developer honest?"
