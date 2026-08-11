# Landing Page Audit

target: `frontend/pages/index.html`
goal: Make the existing landing page feel authored, credible, and distinct while retaining glass.

| # | Area | Issue | Severity | Fix | Effort |
|---|---|---|---|---|---|
| 1 | Art direction | Sage/teal gradients, pastel orbs, rounded pills, and uniform white cards match a common generated SaaS template vocabulary. | HIGH | Replace with a restrained ink/ivory palette plus one violet spectral accent; remove decorative orbs. | S |
| 2 | Product identity | The hero preview reads as a generic analytics card rather than an academic task tool. | HIGH | Turn it into a tactile stack of coursework sheets with subject, deadline, and completion details. | M |
| 3 | Glass material | Surfaces use uniform blur/transparency but lack optical edge highlights and a clear content/control hierarchy. | HIGH | Restrict glass to navigation, controls, and the hero shell; use stronger edge highlights and mostly solid content sheets. | M |
| 4 | Composition | Desktop has large passive whitespace and low tension; nearly every element shares the same roundness and elevation. | MED | Add controlled asymmetry, varied radii, a rotated paper stack, and a fine editorial grid. | S |
| 5 | Copy | Badge and benefit language sounds like generic wellness/SaaS marketing. | MED | Use concrete academic language and product evidence instead of broad mood claims. | S |
| 6 | Motion | The only distinctive motion is pointer tilt on the whole preview; depth layers do not move independently. | MED | Use one bounded 3D scene with subtle layer parallax and a light sweep; keep reduced-motion fallback. | M |

verdict: Keep the information architecture. Replace the visual vocabulary and product preview; those are the main sources of the “AI slop” impression.

