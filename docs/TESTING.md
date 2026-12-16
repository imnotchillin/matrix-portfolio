# Verification — MATRIX V1

## Static source checks

- All HTML IDs are unique, and every internal anchor refers to an existing section.
- All referenced local stylesheet, image and Markdown paths exist.
- No script tags, iframe embeds, inline event attributes or `javascript:` links were found in the HTML. The shipped SVG assets contain no scripts. No JavaScript file is included.
- Bootstrap CSS and both SVG assets are local. There are no remote rendering dependencies in the page source.

## Browser-render checks

Chromium was run with JavaScript disabled and reduced motion enabled. This environment blocked normal navigation to file URLs and localhost. To inspect the design, the same HTML was rendered in a browser with its local CSS and SVG image bytes inlined for testing only. The shipped website retains separate local files. This is not a full deployed-site test.

| Viewport (CSS px) | Hero and image | No horizontal page overflow | Details toggle | Anchor navigation | Initial keyboard focus |
|---|---|---|---|---|---|
| 360 × 800 | Pass | Pass | Pass | Pass | Pass |
| 390 × 844 | Pass | Pass | Pass | Pass | Pass |
| 768 × 1024 | Pass | Pass | Pass | Pass | Pass |
| 1024 × 768 | Pass | Pass | Pass | Pass | Pass |
| 1440 × 950 | Pass | Pass | Pass | Pass | Pass |

The desktop and mobile screenshots were visually inspected. Screenshot generation used reduced motion to capture stable states. The initial Tab focus reached the skip link; this is a limited keyboard check, not a complete accessibility audit.

## Remaining manual checks before submission

- Open `index.html` on your own machine, or use a local HTTP server, and confirm all local styles and images load.
- Verify every documentation link opens as expected in your browser or GitHub interface.
- Test additional browsers and actual devices, especially Firefox/Zen and a phone.
- Review text contrast, focus order, motion and other accessibility details; no WCAG compliance certification is claimed.
- Confirm the personal content, add only verified professional links, and review the AI-assisted code with the instructor's policy in mind.

## Screenshots

![Desktop hero](desktop-preview.png)

![Mobile hero](mobile-preview.png)

## Final packaging check

The final archive removes HTML, CSS and SVG source comments, including the Bootstrap header comment; the bundled MIT copyright and license file remains intact. The CSS selector `-n + 2` replaces the comment-separated equivalent. Local references, internal anchor targets and absence of JavaScript were checked again. The earlier browser-render results above apply to the original visual implementation; no new browser-render test was performed after this comment-only cleanup.
