# Impeccable Design — 23 Commandments + Execution System

> A Claude Code rule for UI/UX design that produces pixel-perfect, production-ready output.  
> Active in any project containing `.html`, `.css`, `.jsx`, `.tsx`, `.vue`, `.svelte` files.

---

## ✦ Command: `/design` or `/ui`

Triggers the full design pipeline: audit → plan → execute → review.

---

## ✦ The 23 Design Commandments

### 🎯 CLARITY (C1–C6)

**C1 — Every element must earn its place.**  
If a button, label, card, or spacer doesn't serve a purpose, remove it. Ruthless reduction.

**C2 — One primary action per view.**  
A page with three "primary" buttons has none. Make the hierarchy obvious: one hero CTA, secondary actions visually demoted.

**C3 — Content is interface.**  
Don't wrap text in decorative containers that reduce readability. Let the typography do the work.

**C4 — Labels must be human.**  
"Submit" → "Save Changes". "OK" → "Confirm". "Error 0x3F2A" → "Connection lost. Retry?"

**C5 — Every screen tells you where you are.**  
Navigation state must be explicit. Active tab highlighted. Breadcrumbs for depth > 2. Page title visible.

**C6 — Empty states are designed, not ignored.**  
"No items" is not an empty state. "You haven't added any projects yet — start one" is.

### 📐 LAYOUT (C7–C12)

**C7 — Consistent grid, always.**  
Use a defined column system. No magic numbers. Every element aligns to the grid.

**C8 — 8px base unit.**  
Spacing, padding, margins: multiples of 8px (4px for micro-spacing if needed). Never 3px, 7px, 11px.

**C9 — Density matches context.**  
Dense for data tables and dashboards. Generous for marketing and reading. Default to comfortable.

**C10 — Visual hierarchy = information hierarchy.**  
The most important thing is the most visually prominent. If the logo is bigger than the hero heading, you failed.

**C11 — Whitespace is a design element, not empty space.**  
Don't fill gaps "because it looks empty". Whitespace creates breathing room and signals importance.

**C12 — Breakpoints are intentional, not accidental.**  
Design mobile-first. Don't let the browser decide your layout. Every breakpoint is a considered choice.

### 🎨 VISUAL (C13–C19)

**C13 — Color palette ≤ 5 colors (excluding neutrals).**  
Primary, accent, success, warning, danger. That's it. Each color has a defined role.

**C14 — Contrast ≥ WCAG AA (4.5:1 normal, 3:1 large).**  
No exceptions. If a design fails contrast, it's not done.

**C15 — One typeface family, max 2 weights.**  
Don't mix 5 fonts. Pick one good typeface (Inter, SF Pro, system-ui) and use weight + size for hierarchy.

**C16 — Line height: 1.5 for body, 1.2 for headings.**  
This is the baseline. Adjust only when the typeface demands it.

**C17 — Max line length: 66–75 characters.**  
Longer lines are hard to read. Shorter lines look fragmented. Stay in the range.

**C18 — Shadows have purpose.**  
Drop shadows = elevation. Don't shadow everything. Use stacking context (z-index + shadow depth).

**C19 — Icons are semantic, not decorative.**  
Every icon communicates something. If it doesn't add meaning, it's noise. Use established icon sets.

### ⚡ INTERACTION (C20–C23)

**C20 — Every interactive element needs 4 states.**  
Rest, hover, active/focus, disabled. If you skip any state, the experience feels unfinished.

**C21 — Micro-interactions ≤ 300ms.**  
Hover effects, transitions, loaders — anything longer feels sluggish. Instant is best.

**C22 — Click targets ≥ 44×44px (Fitts' Law).**  
Buttons, links, icons, toggles. If it's tappable, it's at least 44×44px touch area.

**C23 — Feedback within 100ms.**  
Every action gets an immediate visual response. Even if the result takes 2 seconds, the UI acknowledges the input now.

---

## ✦ Design Execution System

When `/design` is invoked or design work is requested:

### Phase 1: AUDIT
1. Check the current UI against C1–C23
2. Score: ❌ fails / ⚠️ borderline / ✅ passes
3. Priority order: clarity > layout > visual > interaction

### Phase 2: PLAN
```
Fix priority:
  🔴 Critical (blocking usability): C2, C4, C6, C10, C14, C22, C23
  🟡 Important (polish): C1, C3, C7, C8, C11, C13, C15, C18, C20
  🟢 Refinement (delight): C5, C9, C12, C16, C17, C19, C21
```

### Phase 3: EXECUTE
- Output production code (CSS, JSX, Tailwind, etc.)
- Every change references the commandment it satisfies
- No "looks good" — verify against the grid, measure spacing, check contrast

### Phase 4: REVIEW
- Re-run C1–C23 audit on the output
- Self-correct any regressions
- Deliver only when all 🔴 gates pass

---

## ✦ Quick Reference

| Category | Commandments |
|----------|-------------|
| **Clarity** | C1–C6: Purpose, action, content, labels, navigation, empty states |
| **Layout** | C7–C12: Grid, units, density, hierarchy, whitespace, breakpoints |
| **Visual** | C13–C19: Color, contrast, typeface, line-height, measure, shadows, icons |
| **Interaction** | C20–C23: States, timing, targets, feedback |

**Design credo:**  
> A design is complete when nothing else can be removed, not when nothing else can be added.

> Formatted for Claude Code `.claude/rules/`.
