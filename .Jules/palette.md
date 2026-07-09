UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-07-09 - Accessible Mobile Menu Button
**Learning:** For state-driven toggle components like mobile hamburger menus, standard React implementations often miss critical accessibility attributes linking the button to the content it controls. Relying on visual changes is insufficient for screen readers.
**Action:** Always add `aria-expanded`, dynamic `aria-label` (or static if intuitive), and `aria-controls` explicitly linked to the target container's `id`. Additionally, ensure keyboard users can focus the toggle using classes like `focus-visible:ring-2`, and hide decorative SVG icons with `aria-hidden="true"`.
