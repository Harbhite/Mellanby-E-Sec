UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2024-06-26 - Navbar Accessibility Refactor
**Learning:** Added `aria-expanded`, `aria-controls`, `aria-label` to the mobile hamburger menu toggle. Hid the decorative icons using `aria-hidden="true"`. Also added `focus-visible:ring-2` to the navigation buttons to show clear keyboard focus states to improve accessibility. Noted that we use resilient static selectors in playwright instead of dynamic state-dependent attributes.
**Action:** Always ensure that toggle buttons have `aria-expanded` and `aria-controls` explicitly linked to their container ID, add `aria-hidden` to purely decorative icons, and explicitly set `focus-visible` to match the brand color (`#c5a059`) for keyboard users.
