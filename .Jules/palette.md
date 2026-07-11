UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-03-14 - Stateful Toggle Accessibility
**Learning:** Stateful toggle components like hamburger menus require dynamic `aria-expanded` and static `aria-controls` linking to the target container ID to meet accessibility standards.
**Action:** Always add dynamic `aria-expanded={isOpen}` and `aria-controls="container-id"` to state-driven menu buttons.
