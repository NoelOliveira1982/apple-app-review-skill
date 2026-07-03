# Guideline 4 — Design

Goal: original, useful, app-like, and following platform conventions. Pair this
file with [../references/hig-ux.md](../references/hig-ux.md) for the experiential
UX checks.

## 4.1 Copycats
- [ ] Original idea/UI; not a clone of a popular app or a minor reskin.
- [ ] Don't impersonate other apps/services (Code of Conduct violation).
- [ ] Don't use another developer's icon, brand, or product name in your icon/name.

## 4.2 Minimum functionality — frequent rejection
- [ ] App is more than a **repackaged website**; has native features, content, UI
      that make it "app-like" and useful. Pure WebView wrappers / link-in-a-shell
      apps get rejected.
- [ ] Provides lasting value/utility; not just a single song, movie, book, or PDF.
- **4.2.3(i)** Works on its own without requiring another app to function.
- **4.2.3(ii)** If it must download resources on first launch to function, disclose
  the size and prompt the user first.
- **4.2.6** Apps created from a commercialized template or app-generation service
  must be submitted by the **content provider**, not the template seller.
- **4.2.7** Remote desktop clients have strict rules (user-owned host, LAN, no
  store-like UI, no thin clients for cloud apps).

## 4.3 Spam
- [ ] No duplicate apps / multiple Bundle IDs of the same app; consolidate
      variations via in-app purchase or a single app.
- [ ] Not piling onto saturated low-value categories (fart/flashlight/fortune/
      drinking-game clones) without a unique, high-quality experience.
- **4.3(b)** "Copycat" / spam at scale can remove you from the Developer Program.

## 4.4 Extensions
- [ ] Extensions comply with the App Extension Programming Guide; disclosed
      accurately in marketing text; no advertising or IAP inside the extension.
- **4.4.1 Keyboards** must: provide typed input, offer a next-keyboard switch,
  work without full network/full access, and only collect activity to enhance the
  keyboard. Must not launch other apps (except Settings) or repurpose keys.

## 4.5 Apple sites and services
- **4.5.1** Use Apple RSS/sitemap feeds appropriately; don't scrape.
- **4.5.2 Apple Music (MusicKit)**: user must initiate playback; standard controls;
  don't monetize access to Apple Music; disclose access to Music user data in the
  purpose string; don't use that data to track/target.
- **4.5.4** Push Notifications must not be required to function, and must not be used
  for advertising/promotions/marketing **without explicit opt-in consent** and a
  way to opt out. No sensitive/personal data in notifications.

## 4.6 Alternate app icons
- [ ] Alternate icons must be relevant/appropriate (no misleading icons).

## 4.7 Mini apps, mini games, chatbots, plug-ins, emulators
If the app hosts HTML5/JS mini apps/games, streaming games, chatbots, plug-ins, or
emulators: you're responsible for all of it. It must follow privacy (5.1), include
UGC safety controls (filter/report/block), and route digital goods through IAP
(3.1). Emulators may offer to download games but you're responsible for that
content and rights.

## 4.8 Login services — frequent rejection
If the app uses **any third-party/social login** (Google, Facebook, X, LinkedIn,
Amazon, WeChat, etc.) to **set up or authenticate the user's primary account**, it
must also offer an **equivalent privacy-respecting login option** that:
- [ ] limits data collection to **name and email**,
- [ ] lets users **keep their email private**, and
- [ ] does **not** track interactions for advertising without consent.

(Sign in with Apple satisfies this.) **Not required if** the app uses only its own
account system; is a marketplace login; is an education/enterprise app requiring an
existing org account; uses a government/industry citizen ID; or is a client for a
specific third-party service where users sign in to that service directly.

## 4.9 Apple Pay
- [ ] Provide all material purchase info before sale; use Apple Pay branding/UI
      correctly; for recurring payments disclose renewal length, what's provided,
      actual charges, and how to cancel.

## 4.10 Monetizing built-in capabilities
- [ ] Don't charge for OS/hardware capabilities (push notifications, camera,
      gyroscope) or Apple services (Apple Music access, iCloud, Screen Time APIs).

## Reviewer mindset for §4
"Is this a real, original, native iOS app that follows the platform's conventions —
or a clone, a website wrapper, or a thin shell?"
