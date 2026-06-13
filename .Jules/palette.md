UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-18 - Navbar Accessibility Pattern
**Learning:** For a toggleable responsive hamburger menu with nested icon-only secondary links, multiple accessibility attributes are required simultaneously. The trigger button must use `aria-expanded` reflecting state and `aria-controls` referencing the container's ID. Secondary icon-only items must have `aria-label` for screen reader announcement, while inner `<svg>` elements from `lucide-react` need `aria-hidden="true"` to prevent redundant reading.
**Action:** Always ensure dynamic `aria-expanded` and correct ID linking (`aria-controls`) when implementing toggle patterns. Always hide decorative/lucide icons with `aria-hidden="true"` when the parent element provides the accessible name via `aria-label`.
