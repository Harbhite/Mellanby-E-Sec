UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-06-04 - Mobile Menu Toggle Button Accessibility
**Learning:** For state-driven toggle components like hamburger menus, accessibility standards require dynamic `aria-expanded` and `aria-label` attributes to effectively convey state to screen reader users. Additionally, an `aria-controls` attribute should be explicitly linking the toggle button to the target container's ID for logical layout interpretation. Visible focus states (`focus-visible`) are essential to support keyboard navigation.
**Action:** When implementing or modifying toggle buttons (especially navigation menus), always include these core ARIA attributes, ensure inner icons have `aria-hidden="true"`, and provide clear keyboard focus indicators.
