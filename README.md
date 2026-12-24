# Divine. – Frontend Developer Portfolio

Next.js (App Router) · React · TypeScript · Tailwind CSS v4 · Framer Motion · Lenis

## Run
```bash
npm install
npm run dev      # http://localhost:3000
npm run build && npm start
```

## Edit your content
Text, links, projects and testimonials live in `src/lib/data.ts`.

## Project visuals
Project previews are screenshots in `public/projects/`, set with each project's `image` field and
framed by `components/projects/ScreenshotFrame.tsx`. A project without an image shows a placeholder.

## Structure
```
src/components/
  navigation/  hero/  about/  experience/  projects/  skills/  services/  testimonials/  contact/  footer/
  ui/          SmoothScroll, Cursor, Magnetic, SplitText, ScrubText, Counter, Reveal, Button
```

## Notes
- Custom cursor is pointer-only (hidden on touch); smooth scroll, marquees and all Framer Motion
  transforms respect `prefers-reduced-motion`.
- Animations use transform/opacity; pointer-driven effects use motion values (no React re-renders).
