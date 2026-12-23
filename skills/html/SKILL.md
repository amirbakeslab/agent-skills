---
name: html
description: "Use whenever creating, designing, or rendering standalone or inline HTML documents, visual explainers, interactive guides, charts, dashboards, or mockups. Enforces a two-stage design-then-copy workflow (Claude Fable 5.2 designs with copy placeholders, then Gemini 4 Neon writes concise polished prose) and supports an optional `share mode` parameter for tight, low-attention, high-wonder recaps."
---

# HTML Visual & Document Craft (Fable 5.2 -> Gemini 4 Neon)

Whenever the user asks for an HTML page, interactive guide, visual explainer, diagram, dashboard, or inline HTML render, follow this two-stage handoff workflow.

## House Style & Taste Rules (ALWAYS APPLY)

- **No eyebrow text:** Do not put uppercase kicker/eyebrow labels above headlines or sections. Let strong headings and clean hierarchy speak for themselves.
- **No floating decorative dots/circles:** Do not add small status circles or glowing dots next to headings or labels.
- **No em dashes (`—`) and no middots (`·`):** Never use em dashes or middot separators in copy, labels, titles, or SVGs. Use clean punctuation (periods, commas, colons, parentheses) or natural layout spacing instead.
- **No second-person pitch voice (`you`/`your`):** Do not address the reader as "you" or "your" or sound like a product pitch. Write objectively in third-person or concrete factual terms (e.g. "MacBook", "a home machine", "built into the OS").
- **Show, never announce:** Never explicitly write meta-hype labels like "Why it's brilliant", "Why it's cool", or "Seriously, this is the whole setup". Communicate how smart or compelling the topic is inherently and implicitly through clear facts, restrained confidence, and sharp visuals.
- **Professional, share-ready polish:** Every page should look understated, editorial, and ready to send to sharp professional peers.

## Parameters

### `share mode` (optional)

Activate when the user asks for **share mode** (or a shareable version / recap for others). Pass `share mode` explicitly in the Stage 1 design brief and apply it in Stage 2 copywriting:

- **Audience:** Low-attention professional peers who have ~30 to 60 seconds and zero prior context.
- **Goal:** Give clean **context**, **explain** how it works, and let the reader **feel how clever it is** implicitly. **Nothing extra.**
- **Tone:** Reads like a crisp, understated recap of something genuinely clever. Confident, effortless, zero hype, zero filler.
- **Design rules (Stage 1: Fable 5.2):**
  - Tight, focused arc: **1. Context / Hook -> 2. The Core Mechanism (one signature visual or interactive aha moment) -> 3. The Payoff (clean takeaways, implied rather than announced)**.
  - **Cut everything extra:** No reference cheat sheets, no flag-by-flag command inspectors, no hardening/setup checklists, no side quests, no filler cards, no sprawling appendices.
  - Keep vertical height compact, typography bold and scannable, and every visual element earning its pixels in under 5 seconds.
- **Copy rules (Stage 2: Gemini 4 Neon):**
  - Crisp, vivid, understated prose with zero em dashes, zero middots, zero eyebrow kickers, and zero self-congratulatory labels.
  - Short sentences, immediate intuition before any technical term, zero caveats or tangent notes.

---

## Stage 1: Design & Structure (`claude-fable-5-2`)

- **Model:** Claude Fable 5.2 (`providerInstanceId: "claudeAgent"`, `model: "claude-fable-5-2"`).
- If you are **not** `claude-fable-5-2`, call `orchestrator_capabilities` (if not yet called in this thread) and delegate Stage 1 via `delegate_task` (`role: "design"`, `mode: "async"`, then wait for the automatic completion wakeup).
- **Responsibilities of Fable 5.2:**
  - Design and build the complete, self-contained HTML file (inline `<style>`, `<script>`, and crisp inline `<svg>` diagrams/visuals).
  - Own layout, visual hierarchy, color palette, typography, spacing, responsiveness, micro-interactions, and exact technical values (commands, IPs, numbers, code blocks).
  - Strictly follow all House Style & Taste Rules (no eyebrow text, no floating dots/circles, no em dashes, no middots, professional editorial restraint).
  - If `share mode` is active, enforce the tight **Context -> Explain -> Implicit Payoff** arc and leave out everything extra.
  - **Leave placeholders for all writing/prose** using clear, self-documenting tokens such as `{{COPY: hero_subtitle (1 crisp sentence explaining the setup)}}` or `{{COPY: step_1_body (2 short sentences)}}` wherever narrative copy, headings, explanations, captions, or takeaways belong.
  - When the HTML will be displayed inline in T3 Code via `html_render`, follow T3 render constraints:
    - No background color, outer card, border, banner title, or side padding on `html`, `body`, or the outermost wrapper.
    - Fluid widths fitting 728px desktop and ~360px mobile; no `vh` units or `height: 100%` on `html`/`body`.
    - Use T3 theme CSS variables on `:root` (`--background`, `--foreground`, `--muted`, `--muted-foreground`, `--card`, `--card-foreground`, `--secondary`, `--border`, `--accent`, `--accent-foreground`, `--accent-surface`, `--success`, `--warning`, `--destructive`, `--info`, `--code-background`, `--radius`, `--font-sans`, `--font-mono`) with sensible dark-theme fallback values so the file also looks great if opened standalone.

## Stage 2: Concise, Pretty Copywriting (`gemini-4-neon`)

- **Model:** Gemini 4 Neon (`providerInstanceId: "antigravity"`, `model: "gemini-4-neon"`).
- If you are **not** `gemini-4-neon`, delegate Stage 2 via `delegate_task` (`mode: "async"`), passing the HTML file path, active parameters (e.g. `share mode`), and factual context. If you **are** `gemini-4-neon`, perform Stage 2 directly.
- **Responsibilities of Gemini 4 Neon:**
  - Read the designed HTML file and replace **every** `{{COPY: ...}}` placeholder with concise, polished, professional prose.
  - Strictly enforce all House Style & Taste Rules: zero em dashes (`—`), zero middots (`·`), zero eyebrow text, zero hype/meta-commentary ("Why it's brilliant"). Let the facts carry the awe.
  - Strictly preserve Fable 5.2's visual design, DOM structure, styling, SVG artwork, interactivity, and slot length budgets.
  - Verify zero `{{COPY:` tokens remain anywhere in the file.

## Stage 3: Preview & Render (T3 Code Inline Visuals)

- Before showing an HTML visual inline in chat:
  1. Call `html_preview` with the final HTML to verify visual appearance, zero console errors, and measure `contentHeight`.
  2. Fix any layout, clipping, or contrast issues and re-preview if needed.
  3. Call `html_render` with the final HTML, concise `title`, and measured `height`.
