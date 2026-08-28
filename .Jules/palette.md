UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2024-03-05 - Accessible Mobile Menu Toggle
**Learning:** State-driven toggle components like hamburger menus require dynamic `aria-expanded` and `aria-label` attributes, as well as an `aria-controls` attribute linked to the target container ID for screen readers.
**Action:** Ensure all custom toggle components have these dynamic ARIA attributes linked to their state, and that icon-only toggle buttons have their inner SVGs marked as `aria-hidden="true"`.
