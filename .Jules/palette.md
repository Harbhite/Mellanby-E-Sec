UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-06-24 - Stateful Toggle Accessibility Links
**Learning:** Stateful navigation toggles (like hamburger menus) require dynamic `aria-expanded` reflecting state, combined with `aria-controls` explicitly mapping to the target container's ID, to allow screen readers to correctly trace the navigation structure.
**Action:** Always verify stateful toggle `button` elements have paired `aria-expanded` and `aria-controls` attributes linking to an explict `id` on the controlled `<div />`.
