# MATRIX — Beyond the Code
## Final project documentation and learning reflection

**Student:** Tarush Chawla  
**Program:** B.E. CSE (AI & ML), Semester 1, G14  
**University:** Chitkara University  
**Subject:** Introduction to Web Technologies  
**Guided by:** Mayank Sir  
**Version:** 1.0 — AI-assisted implementation draft for student review

## 1. Project objective

I chose to develop an original personal portfolio instead of a website clone because it can continue growing after the university assignment. MATRIX presents my technical interests, university journey and projects in a unified visual identity inspired by artificial intelligence and Linux systems. The design is intended to be useful for documenting future academic work, internships, collaborations and technical growth.

## 2. Implemented design and features

The dark cosmic palette combines space black, graphite, violet, cyan and starlight. An original static SVG neural sphere and a subtle CSS starfield reinforce the theme without relying on WebGL. The terminal panel is a visual representation only, not an executable shell.

| Feature | Implementation |
|---|---|
| Navigation | Semantic header, wrapping Bootstrap navigation and anchor links |
| Hero | Responsive two-column layout, SVG illustration, CSS keyframes |
| Skills | Bootstrap grid and technology tags with clear learning categories |
| Projects | Native HTML expandable case studies, cards and status labels |
| Academic journey | CSS timeline and future goals distinguished from achievements |
| Hackathons and communities | Reserved sections for verified contributions and results |
| Learning lab | Technical notes, exploration topics and future research ideas |
| Contact and résumé | Documentation links; personal contact links and résumé reserved |
| Accessibility | Skip link, visible focus, alternative text and reduced motion |

## 3. Technologies and development process

- HTML5 provides semantic structure and native interactive elements.
- Bootstrap 5.3.6 CSS provides containers, rows, columns, spacing and responsive utilities.
- CSS3 adds custom design tokens, gradients, card styling, pseudo-elements, media queries, transitions and keyframes.
- SVG provides lightweight original static illustrations; no scripts are embedded.
- AI assistance was used to produce this working draft, visual assets and documentation. I need to understand, review and customize the generated code before claiming independent implementation or submitting it. I will follow the instructor's AI-use policy.

The current project has no JavaScript, Bootstrap JavaScript, third-party script-dependent embed or dynamic backend. All files necessary to render the site are local.

## 4. What the project teaches / learning reflection

These are learning outcomes demonstrated by the implementation and topics to personally verify while working with the code. They are not a claim that I have already mastered every topic independently.

| Topic | What I can learn and demonstrate |
|---|---|
| Semantic HTML | Using header, nav, main, section, article, figure and footer for meaningful structure |
| Bootstrap grid | Using container, row, col-sm, col-md and col-lg to change layouts at breakpoints |
| Flexbox and spacing | Aligning navigation, wrapping tags and creating consistent gaps |
| CSS custom properties | Reusing colors, border values and typography across the website |
| Pseudo-elements | Creating decorative stars and timeline markers without extra markup |
| CSS transitions and animations | Hover feedback and a floating SVG, with reduced-motion support |
| Native HTML interaction | Using details and summary for expandable content without JavaScript |
| Relative paths and Git | Organizing a project that runs locally and can be version-controlled |

## 5. Challenges addressed during implementation

| Challenge | Approach used in the draft |
|---|---|
| Achieve an immersive hero without JavaScript | Static SVG neural network, radial gradients and CSS keyframes instead of live 3D rendering |
| Keep navigation functional on narrow screens | Wrap Bootstrap links instead of using a collapse menu that needs JavaScript |
| Make project information interactive without scripts | Use native details and summary elements |
| Keep the site visually coherent | Centralize design values with CSS variables and reuse card classes |
| Avoid dependency on network/CDN | Include local Bootstrap CSS and local SVG assets |
| Avoid inventing accomplishments | Mark future sections and projects as planned or reserved |

## 6. What I like about the design / ideas to reflect on

The strongest design ideas are the neural-sphere hero, the static terminal profile, the project case-study format and the growth timeline. They connect the interface to my interests rather than adding decoration for its own sake. The modular cards let me add content as my experience grows. I should validate these preferences through my own review and replace this reflection with specific observations from my hands-on work if needed.

## 7. Future scope and improvement

**Before submission:** review the code, customize at least one section and style, test on my own browser, verify links and profile details, and confirm the instructor's policy on AI assistance.

**After learning JavaScript:** build a functional terminal with a small set of commands, project filtering, an accessible mobile navigation toggle and an interactive 3D scene. Learn DOM manipulation and event handling before attempting complex libraries. Consider Three.js or Spline only after learning the basics and checking performance.

**Long term:** add verified GitHub repositories, LinkedIn, a résumé, technical articles, event outcomes, open-source contributions and research notes. Improve accessibility, performance, metadata and content as the portfolio expands.

## 8. Conclusion

MATRIX V1 establishes a working, responsive foundation within the HTML, CSS and Bootstrap-only course restriction. It preserves the original cosmic design and provides a practical base for ongoing technical development. The next step is my own review and customization so I can explain the implementation and continue improving it independently.

See [testing results](TESTING.md) and [development notes](DEVELOPMENT.md) for evidence and technical details.
