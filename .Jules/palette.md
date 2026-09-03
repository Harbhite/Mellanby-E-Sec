UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-10-24 - Focus Outline Anti-Pattern
**Learning:** Using Tailwind’s `focus:outline-none` without providing an alternative visual indicator (like `focus-visible:ring`) severely degrades keyboard accessibility by making focus states invisible.
**Action:** Always pair `focus:outline-none` with `focus-visible:ring` to ensure keyboard navigators have clear visual feedback.
