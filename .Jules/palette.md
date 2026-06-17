UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.
## 2026-06-17 - Component Icon Hidden State Pattern
**Learning:** When using `lucide-react` icons inside icon-only interactive buttons, it's necessary to explicitly add `aria-hidden="true"` to the icon component (e.g. `<X aria-hidden="true" />`) in addition to placing `aria-label` on the button itself. Otherwise, screen readers may announce both the button label and extraneous information from the icon SVG.
**Action:** Always verify that icons used for purely aesthetic/visual purposes inside interactive elements have `aria-hidden="true"`.
