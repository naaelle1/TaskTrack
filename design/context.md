# Context

goal: Redesign the existing TaskTrack landing page so it feels intentionally art-directed rather than like a generic AI-generated SaaS template, while retaining a glass-based visual identity.
user: Students using phones first, with teachers/reviewers evaluating the project on desktop as well.
JTBD: Understand TaskTrack's value immediately and confidently choose to start or open the dashboard.
constraints: Existing HTML/CSS/vanilla JavaScript stack; current page layout is accepted; no new runtime dependency; preserve light/dark theme and responsive behavior.
success: One obvious CTA above the fold; distinctive color/material system; stable at 375px and 1440px; subtle 3D motion without continuous distraction; readable with reduced motion/transparency.
scope v1: Landing page palette, typography hierarchy, glass material, hero preview, feature section, and landing-only motion.
non-goals: Dashboard, authentication, profile, admin, backend, or API changes.
open assumptions: The teacher's “AI slop” feedback mainly refers to generic teal gradients, pastel orbs, SaaS copy patterns, and uniform rounded cards rather than the information architecture.
risks: Excessive blur or pointer effects can hurt mobile performance and accessibility; glass needs a strong background and solid fallback to remain legible.
