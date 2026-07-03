# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

This repo distributes a single agent skill: **`apple-app-review`**. The skill audits
iOS/iPadOS apps against Apple's public App Store review system (App Review Guidelines
1–5, Human Interface Guidelines, App Privacy rules) to predict and prevent App Review
rejections before submission.

It is packaged in the catalog layout expected by the
[`skills` CLI](https://github.com/vercel-labs/skills):

```
skills/apple-app-review/SKILL.md
```

## If you were asked to run an App Review audit

Read and follow [`skills/apple-app-review/SKILL.md`](skills/apple-app-review/SKILL.md)
first. It is the entry point and links to everything else:

- `skills/apple-app-review/review-prompt.md` — the end-to-end audit procedure (run steps in order)
- `skills/apple-app-review/guidelines/*.md` — one checklist per Apple guideline section
- `skills/apple-app-review/references/*.md` — privacy/ATT, HIG/UX, recon, common rejections, pre-submission
- `skills/apple-app-review/report-template.md` — the report format to produce

Be evidence-driven: audit from code and native config first (Info.plist,
PrivacyInfo.xcprivacy, entitlements, payment/auth/delete-account screens). Every
finding must cite a concrete file/line, screen, or metadata field, and the exact
Apple guideline ID. Do not edit the audited app's code unless the user explicitly
asks you to apply fixes.

## If you were asked to modify this skill

- Keep the `SKILL.md` YAML frontmatter valid: it must contain both `name` and
  `description` (the `skills` CLI requires both to discover the skill).
- Preserve the catalog layout (`skills/<name>/SKILL.md`) and the relative links
  between `SKILL.md`, `guidelines/`, and `references/`.
- Keep the skill product- and stack-agnostic; do not hardcode assumptions about a
  specific app.

## Validate changes

After editing, confirm the CLI still discovers the skill:

```bash
npx skills add NoelOliveira1982/apple-app-review-skill --list
```
