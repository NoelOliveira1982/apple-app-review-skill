# Guideline 1 — Safety

Goal: users must feel safe. Apple rejects upsetting/offensive content, things that
can cause harm, and apps that mishandle people (especially kids). Audit each
subsection that applies.

## 1.1 Objectionable content
Reject risk if the app contains/enables:
- **1.1.1** Defamatory, discriminatory, or mean-spirited content targeting groups
  (religion, race, orientation, gender, ethnicity, etc.). (Professional satire is
  generally exempt.)
- **1.1.2** Realistic depictions of people/animals being killed, maimed, tortured;
  content encouraging violence. Game "enemies" can't solely target a real
  race/culture/government/entity.
- **1.1.3** Encouraging illegal/reckless use of weapons; facilitating firearm/ammo
  purchase.
- **1.1.4** Pornographic material; "hookup" apps facilitating prostitution.
- **1.1.5** Inflammatory religious commentary / misleading religious quotes.
- **1.1.6** **False info / trick/joke functionality** (fake location, fake device
  data, prank calls/SMS). "For entertainment purposes" does **not** excuse it.
- **1.1.7** Capitalizing on recent tragedies (conflicts, attacks, epidemics).

Check: content moderation policy, any "fake/prank/spoof" features, any sensitive
content in screenshots/preview.

## 1.2 User-generated content (UGC) — common rejection
If the app has UGC, social, chat, comments, profiles, or media uploads, it **must**
include ALL of:
- [ ] A way to **filter** objectionable material before it's posted.
- [ ] A way to **report** offensive content, with timely response.
- [ ] A way to **block** abusive users.
- [ ] **Published contact information** reachable by users.
- [ ] (For platforms displaying others' content) an **EULA/agreement with no
      tolerance for objectionable content or abusive users**, agreed to before use.

This applies even if "users won't really post anything." If chat/AI generates
content from a web service, NSFW must be hidden by default.
Creator apps (1.2(a)): provide content age-flagging + age restriction.

## 1.3 Kids Category
If targeting children (Kids Category, or appeals to kids):
- [ ] No links out of the app, purchases, or distractions except behind a
      **parental gate**.
- [ ] **No third-party analytics or third-party advertising** (limited contextual
      exceptions only; must not collect IDFA or PII about kids).
- [ ] Must not send PII or device info to third parties.
- [ ] Comply with children's privacy law (COPPA/GDPR-K) — see 5.1.4.

## 1.4 Physical harm
- **1.4.1 Medical/health apps**: reviewed with greater scrutiny.
  - [ ] Must disclose data + methodology for any accuracy claims; if accuracy can't
        be validated, it's rejected.
  - [ ] Apps claiming to measure blood pressure, body temp, blood glucose, blood
        oxygen, or take x-rays using only device sensors are **not permitted**.
  - [ ] Should remind users to consult a doctor before medical decisions.
- Drug-dosage calculators must come from the manufacturer, hospital, university,
  health insurer, or other approved entity, or be reviewed with the medical board.

## 1.5 Developer information
- [ ] App and Support URL include an easy way to contact the developer
      (accurate, up to date). Especially important for classroom apps.

## 1.6 Data security
- [ ] Appropriate security measures to protect collected user data and prevent
      unauthorized access (ties to 5.1). Check for secrets in the binary, plaintext
      transmission, insecure storage of tokens/credentials.

## 1.7 Reporting criminal activity
- [ ] Crime-reporting apps must involve local law enforcement and only be offered
      where such involvement is active.

## Reviewer mindset for §1
"Could this content shock, harm, or endanger someone — especially a child — or let
users harm each other with no recourse?" If yes, it needs explicit safeguards.
