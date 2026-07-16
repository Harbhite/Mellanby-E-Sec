UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-20 - Stateful Toggle Component Accessibility
**Learning:** Stateful toggle components (like hamburger menus) require dynamic `aria-expanded` and explicit `aria-controls` bindings to their container IDs to effectively communicate state to screen readers. Relying on visual changes alone is insufficient.
**Action:** Ensure all toggle buttons dynamically update `aria-expanded` and explicitly link to their target containers via `aria-controls`.
