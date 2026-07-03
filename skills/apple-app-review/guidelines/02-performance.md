# Guideline 2 — Performance

Goal: the app must be complete, stable, accurately described, and use APIs
correctly. This section produces a huge share of real rejections.

## 2.1 App completeness — top rejection cause
- [ ] Final version: no placeholder text, lorem ipsum, empty screens, dead/"coming
      soon" links, broken URLs, beta/demo labeling.
- [ ] **Tested on a real device** — no crashes, no obvious technical problems.
      Crash on launch/during review = guaranteed rejection.
- [ ] If there's a login: provide a **working demo account** (username/password) in
      App Review notes, OR a built-in demo mode (with prior Apple approval). Ensure
      back-end services are **live** during review.
- [ ] (b) All in-app purchases are complete, visible to the reviewer, and
      functional; explain any IAP the reviewer can't reach in review notes.
- [ ] Hardware/resources needed to review (e.g. sample QR, BLE device, credentials)
      are provided.

## 2.2 Beta testing
- [ ] No demos/betas/trials on the App Store — use **TestFlight**.

## 2.3 Accurate metadata — top rejection cause
- [ ] Description, screenshots, previews, and privacy info accurately reflect the
      app's **core experience** and current version.
- **2.3.1** No **hidden, dormant, or undocumented features**. Functionality must be
  clear to users and to App Review. New features must be described **specifically**
  in Notes for Review (generic notes get rejected). No misleading marketing (e.g.
  "virus scanner" that can't scan), no false pricing.
- **2.3.2** In-app purchase types are configured correctly (consumable vs
  non-consumable vs subscription).
- **2.3.3** Screenshots show the app **in use**, not just splash/login/title.
- **2.3.4** Previews use captured device footage; describe only the in-app
  experience.
- **2.3.6** Answer the **age-rating** questionnaire honestly (controversial content,
  unrestricted web access, gambling, etc.).
- **2.3.7** Keywords: no irrelevant terms, competitor app names, trademarks, or
  spam.
- **2.3.8** Metadata (name, subtitle, icon, screenshots, description) must be
  appropriate for all ages; terms like "For Kids"/"For Children" are reserved for
  the Kids Category.
- **2.3.10** Don't include names/icons/imagery of other platforms (e.g. "Get it on
  Android") unless there's approved interactive functionality. No pricing in the app
  itself that conflicts with the store.
- **2.3.12** Accurately describe new features/changes in the version "What's New".

## 2.4 Hardware compatibility
- [ ] Efficient power use; don't rapidly drain battery, generate heat, or strain
      resources. Apps should run on currently shipping OS.
- [ ] (2.4.5 Mac App Store apps have extra sandboxing/packaging rules — only if
      shipping to Mac.)

## 2.5 Software requirements — frequent rejections
- **2.5.1** Use only **public APIs**; no private API access; run on the current OS.
  Don't download/execute code that changes the app's features (except documented
  exceptions: JS in WebKit, in-app educational content, etc.).
- **2.5.2** Be **self-contained**; don't read/write outside the app container; don't
  install or launch other executable code.
- **2.5.4** Multitasking/background modes: only use a background mode for its
  intended purpose (audio that's actually playing, location for navigation, etc.).
  Misusing background location to keep the app alive is rejected.
- **2.5.6** WebView-based browsers must use the appropriate WebKit and JavaScript.
- **2.5.9** Don't alter or disable standard switches/UI (volume, Ring/Silent), and
  don't interfere with system gestures/buttons.
- **2.5.10** No demo/trial/test content; deliver a complete experience.
- **2.5.11** SiriKit/Shortcuts: only register intents you can fulfill and that match
  the app's function; vocabulary must relate to the app; resolve requests directly
  without inserting ads.
- **2.5.13** Apps using facial recognition / Face ID for authentication must use
  LocalAuthentication (not ARKit alone) and provide an alternative for users under
  13.
- **2.5.16** Widgets, extensions, notifications, and App Clips must relate to the
  app's content/function; App Clip features must be in the main binary; App Clips
  can't contain advertising.
- **2.5.18** Don't include "hidden" features that interfere with the OS or other
  apps.

## Reviewer mindset for §2
"Does it actually work, fully, as advertised, using APIs the way they're meant to —
and can I, the reviewer, exercise every feature?"
