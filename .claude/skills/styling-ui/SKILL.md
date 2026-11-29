---
name: styling-ui
description: Use when writing or changing styles, colours, spacing, typography, themes, layout, responsive behaviour, animations, transitions, conditional class names or component variants for the Classic view or any DOM UI over the 3D canvas, such as panels, the top bar, chips, menus and tooltips.
---

# Styling UI

## Overview

Style with Tailwind CSS, themed from the design tokens, so every colour, size and radius has one source. Every UI change meets WCAG 2.2 AA.

## Tools

| Need | Use |
|---|---|
| Styles | Tailwind CSS v4, through `@tailwindcss/vite` |
| Conditional class names | `clsx`, through the `cn()` helper |
| Two Tailwind classes that conflict | `tailwind-merge`, inside `cn()` |
| Component variants (intent, size, state) | `cva` from `class-variance-authority` |
| Animation of DOM UI in the room | Motion for React (package `motion`, formerly Framer Motion) |
| Simple transitions, and all animation on the Classic page | Tailwind transition utilities behind `motion-safe:` |
| Animation of 3D objects | `useFrame` in React Three Fiber, not Motion |

- Check the current version of each package before you install it. Record what you install in the decision log in doc 06.
- The Classic page sends no React to the browser, so Motion cannot run there. `cn()` and `cva` run at build time there, which is fine.

## Tokens

**Current state:** Tailwind is not installed yet, and `src/styles/tokens.css` holds plain CSS variables. The first Tailwind step does these three things, after Mohini says yes:

1. Check with `npm view @tailwindcss/vite peerDependencies` that it supports Vite 8. If it does not, stop and ask Mohini.
2. Move the tokens into an `@theme` block.
3. Check `global.css`. A rule outside a cascade layer overrides Tailwind's utilities, so move it into a layer or remove it.

**After that step:**

- The tokens from doc 12 live in `src/styles/tokens.css` as an `@theme` block. Each token is then a utility class (`bg-gold`) and a CSS variable (`var(--color-gold)`).
- three.js cannot read CSS variables, so `src/room/scene/colors.ts` mirrors the 3D colours. Change both together.
- A new colour goes into `tokens.css` and doc 12 first. Never put a raw hex value in a component.
- Write plain CSS only for what utilities cannot do, such as print rules and `::marker`.

## Pattern

```ts
// src/lib/cn.ts: joins class names, drops false ones, and lets the later Tailwind class win.
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export const cn = (...inputs: ClassValue[]) => twMerge(clsx(inputs));
```

```tsx
const button = cva('inline-flex min-h-11 items-center rounded-button px-4 font-bold', {
  variants: {
    intent: {
      primary: 'bg-gold text-on-gold',
      secondary: 'border border-line bg-surface',
    },
  },
  defaultVariants: { intent: 'secondary' },
});

<a className={cn(button({ intent: 'primary' }), isCurrent && 'underline', className)} />;
```

## Motion

- Wrap the room UI in `<MotionConfig reducedMotion="user">`, so Motion respects `prefers-reduced-motion`.
- Put Tailwind animations behind `motion-safe:`.
- Take durations and easing curves from the motion table in doc 12.

## Accessibility (WCAG 2.2 AA)

- Contrast in light and dark: 4.5:1 for body text, 3:1 for large text and UI borders that carry meaning. Accent colours are decoration (bars, dots, rules). Use one as text only after you check its contrast.
- A border that is the only visible edge of a control needs 3:1 against the background (WCAG 1.4.11). `--line-light` (1.25:1 on white) and `--line-dark` (about 1.5:1 on `--bg`) are too faint for that, so use them only for decoration, such as dividers.
- The focus ring from `global.css` shows on every control.
- Targets are 44 px or larger.
- No sideways scroll at 320 px. Check at 1440 × 900 and 390 × 844.
- Never show information by colour alone.
- After the change, tell Mohini what you changed for accessibility and why.

## Choices that belong to Mohini

If a styling choice is not in doc 06 or in this skill, ask Mohini before you build. That covers a new library, a new font, a UI kit and a change of approach. Record her answer in the decision log in doc 06.

## Common mistakes

| Mistake | Fix |
|---|---|
| A chain of ternaries in `className` | `cn()`, or `cva` for variants |
| Two classes that conflict (`p-2 p-4`) without `cn()` | `cn()` lets the later class win |
| Motion on the Classic page | Tailwind transitions behind `motion-safe:` |
| A raw hex value | Add a token first |
| An accent colour as text on a light background | Ink text, with the accent as a small light |
