UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2026-06-05 - State-Driven Toggle Accessibility
**Learning:** For state-driven toggle components (like hamburger menus), accessibility standards require dynamic `aria-expanded` and `aria-label` attributes, as well as an `aria-controls` attribute explicitly linking the toggle button to the target container's ID. Furthermore, inner SVG icons from libraries like `lucide-react` should be explicitly marked with `aria-hidden="true"` to prevent redundant screen reader announcements.
**Action:** Always implement dynamic ARIA attributes (`aria-expanded`, `aria-label`) and `aria-controls` alongside focus-visible styling when building or refactoring mobile navigation toggles or similar expanding UI elements.
