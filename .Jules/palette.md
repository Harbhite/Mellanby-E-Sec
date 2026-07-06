UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2026-07-06 - Accessible Toggles
**Learning:** When implementing accessible state-driven components like mobile menus, using static structural selectors (e.g., classes) instead of state-dependent attributes (like `aria-expanded`) in testing frameworks ensures tests remain resilient to dynamic attribute changes.
**Action:** Use resilient selectors for Playwright tests on toggle components and ensure dynamic `aria-expanded` and `aria-controls` attributes are present.
