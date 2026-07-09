# GCE Components

Copy these from `../examples/homepage.html`. This file is the index + intent.

## Eyebrow (every section starts with one)
```html
<p class="eyebrow">Section Name</p>   <!-- renders: + SECTION NAME -->
```

## Section heading (Neue Plak light + bold clause)
```html
<h2 class="h2">One partner, from the first build to <strong>the support that never stops.</strong></h2>
```
The `<strong>` carries the point. Never bold the whole line.

## Buttons (square, monochrome)
```html
<a class="btn" href="#">Schedule a Demo</a>              <!-- solid ink -->
<a class="btn btn--ghost" href="#">Request a Quote</a>   <!-- hairline outline -->
<a class="btn btn--on-dark" href="#">…</a>               <!-- on dark bands -->
<a class="btn btn--on-dark btn--ghost" href="#">…</a>
```

## Placeholder (mid-fi "image here")
```html
<div class="ph"></div>            <!-- greyscale box + image glyph -->
<div class="ph ph--dark"></div>   <!-- on dark grounds -->
```
Give it a height via the parent or an inline `min-height`/`height`. **Never**
drop in a real photo — mid-fi stays as placeholders.

## Card grid (routers, feature sets, market grids)
```html
<div class="grid grid--4">   <!-- or grid--3 / grid--2 -->
  <div class="card">
    <div class="idx">01</div>
    <h3>Card title</h3>
    <p>One or two muted lines of Inter body.</p>
    <span class="more">Call to action</span>   <!-- appends → -->
  </div>
  …
</div>
```
Index numbers (`01`) only when the set is genuinely a sequence or an enumerated
menu; drop them for non-ordered grids (add a `.ph.thumb` instead — see markets).

## Dark band (one per page, the key CTA moment)
```html
<section class="band">
  <div class="wrap section band__grid">
    <div> …eyebrow + h2 + lead + buttons… </div>
    <div class="ph ph--dark"></div>
  </div>
</section>
```

## Comparison table
```html
<div class="cmp-scroll">
  <table class="cmp">
    <thead><tr><th></th><th>Option A</th><th class="hl">GCE</th><th>Option B</th></tr></thead>
    <tbody>
      <tr><td>Row label</td><td>…</td><td class="hl">…</td><td>…</td></tr>
    </tbody>
  </table>
</div>
```
The GCE column always carries `.hl` in both head and body cells.

## Testimonial / case study
```html
<div class="quote">
  <div>
    <blockquote>"Quoted outcome, specific and measurable."</blockquote>
    <div class="by"><b>Role</b> · Organization type</div>
  </div>
  <div class="ph"></div>
</div>
```

## Stats row
```html
<div class="stats">
  <div class="stat"><div class="n">200+</div><div class="l">Customer sites</div></div>
  … (3 stats) …
  <div class="ph"></div>   <!-- map / visual, hidden on mobile -->
</div>
```

## Header & footer
Reuse verbatim from the homepage (`.hdr`, `.ft`). Only change nav labels and
footer column links — never the structure, spacing, or logo treatment.

## Contact form
Reuse the `.contact` block: labels are uppercase-tracked Inter, inputs are
hairline-bordered with a square `--radius` and an ink focus outline.
