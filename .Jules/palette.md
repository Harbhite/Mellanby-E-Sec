UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2025-03-02 - Mobile Menu Button Accessibility
**Learning:** The mobile menu toggle component lacked critical ARIA attributes (aria-expanded, aria-controls, dynamic aria-label) and keyboard focus styles (focus-visible). Inner SVG icons were not hidden from screen readers.
**Action:** Applied comprehensive a11y enhancements to the toggle button, including dynamic ARIA properties tied to the menu state, a corresponding ID on the dropdown container, hiding SVG icons with aria-hidden="true", and adding visible focus rings matching the brand color.
