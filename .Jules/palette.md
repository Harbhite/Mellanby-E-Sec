UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2024-05-31 - Mobile Menu and Icon Link Accessibility
**Learning:** When using state-driven mobile toggles and icon-only links, strict accessibility features (`aria-expanded`, `aria-controls`, `aria-label`, `focus-visible` styles) are essential for proper keyboard navigation and screen reader support.
**Action:** Ensure all future toggle buttons implement `aria-expanded` and link to their target via `aria-controls`, and that all icon-only links have `aria-label` and `aria-hidden` attributes.
