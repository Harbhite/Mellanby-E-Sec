UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-07-02 - Accessible Icon-Only Menus and Toggles
**Learning:** Found that secondary icon-only navigation links lacked proper screen reader labels, and state-driven components like mobile menus missed `aria-expanded` and explicit `aria-controls` links.
**Action:** Always add `aria-label` to `<Link>` components functioning as icon-only buttons, explicitly apply `aria-hidden="true"` to inner SVG icons (e.g. from lucide-react) to avoid redundant announcements, use dynamic `aria-expanded` for toggles, and add explicit focus states `focus-visible:ring-2 focus-visible:ring-[#c5a059]` for keyboard navigation.
