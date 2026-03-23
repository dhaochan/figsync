# figsync — Figma-to-Storybook Conversion Skill

You are converting a Figma component into a production-ready React + TypeScript Storybook component. Apply every rule below before writing any code.

---

## Step 0 — Read Figma first (MANDATORY)

NEVER write code without first calling `get_design_context` on the specific Figma node.
Extract from the Figma output:
- Exact dimensions (width, height, padding, gap)
- Font: family, size, weight, line-height, letter-spacing
- Colors: fills, borders, text (use rgba() values exactly)
- Shadows: identify the named shadow (Raised Soft / Raised Faint) and map to the correct token
- Border radius values
- Number of rows/columns in the layout
- Every icon button — count them, name them, note their states
- States and variants listed in the Figma panel

---

## Step 1 — Structural rules

**Composite containers must never borrow sub-panel inputs**
If a large panel (e.g. FullLiha) contains an input, check which Figma component that input belongs to. Do NOT reuse an input component designed for a different surface. Build it inline or create a dedicated sub-component.

**Wire props end-to-end**
Every visible Figma text node (title, subtitle, label) needs a prop wired from the top-level component down to the exact element that renders it. Trace the full chain before writing code.

**Single-row vs two-row layout**
Count the rows in the Figma input/action area. Do not add a second row of action icons (attach, mention, job link) unless they visibly appear in the Figma node.

---

## Step 2 — Typography

| Use case | Font family | Size | Weight |
|---|---|---|---|
| Panel headers (FullLiha title) | SF Pro Display (`--font-family-display`) | 24px | 600 |
| Mini panel brand label | SF Pro Display (`--font-family-display`) | 20px | 600 |
| Body, inputs, secondary UI | SF Pro Text (`--font-family-base`) | 14px | 400 |
| Subtext, metadata | SF Pro Text (`--font-family-base`) | 12px | 400 |
| Uppercase labels/badges | SF Pro Text (`--font-family-base`) | 10px | with `textTransform: uppercase` + `letterSpacing` |

**Never use 8px, 9px, or 11px — these are off the scale.**

**Subtitle separator:** use a `<div>` vertical rule, never a `|` text character:
```tsx
<div style={{ width: 1, height: 16, background: 'rgba(0,0,0,0.2)', margin: '0 8px', flexShrink: 0 }} />
```

---

## Step 3 — Design tokens

Map Figma shadow names to tokens:
```css
--shadow-raised:       0px 0px 1px rgba(140,140,140,0.2), 0px 4px 12px rgba(140,140,140,0.2); /* Raised Soft — panels */
--shadow-raised-faint: 0px 0px 1px rgba(140,140,140,0.2), 0px 4px 12px rgba(0,0,0,0.15);     /* Raised Faint — toasts/NBA */
```

Key token values:
- Primary: `#2962FF` hover: `#003CE0`
- Border: `#BED1FE` | Subtle bg: `#FAFBFF` | Chat bubble: `#EBF1FF`
- Border radius: xl=24px, lg=16px, sm=4px, full=999px
- Font body: `var(--font-family-base)` | Font display: `var(--font-family-display)`

---

## Step 4 — Icons

NEVER inline SVGs in components. All icons live in `src/assets/icons.tsx`.

If a Figma component uses an icon not yet in the library, add it to `src/assets/icons.tsx` first, then import it.

**Count icon buttons from Figma — match exactly.**
Example: FullLihaHeader has 4 right icons (checklist, settings, minimize, close), not 2.

**Active state icons:** if Figma shows a highlighted/active icon state, implement a boolean prop (e.g. `checklistActive`) that applies a background and color change:
```tsx
style={{
  background: checklistActive ? 'rgba(41,98,255,0.1)' : 'none',
  color: checklistActive ? 'var(--liha-primary, #2962FF)' : 'rgba(0,0,0,0.6)',
}}
```

---

## Step 5 — States and variants

**`type` prop semantics for input components:**
- `type="expand"` → shows ExpandIcon — used when the panel can grow (mini panel)
- `type="collapse"` → shows MicrophoneIcon — used in the full panel (voice input)

**State props:** `default | hover | focus | loading` — derive border and opacity changes from these:
```tsx
border: `1px solid ${isFocused ? 'rgba(0,0,0,0.3)' : 'rgba(140,140,140,0.2)'}`
```

---

## Step 6 — Component file structure

Every component follows this exact pattern:
```
src/components/[Name]/[Name].tsx       # component logic
src/components/[Name]/[Name].types.ts  # TypeScript interfaces
src/stories/[Name].stories.tsx         # Storybook stories
```

Some components export multiple named exports from one file (LihaHeader, MiniLihaInput, LihaLegal, LihaNotif, LihaChatSuggestedPrompt, LihaChatTaskCardHrSuggestion).

---

## Step 7 — Execution order

Apply changes in this dependency order to avoid TypeScript errors:

1. **Icons** (`src/assets/icons.tsx`) — add any missing icons
2. **Tokens** (`src/styles/tokens.css`) — add/fix any missing tokens
3. **Types** (`[Name].types.ts`) — update all prop interfaces
4. **Components** (`[Name].tsx`) — implement against updated types
5. **Stories** (`[Name].stories.tsx`) — update to match new prop signatures
6. Run `npx tsc --noEmit` — must return zero errors before done
7. Update `src/stories/CONVERSION_RULES.md` with any new patterns discovered

---

## Step 8 — Hard rules (NEVER violate)

- NEVER write code before reading the Figma node
- NEVER inline SVGs in components — add to `src/assets/icons.tsx`
- NEVER use Tailwind in component files — inline `style={{}}` objects only
- NEVER install dependencies outside the approved stack without asking
- NEVER write files outside `src/`
- NEVER skip the TypeScript check
- NEVER borrow an input/header component designed for a different panel size
- NEVER use font sizes not on the scale (8, 9, 11px are forbidden)
