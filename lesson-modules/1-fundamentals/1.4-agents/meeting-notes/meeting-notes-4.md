DESIGN REVIEW - DARK MODE IMPLEMENTATION
Date: October 9, 2024
Attendees: Jordan Kim (Head of Design), You (Senior PM), Frontend team lead, UX Designer (Amy)

DISCUSSION:
Jordan walked through dark mode designs. Team reviewed color palette, contrast ratios, accessibility standards. All WCAG AAA compliant - excellent work.

Discussed implementation approach: system preference default vs. manual toggle. Decided on both - respect system preference, but allow manual override. Toggle in user settings menu.

Reviewed edge cases: embedded images/screenshots, syntax highlighting in code blocks, Figma embeds. Most handled well, but Figma embeds look washed out in dark mode. Amy to follow up with Figma team about dark mode embed support.

Frontend lead estimated 2-3 weeks implementation time. Some components need refactoring to support theming. Suggests shipping dark mode in phases: core UI first, then integrations/embeds.

ACTION ITEMS:
- Jordan to finalize color tokens in design system by Oct 12
- Frontend lead to create implementation plan with phases by Oct 11
- Amy to contact Figma about dark mode embed support
- You to update dark mode PRD with phased rollout approach
- Frontend team to begin implementation week of Oct 14

DECISION: Ship dark mode in 2 phases. Phase 1 (core UI) by Nov 15. Phase 2 (integrations) by Dec 1.

---

## Meeting Summary

### Key Decisions

- Implement dark mode with **both** system preference detection and manual user override via a toggle in the settings menu.
- Ship dark mode in **two phases**: Phase 1 (core UI) by November 15; Phase 2 (integrations/embeds) by December 1.
- Color palette and contrast ratios are approved — all designs are WCAG AAA compliant.

### Action Items

- **Jordan Kim** — Finalize color tokens in the design system by October 12.
- **Frontend Lead** — Create a phased implementation plan by October 11; begin implementation the week of October 14.
- **Amy (UX Designer)** — Contact Figma about dark mode embed support.
- **You (Senior PM)** — Update the dark mode PRD to reflect the phased rollout approach.

### Blockers

- **Figma embeds appear washed out in dark mode** — root cause is a lack of dark mode support in Figma's embed API. Resolution depends on Figma's response to Amy's outreach; this is an external dependency outside the team's control.
- **Component refactoring required** — several UI components need rework to support theming before implementation can begin, adding scope to the frontend estimate.

### Next Steps

1. Amy contacts Figma team regarding dark mode embed support (immediate).
2. Frontend lead delivers phased implementation plan by October 11.
3. Jordan finalizes color tokens in design system by October 12.
4. PM updates dark mode PRD with phased rollout by October 12.
5. Frontend team kicks off Phase 1 (core UI) implementation the week of October 14.
6. Monitor Figma embed situation; assess whether Phase 2 timeline (December 1) needs adjustment based on Figma's response.
