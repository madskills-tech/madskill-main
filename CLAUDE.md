# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**MAD Skills** is a portfolio/marketing website for MAD Skills Interior Design LLC — a luxury interior design & fit-out company based in Dubai, UAE. Single-page landing site with individual project detail pages.

## Commands

```bash
pnpm dev          # Start dev server
pnpm build        # Production build
pnpm preview      # Preview production build
pnpm lint         # ESLint
pnpm typecheck    # TypeScript check via vue-tsc
```

Package manager: **pnpm** (v10). Do not use npm or yarn.

## Stack

- **Nuxt 4** (TypeScript, `app/` directory structure)
- **@nuxt/ui v4** — component library (UButton, UIcon, etc.)
- **Tailwind CSS v4** — utility-first styling
- **Icons**: `i-lucide-*` (Lucide) and `i-simple-icons-*` (Simple Icons) via `UIcon`

## Architecture

### Directory Layout

```
app/
  app.vue             # Root shell — forces dark mode, sets global SEO meta
  app.config.ts       # NuxtUI theme (primary: red, neutral: gray)
  assets/css/main.css # Tailwind imports + custom animations/utilities
  data/projects.json  # Single source of truth for all project data
  pages/
    index.vue                        # Full landing page (all sections)
    projects/corner-barber-salon.vue # Static project detail page
    projects/lash-lab-salon.vue
    projects/mydogtel.vue
public/
  Logo.png
  video/                             # Compressed MP4s for each project
nuxt.config.ts        # Nuxt config — Google Ads script, modules, colorMode, routeRules
```

### Key Architectural Decisions

**Project pages are static files, not dynamic routes.** Each `/projects/[slug].vue` is a separate file that imports `projects.json` and filters by hardcoded slug. To add a new project: (1) add entry to `app/data/projects.json`, (2) add compressed video to `public/video/`, (3) create `app/pages/projects/[new-slug].vue` (copy an existing one and change the slug string).

**`projects.json` drives all project UI.** Both the homepage featured cards and individual project pages read from this file. Fields: `slug`, `name`, `tagline`, `category`, `categoryIcon`, `video`, `headline`, `description[]`, `cardDescription`, `projectType`, `scope`, `services[]`.

**Dark mode is forced globally.** Set in both `nuxt.config.ts` (`colorMode.preference: 'dark'`) and `app.vue` (`colorMode.preference = 'dark'`). Never add light-mode variants unless explicitly requested.

### Design System

- **Palette**: `zinc-900`/`zinc-950` backgrounds · `zinc-100` text · `amber-400`/`amber-500` accent
- **Max container**: `max-w-[1400px] mx-auto` with `px-4 sm:px-6 lg:px-12` padding
- **Border radius**: `rounded-2xl` for cards, `rounded-full` for buttons/badges
- **Primary CTA**: always amber (`bg-amber-500 text-zinc-950`)
- **WhatsApp** is the primary conversion point — floating button + multiple CTAs

### Contact / Business Info

- Phone: `+971545477877`
- WhatsApp: `https://wa.me/971545477877?text=Hi, I need a quote for interior design`
- Email: `info@madskills.ae`
- Location: Barsha Heights, Dubai
- Instagram: `@madskillsdecor` → `https://www.instagram.com/madskillsdecor/`
- Facebook: `https://www.facebook.com/people/MAD-Skills-Interior-Design-LLC/61561138264876/`
- Google Ads ID: `AW-18127075822`

### CSS Utilities (defined in `main.css`)

- `.fade-in` + `.delay-1/2/3` — entrance animations on hero elements
- `.whatsapp-btn` — pulse-ring animation on floating WhatsApp button
- `.hover-lift` — card hover elevation (desktop only)
- `.safe-bottom` — iOS safe-area padding for footer
