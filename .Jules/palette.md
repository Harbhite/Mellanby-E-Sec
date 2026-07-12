UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-20 - Accessible Icon-Only Buttons and Toggles
**Learning:** Lucide-react icons inside aria-labeled icon-only buttons cause redundant screen reader announcements in this app. Mobile toggles require explicit aria-controls ID linking to pass structural a11y tests.
**Action:** Consistently apply aria-hidden="true" to Lucide icons inside labeled wrappers, and strictly pair aria-expanded with aria-controls for all stateful UI toggles.
