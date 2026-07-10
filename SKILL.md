---
name: jibu-li-ke-shi
description: Create a responsive, single-file Chinese HTML visualization from supplied text, an article, or website content, using an Apple keynote-inspired hybrid layout with a soft hand-painted natural palette, oversized Chinese typography, light motion, Tailwind CSS, and iconography. Use when a user asks to turn content into a polished dynamic web page, a visual longform page, a screenshot-ready landing page, or an HTML infographic in this style.
---

# 自然水彩网页可视化

Create a screenshot-ready, responsive `HTML` file that makes the supplied content easy to scan on both desktop and mobile. Use a keynote-like hybrid layout: one dominant idea per viewport region, oversized Chinese typography, compact English labels, airy cards, and subtle animated highlights.

## Workflow

1. Extract the source's title, core claim, 3–6 supporting points, concrete figures, and any timeline or comparison. Preserve material facts and do not invent data, quotes, sources, or metrics.
2. Choose a single-page vertical story by default. Fit the whole story into one screen only when content genuinely permits; otherwise allow natural vertical scrolling. Use slide pagination, an unobtrusive bottom indicator, and hidden arrow/space-key navigation only when the user explicitly requests a PPT-style deck.
3. Write a standalone `.html` deliverable. Use Tailwind CSS 3+ and Font Awesome or Material Icons by CDN. Use semantic HTML, visible keyboard focus, `prefers-reduced-motion`, and responsive layouts that remain composed at 1920px and above.
4. Use real data only. Render a chart with a CDN chart library only where the supplied values support it. For qualitative information, use a timeline, comparison cards, annotated line drawing, or process flow instead of fake analytics.
5. Inspect the rendered page when practical. Fix clipped text, low-contrast text, overlap, and unusable small-screen layouts before handing it off.

## Content and layout rules

- Put the title and central assertion in the hero; make the most important Chinese phrase or number exceptionally large.
- Use Chinese as the primary language. Add short English labels as visual accents, not translations of every sentence.
- Build a deliberate hierarchy: hero, proof/data, supporting narrative, and a concise closing or callout.
- Use 1–2 column card grids on small screens and 3–4 columns only when the copy is short enough.
- Use simple outlined illustrations or diagrams built from CSS/SVG. Do not use emoji as primary icons.
- Make interactions useful and quiet: card lift, hover detail, progress reveal, or chart tooltip. Do not add autoplay audio, flashy particles, or decorative motion that obscures content.
- Do not use copyrighted characters, film stills, logos, or exact scenes. Convey the requested feeling through the palette, watercolor texture, nature motifs, and gentle line work.

## Required visual system

Read [references/visual-spec.md](references/visual-spec.md) before writing the CSS. Preserve its palette, texture approach, typography scale, card treatment, and glow rule. Adapt only the accent color and section composition to fit the supplied subject.

## Output contract

- Deliver one self-contained `.html` file; external CDN URLs are allowed.
- Include all source content points; compress wording only to improve scanning.
- Put the source text in HTML comments only if the user asks for traceability.
- State the output path and give one sentence on how to open it. Do not claim a page was visually verified unless it was actually rendered.
