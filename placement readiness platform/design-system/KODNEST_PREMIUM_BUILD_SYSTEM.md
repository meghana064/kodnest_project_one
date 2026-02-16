# KodNest Premium Build System

A design system for a serious B2C product. Calm, intentional, coherent, confident.

---

## 1. Design Philosophy

- **Calm** — No visual noise. Every element earns its place.
- **Intentional** — Every choice supports clarity and task completion.
- **Coherent** — One voice. No drift between pages or components.
- **Confident** — Restraint as strength. No hype, no decoration for its own sake.

**Do not use:** Gradients, glassmorphism, neon colors, decorative animations, playful or hackathon-style visuals.

---

## 2. Color System

Use a maximum of four colors across the entire system.

| Role        | Hex       | Usage                                      |
|------------|-----------|--------------------------------------------|
| Background | `#F7F6F3` | Page and card backgrounds (off-white)      |
| Primary    | `#111111` | Headings, body text, primary UI            |
| Accent     | `#8B0000` | Primary actions, key highlights, links     |
| Success    | Muted green  | Success states, confirmations, completed   |
| Warning    | Muted amber  | Warnings, in-progress, attention needed   |

**Success:** Use a muted green (e.g. `#4A5D4A` or equivalent). No bright lime or neon.  
**Warning:** Use a muted amber (e.g. `#8B7355` or equivalent). No bright orange or yellow.

No additional palette colors. No gradients.

---

## 3. Typography

### Headings
- **Font:** Serif. Large, confident, generous letter-spacing and line-height.
- **Sizes:** One clear scale (e.g. 2rem / 1.75rem / 1.25rem). No random sizes.
- **Spacing:** Ample space above and below. Headings lead; they are not cramped.

### Body
- **Font:** Clean sans-serif. No decorative or display fonts.
- **Size:** 16–18px for body copy.
- **Line height:** 1.6–1.8.
- **Measure:** Max 720px for text blocks. Never full-width paragraphs on wide layouts.

No decorative fonts. No one-off font sizes. Stick to the scale.

---

## 4. Spacing System

Use only this scale. Never use arbitrary values (e.g. 13px, 27px).

| Token   | Value |
|--------|-------|
| Space 1 | 8px   |
| Space 2 | 16px  |
| Space 3 | 24px  |
| Space 4 | 40px  |
| Space 5 | 64px  |

Whitespace is part of the design. Prefer Space 3–5 between major sections.

---

## 5. Global Layout Structure

Every page follows this structure, in order:

```
[ Top Bar ]
[ Context Header ]
[ Primary Workspace (70%) | Secondary Panel (30%) ]
[ Proof Footer ]
```

### 5.1 Top Bar
- **Left:** Project name (text only, no logo clutter).
- **Center:** Progress indicator — "Step X / Y" (e.g. Step 2 / 5). Clear and minimal.
- **Right:** Status badge with one of: **Not Started** | **In Progress** | **Shipped**. Single source of truth for step state.

### 5.2 Context Header
- **Headline:** Large serif, one line when possible. States the purpose of the step.
- **Subtext:** One line. Clear, no hype. Explains what the user will do or see.
- No marketing language. No exclamation points for decoration.

### 5.3 Primary Workspace (70% width)
- Where the main product interaction happens.
- Clean cards, predictable components. No crowding.
- Use spacing scale. No dense clusters of controls.

### 5.4 Secondary Panel (30% width)
- **Step explanation:** Short. One short paragraph or bullet list.
- **Copyable prompt box:** Monospace or clear font. One-tap copy.
- **Actions:** Copy | Build in Lovable | It Worked | Error | Add Screenshot. Calm styling; no competing visual weight.
- Same border radius and hover behavior as the rest of the system.

### 5.5 Proof Footer (persistent)
- Checklist style. Each item is a checkbox that requires user proof input.
- **Items:** □ UI Built | □ Logic Working | □ Test Passed | □ Deployed
- Stays at bottom. Visible but not dominant. Same spacing scale.

---

## 6. Component Rules

### Buttons
- **Primary:** Solid deep red (`#8B0000`). One primary action per block.
- **Secondary:** Outlined. Same border radius as primary. For secondary actions.
- **Hover:** Same treatment everywhere (e.g. slight darkening or opacity change). 150–200ms ease-in-out.
- **Border radius:** One value for all buttons (e.g. 4px or 6px). No mixing.

### Inputs
- Clean borders. No heavy shadows.
- Clear focus state (e.g. border color change or thin ring). Same transition as buttons.
- Labels above or clearly associated. No placeholder-only labels for critical fields.

### Cards
- Subtle border. No drop shadows.
- Padding from spacing scale (e.g. Space 2 or Space 3). Balanced on all sides.

### Consistency
- Same hover effect and border radius everywhere. No one-off “special” components.

---

## 7. Interaction Rules

- **Transitions:** 150–200ms, ease-in-out only. No bounce, no parallax, no decorative motion.
- Use for: hover, focus, panel open/close, tab switch. Do not animate for the sake of animation.

---

## 8. Error & Empty States

### Errors
- Explain what went wrong in plain language.
- Provide the next step to fix it. Never blame the user.
- Use muted warning color if needed. No red blasts or alarming imagery.

### Empty states
- Provide a clear next action (e.g. “Add your first item” with a single primary button).
- Never leave a section feeling dead. One sentence + one action is enough.

---

## 9. Summary

- **Colors:** Background, primary text, accent (deep red), success (muted green), warning (muted amber). Max four in use.
- **Type:** Serif for headings, sans-serif for body. 16–18px, line-height 1.6–1.8, max 720px for text.
- **Space:** 8, 16, 24, 40, 64px only.
- **Layout:** Top Bar → Context Header → 70/30 Workspace/Panel → Proof Footer.
- **Components:** Primary = solid accent; secondary = outlined; same radius and hover.
- **Motion:** 150–200ms ease-in-out only.

Everything must feel like one mind designed it. No visual drift.
