UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-06-10 - Resilient Playwright Locators for Toggles
**Learning:** When testing stateful toggle components (like hamburger menus) using Playwright, using state-dependent attributes (like `aria-expanded` or `aria-label`) as the primary locator can cause tests to fail or timeout if the state changes dynamically before the element is fully interactive.
**Action:** Always use resilient static selectors, such as structural classes or `aria-controls`, to locate the toggle button, and then assert on the state attributes (`expect(locator).to_have_attribute(...)`).
