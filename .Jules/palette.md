UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-06-02 - Mobile Menu Button Accessibility
**Learning:** State-driven toggle components, like the hamburger menu in the Navbar, require dynamic `aria-expanded` and `aria-label` attributes to accurately convey their current state to screen readers. Furthermore, an `aria-controls` attribute is essential to explicitly link the toggle button to the ID of the target container it controls, ensuring full accessibility compliance and a seamless experience for assistive technologies.
**Action:** Always ensure that stateful toggle buttons (like mobile menus, accordions, or dropdowns) include dynamic `aria-expanded` and `aria-label` attributes, and explicitly link them to their target content container using `aria-controls` and an `id`.
