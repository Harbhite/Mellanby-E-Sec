UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-24 - Mobile Menu Accessibility
**Learning:** Stateful toggle components like hamburger menus require dynamic `aria-expanded` and `aria-label` attributes, as well as an `aria-controls` attribute linked to the target container ID, and explicit `aria-hidden="true"` on inner SVG icons.
**Action:** Ensure all custom toggle controls receive proper ARIA state attributes, ID linkages, and keyboard focus visible styling.
