UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2026-07-18 - Dynamic Aria-Expanded states on Toggles
**Learning:** When using state-driven toggle components like hamburger menus, setting dynamic `aria-expanded` and `aria-controls` explicitly links the interactive trigger to its associated dropdown/mobile menu container ID.
**Action:** Always add `aria-expanded={isOpen}` and `aria-controls="[menu-id]"` to the triggering button while giving the container `id="[menu-id]"`.
