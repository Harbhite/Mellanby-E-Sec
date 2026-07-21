UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2024-07-21 - Navbar Mobile Menu & Icon Links Accessibility
**Learning:** Icon-only secondary links and mobile toggle buttons lacked semantic descriptions and keyboard focus states, hindering non-visual access and navigation.
**Action:** Ensure all interactive elements, especially icon-only triggers, use `aria-label`, `aria-hidden="true"` on SVG content, visible `focus-visible` states, and appropriate state attributes like `aria-expanded` with `aria-controls`.
