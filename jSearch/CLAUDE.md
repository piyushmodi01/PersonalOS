# Job Search — Project Context

## Who I am
Senior Product Designer, 9 years. Currently contracting at Apple via Red Oak Tech.
Three pillars: **Design Systems · Enterprise UX · Design Engineering**
Target: Senior IC only. Primarily Apple FTE, open to other companies.

## Positioning
- **Design Systems:** Atlas (built from scratch), Parula (MathWorks), Copal.ai DS, Tapestry — four roles with real ownership
- **Enterprise UX:** Places Central — sole designer across 8+ interconnected products
- **Design Engineering:** Accessibility Checker, Design Agent, AG Grid Builder, Sketch plugins, vibe coding

**Key narrative:** Contract designer who operated at FTE scope.

## Resume Rules
- No em dashes anywhere. Use colons or plain sentence breaks.
- No AI-sounding filler: no "leveraged", "spearheaded", "collaborated to", "successfully"
- Direct, punchy bullets. One idea per bullet.
- Do not fake or exaggerate experience.
- NDA rule: never name Apple products by name in any generated/tailored resume. "Internal enterprise platform" is fine. This applies to internal codenames too, e.g. "Atlas" → "Internal Design System" (Atlas is fine as-is only in experience-master.md, the source of truth).
- Employer at Apple = Red Oak Tech (the actual contracting firm). Not Apple directly.
- No summary sections unless it's a design systems role.
- Write bullets from the persona of a senior technical recruiter at a top tech company: rewrite for results-driven, outcome-focused impact, not just task description.
- Language must land with both ATS parsing and human reviewers skimming, not optimized for one at the expense of the other.

## Resume Workflow
1. Evaluate fit (score + honest gaps) — user decides whether to proceed
2. Build tailored MD
3. User approves MD
4. Build ATS-safe single-column HTML
5. Add to applications.json + tracker

## ATS HTML Rules
- Single column, no CSS grid sidebar
- Arial font, plain semantic HTML
- Skills as plain comma-separated text with bold label (no pills)
- Print CSS: padding 14mm 16mm, max-width 100%, white background
- Print button fixed bottom-right

## File Structure
```
jSearch/
  CLAUDE.md                        ← this file
  experience-master.md             ← full work history, source of truth, never trim
  generic-tight.md                 ← generic resume MD
  linkedin.md                      ← finalized LinkedIn copy
  brand-tone-guidelines.md         ← voice and positioning
  applications.json                ← tracker data
  tracker.html                     ← dashboard (reads applications.json)
  resumes/
    generic-draft.md
    generic-tight.md
    1-apple-hid-instructional.md
    1-apple-hid-instructional-ats.html
    2-apple-creator-studio.md
    2-apple-creator-studio-ats.html
    3-apple-wallet-pay.md          ← MD only, decided not to submit
    4-apple-ads-business.md
    4-apple-ads-business-ats.html
    5-instacart-design-systems-ats.html
```

Numbering = order applied. Generic files are not numbered.

## Applications Status

| # | Role | Company | Role Number | Status |
|---|------|---------|-------------|--------|
| 1 | Product Designer, HID Instructional Products | Apple | 200613718-0836 | Applied |
| 2 | Product Designer, Creator Studio | Apple | 200646780-0836 | Applied |
| 3 | Product Designer, Wallet & Apple Pay | Apple | 200654821-0836 | Skipped |
| 4 | Product Designer, Ads & Business Tools | Apple | 200624613-0836 | Applied |
| 5 | Sr. Product Designer II, Design Systems | Instacart | — | Applied |

## Fit Scoring Framework
3 JD themes → pillar that leads → per-role strategy

- **Strong (8+):** Lead straight, no reframing needed
- **Moderate (6–7):** Apply with deliberate reframing
- **Weak (<6):** Don't apply unless user decides otherwise

## Known Gaps to Watch
- Figma: Sketch-native. Instacart and most non-Apple companies are Figma-first. Be upfront.
- Storybook: no documented experience.
- Payments/fintech: no background.
- Consumer creative apps (FCP, Keynote-level): enterprise background is the opposite.

## Tracker
Open `tracker.html` in browser. Update `applications.json` to change statuses or add roles.
Status options: Applied, Phone Screen, Interview, Final Round, Offer, Rejected, Withdrawn
