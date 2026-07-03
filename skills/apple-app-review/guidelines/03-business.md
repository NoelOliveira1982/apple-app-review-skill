# Guideline 3 — Business

Goal: monetization must be transparent and, for **digital goods/services consumed
in the app**, must use Apple's in-app purchase (IAP) — with specific exceptions.
This is the most nuanced and contested area. When money is involved, verify
against the live guideline text.

## Decision tree: does it need IAP?
1. Is the app **unlocking digital content/features/services used inside the app**
   (subscriptions, premium content, in-game currency, full unlock, removing ads)?
   → **Must use IAP (3.1.1)**. License keys, QR codes, crypto, external checkout for
   these are **not** allowed (outside permitted entitlements / US storefront link
   rules).
2. Is it a **physical good or service consumed outside the app** (e.g. ride-hailing,
   food delivery, physical retail, in-person services)? → **Must NOT use IAP (3.1.3(e))**;
   use other payment (e.g. Apple Pay or credit card).
3. Is it a **"reader" app** (3.1.3(a)) — content bought elsewhere (magazines, books,
   audio, video, music, cloud storage)? → IAP optional; with the External Link
   Account entitlement it may link out to manage/purchase. Cannot have in-app buy
   buttons to external purchase without the entitlement.
4. Person-to-person services or one-to-few / one-to-one real-time experiences
   (3.1.3(d), 3.1.3(f)) → may have alternate rules.

## 3.1.1 In-app purchase
- [ ] Digital content/feature unlocks use IAP only; no alternative unlock
      mechanisms (license keys, AR markers, QR, crypto/wallets).
- [ ] No buttons, external links, or **calls to action** ("subscribe on our
      website", "manage on web", pricing hints) pointing to non-IAP purchase of
      in-app digital goods — **except** in the **US storefront** (post-2025) or
      where a StoreKit External Purchase Link entitlement applies. Outside those,
      this "steering" is a classic rejection.
- [ ] Credits/currencies bought via IAP don't expire; provide **Restore Purchases**.
- [ ] Loot boxes / randomized items disclose odds before purchase.
- [ ] Digital gift cards/vouchers redeemable for digital goods → IAP only.

### 3.1.1(a) Link to other purchase methods
External purchase links require Apple **entitlements** (StoreKit External Purchase
Link; Music Streaming entitlements in some regions) and are limited to specific
storefronts. Verify the app actually holds the entitlement before relying on it.

## 3.1.2 Subscriptions
- [ ] Auto-renewable subs provide **ongoing value**, last **≥ 7 days**, and work
      across all the user's devices.
- [ ] Must clearly disclose, before purchase (and per HIG/4.9 patterns): title,
      length of subscription, content/services provided, price and price-per-unit.
- [ ] Don't remove primary functionality existing users already paid for when
      switching to a subscription model.
- [ ] Free trials configured via App Store Connect; terms disclosed.
- [ ] No "scam" subscriptions / bait-and-switch / tricking users into subscribing.

## 3.1.3 Other purchase rules
- **(a) Reader apps**, **(b) Multiplatform services** (content/subscriptions bought
  elsewhere can be used in-app, but you can't force purchase via IAP only if also
  sold elsewhere... follow the exact text), **(c) Enterprise services** (sold to
  organizations may use other payment), **(d) Person-to-person**, **(e) Goods/
  services outside the app** (physical) use non-IAP payment.
- [ ] Confirm which sub-rule the app falls under and that it doesn't mix
      IAP-required digital goods with external checkout.

## 3.1.4 Hardware-specific content
Content tied to a physical product (e.g. companion to a device) may use non-IAP
methods in limited cases.

## 3.1.5 Cryptocurrency
- [ ] Wallets only by organization-enrolled developers.
- [ ] No on-device mining (cloud mining ok).
- [ ] Exchanges only where licensed; ICO/futures only from approved institutions.
- [ ] No paying users crypto for tasks (downloads, social posts).

## 3.1.6 Apple Pay
If using Apple Pay, follow 4.9 + HIG; disclose recurring terms.

## 3.2 Other business model issues
**Acceptable (3.2.1)** examples: showing your own apps (not a pure catalog),
curated 3rd-party app collections with real editorial content, approved-nonprofit
fundraising with Apple Pay, optional person-to-person monetary gifts (100% to
recipient, not tied to digital content).

**Unacceptable (3.2.2)** — reject risks:
- (i) App-Store-like interface for third-party apps/plug-ins.
- (iii) Artificially inflating ad impressions/clicks; apps **predominantly for
  displaying ads**.
- (iv) Collecting charity funds in-app unless approved nonprofit (otherwise must be
  free and collect outside the app).
- (v) Arbitrarily restricting who can use the app (by location/carrier) without
  cause.
- (ix) Personal-loan apps must disclose all terms; **max APR ≤ 36%**; no repayment
  required in ≤ 60 days.
- (x) Don't **force** users to rate/review/download other apps to access
  functionality.

## Reviewer mindset for §3
"Is the way this app makes money transparent, and does it route digital purchases
through Apple where required — without steering users to dodge IAP?"
