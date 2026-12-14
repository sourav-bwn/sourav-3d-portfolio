# Sourav 3D Portfolio

A single-page portfolio for Sourav: a dark, cinematic site with animated sections and an AI chat widget. Navigation is anchor based, and the page scrolls smoothly between sections.

## Sections

The page renders, in order: hero, globe, marquee, about, skills, stats, mastered apps, services, projects, roadmap and contact, plus a floating AI chatbot.

Each section is its own component under `src/components/`, and `src/App.tsx` sets the order.

## Stack

- React 19 and TypeScript, built with Vite
- Tailwind CSS 4 for styling
- framer-motion for the section animations
- lucide-react for icons

## Getting started

```bash
npm install --legacy-peer-deps
npm run dev
```

`--legacy-peer-deps` is needed because some of the Vite and Tailwind plugins declare peer ranges that npm 7+ will not resolve strictly. The Pages workflow uses the same install command.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot reload |
| `npm run build` | Type-check with `tsc -b`, then build to `dist/` |
| `npm run preview` | Serve the built `dist/` locally |
| `npm run lint` | Run ESLint |

## Tests

```bash
node --test tests/nav-anchors.test.cjs
```

Ten source-level regression tests. They read the component source and check that the hero navigation points at real section ids instead of `#`, that every section renders the id its nav link expects, that the contact button is a working anchor, that smooth scrolling is enabled, and that the hero contact button and the mobile chatbot trigger do not overlap.

The tests need no dependencies, so they run on a bare Node 20 install.

## CI

- `.github/workflows/tests.yml` runs the tests above on every push and pull request.
- `.github/workflows/deploy.yml` builds the site and deploys `dist/` to GitHub Pages on every push to `main`.

## The AI chatbot

`src/components/AIChatbot.tsx` calls the Anthropic Messages API from the browser and reads its key from `VITE_ANTHROPIC_API_KEY` at build time. With no key set, the widget still opens and answers with a fallback message pointing visitors to Sourav's email.

One caveat worth knowing: Vite inlines every `VITE_`-prefixed variable into the JavaScript bundle it ships, so a key supplied for the Pages build would be readable by anyone who opens the site. Do not commit a real key or set one for the public build; a small server-side proxy is the safe way to switch the chat on.

## Structure

```
src/
  App.tsx              section order for the page
  main.tsx             React entry point
  index.css            Tailwind layers and global styles
  components/          one component per section, plus the chatbot
tests/
  nav-anchors.test.cjs navigation and layout regression tests
```
