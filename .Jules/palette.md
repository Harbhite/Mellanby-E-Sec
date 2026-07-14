UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2026-07-14 - Mobile Hamburger Menu Accessibility
**Learning:** State-driven toggle components like hamburger menus require dynamic aria-expanded and aria-label attributes, as well as an aria-controls attribute explicitly linking the toggle button to the target container's ID.
**Action:** Add aria-expanded to reflect state, descriptive aria-label, aria-controls pointing to the dropdown container ID, and ensure lucide-react icons use aria-hidden="true".
