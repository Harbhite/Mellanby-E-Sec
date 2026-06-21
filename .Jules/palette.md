UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2023-10-27 - Mobile Menu Toggle Accessibility
**Learning:** For state-driven toggle components like hamburger menus, generic `focus:outline-none` severely harms keyboard accessibility. Furthermore, to be fully accessible to screen readers, these buttons require dynamic `aria-expanded` and `aria-label` attributes, an `aria-controls` attribute linking to the dropdown's ID, and the internal decorative icons (like `<Menu>` and `<X>`) must have `aria-hidden="true"`.
**Action:** When implementing or fixing mobile menu toggles, always replace generic outline hiding with visible focus rings (e.g., `focus-visible:ring-2 focus-visible:ring-[#c5a059]`) and ensure the full suite of ARIA toggle attributes (`aria-expanded`, `aria-controls`, `aria-label`, and `aria-hidden` on children) are present.
