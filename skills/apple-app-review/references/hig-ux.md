# HIG / UX checks (maps to guideline 4)

Apple rejects apps for experience problems, not just policy. These checks come from
the Human Interface Guidelines and the practical "minimum functionality" /
"completeness" bars. Verify against screenshots, a build, or the UI code.

Reference: https://developer.apple.com/design/human-interface-guidelines/

## Completeness & dead ends (also 2.1 / 4.2)
- [ ] No placeholder/lorem text, empty states without guidance, or "coming soon"
      buttons.
- [ ] Every button/link/tab leads somewhere functional; no dead ends or broken
      navigation.
- [ ] Login screen isn't the whole app; the reviewer can reach real content (demo
      account / demo mode).
- [ ] Error states are handled gracefully (no raw stack traces, no infinite
      spinners, offline handling).

## Platform conventions
- [ ] Uses standard navigation patterns (tab bar, nav bar, back gesture) rather than
      reinventing them confusingly.
- [ ] Respects **safe areas** / notch / Dynamic Island / home indicator; content not
      clipped or hidden under system UI.
- [ ] Supports the device orientations it claims; iPad build isn't a stretched
      iPhone app if submitted as iPad-compatible.
- [ ] Tap targets are adequately sized; controls are reachable.
- [ ] Doesn't override system gestures, volume, or Ring/Silent (ties to 2.5.9).

## Permissions & onboarding UX
- [ ] Permissions are primed in context, with explanation, and only when needed.
- [ ] No forced sign-up wall before the user can see value, unless the app is
      inherently account-based (and even then, allow browsing where possible).
- [ ] No requiring push/location/tracking to proceed (ties to 5.1.2).

## Sign in with Apple presentation (when 4.8 applies)
- [ ] If third-party logins are shown, the equivalent private login (e.g. Sign in
      with Apple) is presented with equal prominence and follows the SiwA button
      guidelines (style, size, localized title).

## In-app purchase presentation (when 3.1 applies)
- [ ] Subscription screens show title, duration, price, what's included, and links
      to Terms (EULA) and Privacy Policy before purchase.
- [ ] A visible **Restore Purchases** control exists.
- [ ] No dark patterns: pre-selected expensive plans, hidden close buttons, or
      misleading high-pressure countdown timers.

## Accessibility (quality signal; can contribute to rejection/quality flags)
- [ ] Key controls have accessibility labels; supports Dynamic Type where feasible;
      sufficient color contrast; doesn't rely on color alone.

## "Repackaged website" smell (4.2)
- [ ] App provides native value beyond a WebView of an existing site (offline,
      native UI, device features, notifications). A pure web wrapper is rejected.

## Visual quality
- [ ] App icon is polished, original, and matches store assets; no placeholder icon.
- [ ] No broken layouts, overlapping text, low-res images, or untranslated strings
      in a localized build.
