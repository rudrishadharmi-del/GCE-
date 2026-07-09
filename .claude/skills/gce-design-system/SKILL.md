---
name: gce-design-system
description: >-
  Grayscale mid-fi design system for GCE (refurbished semiconductor equipment).
  READ THIS BEFORE generating ANY design, page, screen, mockup, wireframe,
  UI, component, or HTML/CSS for the GCE project — and before pushing any page
  into the GCE Figma file. It pins the palette (pure greyscale), typography
  (Neue Plak display + Inter body), layout patterns, and mid-fi conventions so
  every new page matches the approved homepage. Triggers on: "design", "mid-fi",
  "midfi", "mockup", "wireframe", "page", "screen", "layout", "landing",
  "greyscale/grayscale", "Neue Plak", "Inter", GCE, or a GCE figma.com link.
---

# GCE Design System — Greyscale Mid-Fi

Every GCE page must look like it came from the **same studio as the approved
homepage**. Before you design anything, open the canonical example and match it.

**Canonical reference (always look at this first):**
`examples/homepage.html` — the approved mid-fi homepage. It is the source of
truth for spacing, hierarchy, component shapes, and tone. When in doubt, copy a
pattern from it rather than inventing one.

**Reusable tokens:** `assets/tokens.css` (import or inline it — never hard-code hex).

---

## Non-negotiables (the request pinned these — do not "improve" them)

1. **Greyscale only.** Black, white, and the neutral ramp in `tokens.css`. No
   hue, no accent color, no colored status pills. Emphasis comes from **weight,
   size, and a single dark band**, never from color.
2. **Type roles are fixed.**
   - **Display / headings → Neue Plak** (`--font-display`). Set it **light
     (300)** at large sizes; put the emphasized clause in **bold (700)** inside
     the same heading (e.g. "One partner, from the first build to **the support
     that never stops.**").
   - **Body / UI / labels / data → Inter** (`--font-body`).
   - Never use Neue Plak for body copy or Inter for large display headings.
3. **Mid-fi, not hi-fi.** No photography, no illustration, no gradients-as-art.
   Images are greyscale **placeholder boxes** (`.ph`) with the image glyph.
   Corners are near-square (`--radius: 2px`) — never `rounded-lg`/pill cards.
4. **Match the homepage layout language.** Same header, same section rhythm,
   same eyebrow style, same card grids, same footer.

---

## The layout grammar (reuse these, in this order of preference)

Pull the actual markup from `examples/homepage.html`; the summary:

- **Container:** `.wrap` (max 1200px) + `.section` (vertical rhythm). Full-bleed
  bands break out; content stays in `.wrap`.
- **Eyebrow label:** `<p class="eyebrow">Section Name</p>` — uppercase, tracked,
  auto-prefixed with a `+`. Every section opens with one.
- **Section heading:** `.h2` in Neue Plak light, with a **bold clause** for the
  point. Big landing statements use `.display`.
- **Hairline dividers** (`<hr class="rule">`) between light sections — not heavy
  boxes.
- **Card grids:** `.grid` with `--4` / `--3` / `--2`. Cards are hairline-bordered,
  square, with an index (`01`), a Neue-Plak-medium title, muted Inter body, and a
  `.more` "→" link. Use them for routers, feature sets, market grids.
- **One dark band per page** (`.band`, background `--ink`) for the single most
  important CTA or "see it live" moment. Don't overuse dark — it loses impact.
- **Comparison table** (`.cmp`): the GCE-favored column gets the `.hl` class.
- **Testimonial** (`.quote`): Neue Plak light quote + attribution + placeholder.
- **Contact / footer:** reuse the homepage's exactly; don't redesign them.

Full token list and every component snippet live in:
- `references/design-tokens.md`
- `references/components.md`

---

## Workflow — building a new GCE page

1. **Read `examples/homepage.html`** and skim `references/components.md`.
2. Start from `assets/tokens.css` (inline it for standalone files).
3. Reuse the header + footer verbatim; assemble the body from the components
   above using the copy/structure the user gives you.
4. Keep the section order the user provides, but every section still gets:
   eyebrow → Neue Plak heading (with bold clause) → content → optional `.more`.
5. **Self-check before finishing** (see checklist below).
6. If the destination is Figma, follow **Pushing to Figma** below.

## Pushing to Figma

When asked to place a page into the GCE Figma file:
1. Build the page as HTML/CSS using this system first (so it's reviewable).
2. Use the Figma MCP tools. **Read `/figma-generate-design` (or
   `skill://figma/figma-generate-design/SKILL.md`) before calling `use_figma`** —
   it is mandatory for code→Figma.
3. Preserve greyscale + the Neue Plak/Inter split as Figma text styles; map the
   `.ph` boxes to placeholder frames, not real images.

---

## Self-check (must all pass)

- [ ] Zero color — only greys from `tokens.css`? (No accent, no colored pills.)
- [ ] Headings are Neue Plak light with a bold emphasis clause; body is Inter?
- [ ] Every section opens with a `+ EYEBROW` label?
- [ ] Images are `.ph` placeholders, not real/photographic assets?
- [ ] Corners near-square; no `rounded-lg`, no drop shadows as decoration?
- [ ] Exactly one dark band, used on the primary CTA moment?
- [ ] Header + footer match the homepage?
- [ ] Card grids hairline-bordered, square, with eyebrow/title/body/→ pattern?
- [ ] Responsive: grids collapse, nav hides, no horizontal body scroll?
- [ ] Keyboard focus visible; tables wrapped in `.cmp-scroll`?
