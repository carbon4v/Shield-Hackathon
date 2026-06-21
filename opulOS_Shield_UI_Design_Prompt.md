# opulOS Shield — UI / Visual Design Prompt (Codex)

> **CONTEXT:** opulOS Shield is a working SwiftUI iOS app (tabs: Verify, Check
> Message, Contacts) that protects people from AI-powered **call and text
> impersonation scams**. This prompt is ONLY about visual design — restyle the
> existing screens to look polished and intentional. **Do NOT change any logic,
> data model, navigation structure, or functionality. Only touch styling: colors,
> typography, spacing, components, animation. If a change would alter behavior,
> don't make it.**

---

## DESIGN DIRECTION — "Calm authority"

The emotional job of this app: a scared, rushed person opens it mid-scam. The UI
must feel **calm, trustworthy, and decisive** — the opposite of the panic the
scammer is manufacturing. Not techy-neon, not playful. Think the quiet confidence
of a security desk, not a hacker dashboard. Every screen should lower the user's
heart rate, then give them one obvious action.

Avoid the generic AI-app defaults: do NOT use a pure-black background with a
single neon-green/vermilion accent, and do NOT use a cream + serif + terracotta
look. Use the specific system below.

### Color tokens (define once, reuse everywhere)
- `--ink`        #14181F  (primary text / near-black, slightly blue — calm, not harsh)
- `--surface`    #F7F8FA  (app background, soft off-white — feels safe, not clinical)
- `--card`       #FFFFFF  (cards, with soft shadow)
- `--trust`      #2C6E63  (deep teal-green — the brand/verify color; "verified," safe, confident — NOT neon)
- `--trust-soft` #E3F0ED  (teal tint for verified backgrounds/badges)
- `--alert`      #B4472E  (muted brick-red for high-risk — serious, not alarmist neon)
- `--alert-soft` #F6E4DF  (red tint for warning backgrounds)
- `--caution`    #C08A2D  (amber for medium risk)
- `--muted`      #6B7480  (secondary text, captions)

Use teal (`--trust`) as the signature color — it carries "verified / safe." Red
is used sparingly, only for genuine high-risk results. The palette should feel
reassuring at a glance: mostly soft off-white and deep teal, red only when earned.

### Typography
- Display / screen titles: **SF Pro Rounded, Bold** — rounded softens the security
  context so it feels protective, not corporate-cold. Large (28–34pt), tight line
  height.
- Body: **SF Pro Text, Regular/Medium** — system default, highly legible.
- Data / codes (the verification codes): **SF Mono, Medium**, generously
  letter-spaced and large (40pt+) — the code is a hero moment, treat it like one.
- Use Dynamic Type / scale sensibly so it stays accessible for older users.

### Layout & components
- Generous padding (20–24pt screen margins). Lots of breathing room — calm = space.
- Cards: white, 16pt corner radius, soft diffuse shadow (low opacity, large blur),
  never harsh borders.
- One primary action per screen, as a large full-width rounded button in `--trust`.
  Secondary actions are quiet text buttons.
- Result cards (scam analysis): a colored left-edge accent bar or a soft tinted
  background (`--trust-soft` / `--caution` tint / `--alert-soft`) keyed to risk
  level, a clear risk label in rounded bold, flagged phrases as subtle highlighted
  chips, then plain-English explanation in body text.
- Verification screen: the rotating code is the centerpiece — huge SF Mono, with a
  smooth circular countdown ring in `--trust` around or beneath it.

### Signature element (the one memorable thing)
A **"shield check" confirmation animation**: when a verification succeeds, a teal
shield outline draws itself and a checkmark fills in with a gentle spring + soft
haptic (`.success` notification haptic). When verification FAILS / a scam is
caught, the same shield briefly outlines in `--alert` with a subtle shake and a
warning haptic. This single moment is what users and judges will remember — make
it smooth and confident, never cartoonish. Keep ALL other animation minimal so
this one lands.

### Motion (restraint)
- Gentle, quick transitions (0.2–0.3s, ease-out). Spring only on the shield
  signature moment.
- Respect Reduce Motion: fall back to a simple fade/opacity for the shield moment.
- Do not animate everything — over-animation reads as AI-generated. The shield
  confirmation is the one orchestrated moment; everything else is quiet.

### Copy polish (only if touching labels, keep meaning identical)
- Active voice, sentence case, plain verbs. "Verify caller," not "Initiate
  verification." "This looks like a scam," not "Threat detected."
- Empty states are invitations: e.g. Contacts empty → "Add the people you'd want
  to verify — family, your boss, anyone who might ask you for money."
- Risk results speak plainly: high risk explains *why* in one or two sentences,
  in the app's calm voice, no fear-mongering.

---

## QUALITY FLOOR (non-negotiable)
- Looks correct in light AND dark mode (define dark variants of the tokens:
  deep desaturated-navy surface, lifted ink-to-near-white text, teal stays the
  signature).
- Responsive on small iPhones (SE) through large (Pro Max).
- Visible keyboard focus; tappable targets >= 44pt.
- Dynamic Type doesn't break layouts.

## RULES
- Style only. No logic, model, navigation, or functional changes.
- Define the color/type tokens in ONE shared file and reference them everywhere —
  no scattered hardcoded hex values.
- Make additive/surgical edits; if restyling a view risks its behavior, leave the
  behavior untouched and only adjust appearance.
- Build, run, and visually confirm each screen in both light and dark mode before
  finishing.
