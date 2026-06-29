UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-10-24 - State-Driven Toggle Component Accessibility
**Learning:** For state-driven toggle components (like hamburger menus), it's not enough to just add `aria-expanded`. They require `aria-controls` explicitly linking the toggle button to the target container's ID, and dynamic `aria-label`s to accurately reflect the action the button will perform (e.g., 'Open menu' vs 'Close menu'). The inner icons themselves should be marked with `aria-hidden="true"` to prevent redundant screen reader announcements.
**Action:** When working on navigation or complex stateful toggles, always link the button to the container using `id` and `aria-controls`, toggle `aria-expanded`, ensure `aria-label` is dynamic, hide decorative icons from screen readers, and add clear `focus-visible` states.
