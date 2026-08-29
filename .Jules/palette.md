UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-24 - Accessible Mobile Navigation
**Learning:** State-driven toggle components like hamburger menus require dynamic `aria-expanded` and `aria-label` attributes, as well as an `aria-controls` attribute explicitly linking the toggle button to the target container's ID for full screen reader support.
**Action:** Always include `aria-expanded`, dynamic `aria-label`, and `aria-controls` on mobile menu toggle buttons, and explicitly mark inner SVG icons with `aria-hidden="true"`.
