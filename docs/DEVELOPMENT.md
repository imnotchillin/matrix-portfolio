# Development notes — understand and extend MATRIX

## How the site is built

1. `index.html` declares content and links. Each major section has an ID, so links such as `href="#projects"` scroll to it without scripts.
2. Bootstrap is loaded first. Custom CSS follows it so the portfolio can override selected defaults.
3. `assets/css/style.css` defines the design palette in `:root` and implements layout, cards, transitions, motion and breakpoint refinements.
4. `assets/img/neural-sphere.svg` is an original static vector illustration. It contains only shapes, paths, gradients and a title; CSS moves the whole image slightly.
5. The Markdown and PDF files document the implementation and future plans.

## Bootstrap concepts to explain in a viva

```html
<div class="container">
  <div class="row g-4">
    <div class="col-lg-7">First content block</div>
    <div class="col-lg-5">Second content block</div>
  </div>
</div>
```

Bootstrap's grid has 12 columns. On screens at least 992 CSS pixels wide, these two blocks take 7/12 and 5/12 of the row. Below that breakpoint, they stack vertically. `g-4` adds consistent gutters. Try changing both columns to `col-lg-6` and observe the difference.

| Class | Meaning |
|---|---|
| `container` | Responsive centered content region |
| `row`, `g-4` | Grid row and gutter spacing |
| `col-sm-6`, `col-lg-3` | Two columns from 576px; four from 992px |
| `d-flex`, `flex-wrap` | Flexbox alignment and wrapping |
| `align-items-center` | Center children on the cross axis |
| `p-4`, `mt-3`, `gap-3` | Padding, top margin and gap utility classes |
| `h-100`, `w-100` | Full parent height or width |
| `img-fluid` | Responsive image sizing |

## CSS concepts

```css
:root {
  --violet: #bba7ff;
  --cyan: #76e0dd;
}
.panel:hover { border-color: #5c537f; }
```

Custom properties make theme changes easier. A pseudo-class such as `:hover` applies styling when a condition is met. Pseudo-elements such as `::before` create decorative content (the starfield and timeline markers). A transition interpolates between two states; a keyframe animation defines a sequence of states. The `prefers-reduced-motion` media query disables animations for users who request it.

## Native interaction

```html
<details>
  <summary>Project case study</summary>
  <p>Problem, approach and outcome.</p>
</details>
```

The browser handles expanding and collapsing this content. This is HTML functionality, not JavaScript. The terminal is a visual design, not a functioning command interpreter.

## Personal practice checklist

- [ ] Rebuild one skill card without copying it verbatim.
- [ ] Explain the 12-column grid and change a breakpoint.
- [ ] Add a real project case study with verified facts.
- [ ] Modify one CSS variable and observe the affected elements.
- [ ] Explain the difference between transition and animation.
- [ ] Navigate using Tab and expand a case study using Enter or Space.
- [ ] Test mobile widths and reduced-motion mode.
- [ ] Make a Git commit describing my own changes.
- [ ] Replace reflection prompts with my actual learning observations.

## Later JavaScript architecture (not part of V1)

Start with JavaScript variables, functions, arrays, objects, DOM selection and events. Then implement an accessible terminal command dispatcher and project filter. Store project records as structured data only when needed. Finally experiment with interactive 3D while keeping a static fallback. Never load a JS bundle into the current course version.
