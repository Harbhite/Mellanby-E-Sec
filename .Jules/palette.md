UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2023-10-24 - Accessibility for Interactive Nav Links
**Learning:** For interactive links that appear as icons (e.g., secondary portal links in the navbar), basic CSS hover styles aren't enough for accessibility. Keyboard users require explicit `focus-visible` outlines, and screen readers need an `aria-label` along with `aria-hidden="true"` on the underlying SVG icon to prevent redundant noise while still conveying the purpose clearly.
**Action:** Always pair `aria-label` on the wrapper with `aria-hidden="true"` on the icon itself, and ensure `focus-visible` styles match the site's primary contrast color (like `#c5a059`) for consistent keyboard navigation.
