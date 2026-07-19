UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-24 - Accessible Mobile Menu Toggles
**Learning:** Stateful toggle components like hamburger menus require dynamic aria-expanded attributes, dynamic aria-label attributes, and aria-controls linking to the target container ID to meet accessibility standards.
**Action:** Apply these three accessibility attributes (aria-label, aria-expanded, aria-controls) to all custom toggle components across the application, and ensure target containers have matching IDs.
