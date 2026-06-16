UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2024-05-15 - Accessible Navigation Toggle and Icon Links
**Learning:** Found that the primary navigation's mobile hamburger menu and desktop secondary icons lacked proper accessibility markers (`aria-expanded`, `aria-controls`, `aria-label`) and visible keyboard focus states, hindering keyboard and screen-reader navigation.
**Action:** Applied `aria-label`, stateful `aria-expanded`, `aria-controls`, explicit focus styles (`focus-visible:ring-2 focus-visible:ring-[#c5a059]`), and `aria-hidden="true"` to SVG icons in `Navbar.tsx` to establish accessible toggling and consistent tab focus in the site's primary layout pattern.
