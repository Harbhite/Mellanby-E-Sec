UX and Accessibility Learnings: Documented usage of lucide-react, Tailwind CSS, and HashRouter.

## 2026-07-04 - Focus Ring Specificity
**Learning:** When adding focus-visible rings to components like transparent icon buttons or structural links, using a branded color like `focus-visible:ring-[#c5a059]` is highly effective, but it often requires applying `rounded-md` if the element lacks native border radius, otherwise the ring outline defaults to a sharp rectangle that breaks the UI feel.
**Action:** Always check the element's existing border-radius classes before applying `focus-visible:ring-* `, and inject `rounded-sm` or `rounded-md` if missing.
