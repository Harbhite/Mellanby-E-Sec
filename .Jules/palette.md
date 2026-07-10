UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-07-10 - Hamburger Menu & Icon Buttons A11y
**Learning:** State-driven toggle components like hamburger menus require dynamic `aria-expanded` and `aria-label` attributes, plus an `aria-controls` attribute linked to the dropdown container. Icon-only buttons must have `aria-label` and their inner SVGs should use `aria-hidden="true"` to prevent redundant screen reader announcements. Keyboard focus states (`focus-visible`) are essential for navigation accessibility.
**Action:** Always verify dynamic ARIA attributes on toggles and explicitly hide decorative/inner icons from screen readers when the parent has an `aria-label`.
