# apple-app-review

[![skills.sh](https://skills.sh/b/NoelOliveira1982/apple-app-review-skill)](https://skills.sh/NoelOliveira1982/apple-app-review-skill)

An agent skill that audits any iOS/iPadOS app end-to-end against Apple's **public**
App Store review system to predict and prevent **App Review rejections before you
submit**.

It encodes:

- **App Store Review Guidelines** (sections 1–5: Safety, Performance, Business, Design, Legal)
- **Human Interface Guidelines** (UX issues that get apps rejected under section 4)
- **App Privacy** rules (purpose strings, App Tracking Transparency, privacy nutrition labels, privacy manifest / required-reason APIs, account deletion)

The skill is **product- and stack-agnostic**: it works for native Swift/UIKit/SwiftUI,
React Native, Expo, Flutter, Capacitor, Unity, and more.

## Install

Using the [`skills` CLI](https://github.com/vercel-labs/skills) (works with Cursor,
Claude Code, Codex, and 60+ other agents):

```bash
# Install into the current project
npx skills add NoelOliveira1982/apple-app-review-skill

# Or install globally (available across all projects)
npx skills add NoelOliveira1982/apple-app-review-skill --global
```

List what the repo exposes without installing:

```bash
npx skills add NoelOliveira1982/apple-app-review-skill --list
```

## Use

Once installed, invoke the skill from your agent:

```
/apple-app-review
```

Or just ask in natural language, e.g. *"Will Apple reject this app? Run an App
Review audit."* The agent will follow the audit procedure and produce a prioritized
report of findings (severity + guideline ID + evidence + concrete fix) plus a
go/no-go readiness verdict.

### When to use it

- Preparing an App Store submission.
- Triaging an actual rejection / Resolution Center message.
- Reviewing code, metadata, privacy, or UX for App Store compliance.

## What the audit covers

The skill runs an evidence-driven, section-by-section teardown:

1. **Recon** — gather app facts (capabilities, SDKs, IAP, auth, permissions, metadata)
2. **Map** facts to the applicable guideline sections
3. **Section-by-section audit** — Safety, Performance, Business, Design, Legal
4. **Privacy deep-dive** — purpose strings, ATT, nutrition labels, privacy manifest, account deletion
5. **HIG / UX pass**
6. **Metadata & pre-submission pass**
7. **Report** using a consistent template

### Severity scale

- 🔴 **Blocker** — almost certainly rejected
- 🟠 **High risk** — commonly rejected; reviewer discretion
- 🟡 **Watch** — sometimes flagged / context-dependent
- 🟢 **Info** — best practice / hardening
- ❔ **Needs verification** — can't confirm from available material

## Repository structure

```
skills/
  apple-app-review/
    SKILL.md              # entry point (name + description frontmatter)
    review-prompt.md      # end-to-end audit procedure
    report-template.md    # output report format
    guidelines/           # one checklist per Apple guideline section (01–05)
    references/           # privacy/ATT, HIG/UX, recon, common rejections, pre-submission
```

## Disclaimer

This skill is based on Apple's **public** documentation and encodes best-effort
heuristics. It is **not affiliated with or endorsed by Apple**, and passing this
audit does not guarantee approval. Apple's guidelines change frequently — the skill
fetches live sources for edge cases, but always verify against the
[official App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).

## License

[MIT](LICENSE) © Noel Oliveira
