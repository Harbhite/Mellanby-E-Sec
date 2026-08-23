UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2025-02-27 - Mobile Menu Accessibility
**Learning:** State-driven toggle components like the mobile hamburger menu require dynamic aria-expanded and static aria-controls linked to the target container ID for proper screen reader support.
**Action:** Always add aria-expanded={isOpen}, aria-controls="[container-id]", and a descriptive aria-label to toggle buttons.
