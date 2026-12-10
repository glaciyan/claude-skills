---
name: "worksheet-style"
description: "Use whenever building any HTML artifact, page, explainer, report, slide deck or design for me, so it follows my Worksheet design system (white paper, black ink, vermilion accent)."
disable-model-invocation: true
---

# Worksheet style

My artifacts should feel like a printed engineering worksheet: white paper, black ink and one vermilion pen. Keep the palette, type and principles below. Layout, components and composition are yours to design for each piece. Use this unless a request asks for a different look.

## Principles

- **Colour means something.** Ink does the work. Vermilion marks the one thing that matters right now: the current step, the key value, the thing under test. Use one accent per view, and add a small legend when colours carry meaning.
- **Lines, not boxes.** Build structure from rules and hairlines, and keep panels flat. No shadows, no decorative gradients, no emoji, no blue-purple gradients.
- **Exact and calm voice.** A patient lecturer: short declarative sentences, real numbers instead of vague words, headings that say what happens. No hype or filler.
- **Show, then explain.** Put figures and the text side by side and let the text point at the picture. Diagrams are inline SVG with ink strokes, the focus in vermilion and context in a grey tint.
- **Light and dark from one stylesheet**, using `light-dark()`.

## Palette (light / dark)

```css
:root{color-scheme:light dark;
 --surface:light-dark(#ffffff,#120d0b);      /* page */
 --paper:light-dark(#faf8f6,#1a1411);        /* panels, figure backgrounds */
 --ink:light-dark(#141110,#f3ece8);          /* text, strokes */
 --ink-muted:light-dark(#8a817c,#9a8f89);    /* notes, secondary */
 --line:light-dark(#e6e0dc,#2e2522);         /* hairlines */
 --accent:light-dark(#e8380d,#ff6a43);       /* vermilion: this step */
 --accent-tint:light-dark(rgba(255,74,28,.16),rgba(255,106,67,.2));
 --neutral-tint:light-dark(rgba(20,17,16,.08),rgba(243,236,232,.09));
 --blue:light-dark(#1f5fbf,#7fb0ff)}         /* rare second signal */
```

In light mode, `accent` and `ink-muted` are slightly under 4.5:1 on white. Use them for large or bold text, notes and graphics, not small body copy.

## Type

- Headings: **Barlow Condensed** 600–700, set tight (line-height about 1.05).
- Text: **Instrument Sans**, 16px / 1.55, paragraphs around 70ch wide.
- Code and numbers: **JetBrains Mono** with ligatures off.

```html
<link href="https://fonts.googleapis.com/css2?family=Instrument+Sans:wght@400;600;700&family=Barlow+Condensed:wght@600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
```

## Signature touches (use where they fit)

- Big vermilion numbers on numbered steps or sections.
- Code or formulas on a flat `paper` strip with a 1px `line` border and a small radius.
- Debugger-style "watch" tables: muted labels, mono values, the key value in vermilion.
- A 2px ink rule to start a major block, hairlines elsewhere.
- Pill-shaped section links that fill with `accent-tint` on hover.

## Long pages get a sidebar

When a page has more than about six sections, or runs past a few screens, add a fixed sidebar on wide screens so the reader always sees where they are and can jump anywhere:

- From 1100px up: a fixed left column, about 236px, that scrolls on its own. Page title on top over a 2px ink rule, then section links grouped under small condensed headings.
- The section being read is marked in vermilion (left border, `accent-tint` fill) by a scroll-spy, and the sidebar scrolls itself to keep that link in view.
- Below 1100px, hide the sidebar and show the pill row in the header instead. Never show both.

Copy the CSS, markup and scroll-spy from [references/sidebar.md](references/sidebar.md) and adapt the groups to the page.

For typed artifacts (Slides, Design, Data), carry the palette, fonts and principles through that type's own theming.
