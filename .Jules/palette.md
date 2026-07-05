UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2025-02-17 - Mobile Menu Toggle and Icon-Only Links Accessibility
**Learning:** For a toggle menu and icon-only links, dynamically updating `aria-label` and `aria-expanded` while keeping the inner icon hidden from screen readers (`aria-hidden="true"`) is critical for preventing redundant screen reader announcements and clearly identifying state. The use of `focus-visible` ensures keyboard focus states are clear without causing unwanted visual focus states on mouse click. Adding an ID to the dropdown and linking the toggle button with `aria-controls` explicitly connects the structural dependency for accessibility tools.
**Action:** Always add explicit `aria-label`, `aria-hidden="true"` on SVGs, `focus-visible` styling, and appropriate `aria-expanded`/`aria-controls` bindings to interactive toggle elements and icon-only buttons.
