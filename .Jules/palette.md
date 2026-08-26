UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-24 - Dynamic ARIA for Hamburger Menus
**Learning:** State-driven toggle components (like hamburger menus) require dynamic `aria-expanded` and `aria-label` attributes to accurately reflect their current state to screen readers. They also need `aria-controls` linked to an explicit ID on the target container, and icons should be marked `aria-hidden="true"`.
**Action:** Always verify that interactive mobile toggles have dynamic ARIA states and use the brand primary color `#c5a059` for `focus-visible` styling.
