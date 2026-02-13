# Technology Stack

**Project:** Vrundar's UX/UI Design Portfolio
**Domain:** Static portfolio website with markdown-based case studies
**Researched:** 2026-02-13
**Overall Confidence:** MEDIUM (training data from Jan 2025, web verification unavailable)

## Recommended Stack

### Core Framework

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| **Next.js** | ^15.0.0 | React framework with SSG | Industry standard for static portfolios. App Router (default in v15) enables modern React patterns. Built-in image optimization, routing, and SEO capabilities. |
| **React** | ^18.3.0 | UI library | Peer dependency of Next.js. Version 18+ enables concurrent features and server components. |
| **TypeScript** | ^5.6.0 | Type safety | Prevents runtime errors, improves DX with autocomplete. Standard for modern React projects. |

**Confidence:** MEDIUM (versions based on Jan 2025 training data, verification recommended)

### Content Processing

| Library | Version | Purpose | Why Recommended |
|---------|---------|---------|-----------------|
| **gray-matter** | ^4.0.3 | YAML frontmatter parsing | Industry standard for extracting metadata from markdown files. Used by Next.js docs, Gatsby, etc. |
| **next-mdx-remote** | ^5.0.0 | MDX rendering | Renders markdown with React components. Supports custom components (syntax highlighting, callouts). More flexible than remark-based approaches. |
| **remark** | ^15.0.1 | Markdown AST parser | Plugin ecosystem for markdown processing (GFM, reading time, etc). |
| **remark-gfm** | ^4.0.0 | GitHub Flavored Markdown | Adds tables, task lists, strikethrough support. Expected in modern markdown. |
| **rehype-prism-plus** | ^2.0.0 | Code syntax highlighting | Server-side highlighting (no client JS). Prism themes. Better DX than runtime highlighting. |

**Confidence:** MEDIUM (versions from training data, next-mdx-remote may have newer release)

**Rationale for next-mdx-remote:**
- Renders markdown at build time (SSG compatible)
- Allows custom React components in markdown (e.g., image galleries, video embeds)
- Better than alternatives: `@next/mdx` (requires .mdx file routes), `markdown-it` (no React components), `react-markdown` (client-side rendering)

### Styling

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|---|
| **Tailwind CSS** | ^3.4.0 | Utility-first CSS | De facto standard for modern React projects. Rapid prototyping, consistent design system, excellent DX. Purge eliminates unused CSS. |
| **tailwindcss-animate** | ^1.0.7 | Animation utilities | Pre-built animation classes. Cleaner than writing keyframes. |
| **class-variance-authority** | ^0.7.0 | Component variant API | Type-safe variant system for components. Pairs well with Tailwind. Used by shadcn/ui. |
| **clsx** | ^2.1.1 | Conditional classes | Tiny utility (228 bytes) for dynamic className construction. |

**Confidence:** MEDIUM-HIGH (Tailwind v3 stable, v4 may be released by now)

**Alternatives considered:**
- **Vanilla CSS/CSS Modules:** More boilerplate, harder to maintain consistency
- **Styled Components/Emotion:** Runtime overhead, harder to optimize for SSG
- **Sass/SCSS:** Adds build complexity, Tailwind provides better DX

### Forms & Validation

| Library | Version | Purpose | Why Recommended |
|---------|---------|---------|-----------------|
| **React Hook Form** | ^7.52.0 | Form state management | Minimal re-renders, great DX, tiny bundle (9KB). Industry standard. |
| **Zod** | ^3.23.0 | Schema validation | Type-safe validation, generates TypeScript types. Pairs perfectly with React Hook Form. |
| **@hookform/resolvers** | ^3.9.0 | RHF + Zod bridge | Official adapter for Zod validation with React Hook Form. |

**Confidence:** HIGH (stable libraries, unlikely to change)

**Contact form strategy:**
- Use React Hook Form for client-side UX
- Validate with Zod schema
- Submit to Vercel/Netlify form handler OR simple email service (Resend, SendGrid)
- No backend needed for simple contact form

### Image Handling

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| **next/image** | (built-in) | Image optimization | Built into Next.js. Automatic WebP/AVIF, lazy loading, responsive sizes. Essential for portfolio performance. |
| **sharp** | ^0.33.0 | Image processing | Peer dependency for next/image in production. Handles transforms. |
| **plaiceholder** | ^3.0.0 | Blur placeholder generation | Creates low-quality image placeholders for smooth loading. Better UX than empty boxes. |

**Confidence:** MEDIUM (sharp version from training data)

### Development Tools

| Tool | Version | Purpose | Notes |
|------|---------|---------|-------|
| **ESLint** | ^8.57.0 | Linting | Next.js includes config. Add `eslint-config-prettier` to avoid conflicts. |
| **Prettier** | ^3.3.0 | Code formatting | Opinionated formatting. Pairs with ESLint via `eslint-config-prettier`. |
| **Husky** | ^9.0.0 | Git hooks | Pre-commit linting/formatting. Prevents bad commits. |
| **lint-staged** | ^15.2.0 | Staged file linting | Only lint changed files in commits. Faster than linting everything. |

**Confidence:** MEDIUM (version numbers from training data)

### Deployment & Hosting

| Service | Purpose | Why Recommended |
|---------|---------|-----------------|
| **Vercel** | Hosting & deployment | Made by Next.js team. Zero-config deployment, automatic previews, edge network. Free tier generous for portfolios. |
| **Alternative: Netlify** | Hosting & deployment | Also excellent for Next.js SSG. Slightly different DX. Choose based on preference. |

**Confidence:** HIGH (both platforms well-established)

## Installation

```bash
# Initialize Next.js with TypeScript and Tailwind
npx create-next-app@latest . --typescript --tailwind --app --no-src-dir --import-alias "@/*"

# Content processing
npm install gray-matter next-mdx-remote remark remark-gfm rehype-prism-plus

# Styling utilities
npm install class-variance-authority clsx tailwindcss-animate

# Forms
npm install react-hook-form zod @hookform/resolvers

# Image handling
npm install sharp plaiceholder

# Dev dependencies
npm install -D prettier eslint-config-prettier husky lint-staged

# Initialize Husky
npx husky init
```

## Alternatives Considered

| Category | Recommended | Alternative | When to Use Alternative |
|----------|-------------|-------------|-------------------------|
| Framework | Next.js | **Astro** | If zero JS is critical. Astro better for pure content sites. Next.js better for interactive portfolios. |
| Markdown Processing | next-mdx-remote | **@next/mdx** | If you want file-based routing with .mdx files. Less flexible for dynamic content. |
| Markdown Processing | next-mdx-remote | **react-markdown** | If you need client-side rendering. Worse performance, but simpler API. |
| Styling | Tailwind CSS | **CSS Modules** | If you prefer traditional CSS. More verbose, but no utility class learning curve. |
| Forms | React Hook Form | **Formik** | If you prefer render props API. Formik has more re-renders and larger bundle. |
| Validation | Zod | **Yup** | If you prefer Yup's API. Zod has better TypeScript integration. |
| Hosting | Vercel | **GitHub Pages** | If you want free hosting without vendor lock-in. More manual setup, no preview deploys. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| **Create React App** | No longer maintained. Lacks SSG, routing, image optimization. | Next.js with App Router |
| **Webpack 4** | Outdated. Next.js 15 uses Turbopack/webpack 5. | Next.js handles bundling |
| **markdown-it** | No React component integration. Awkward to customize. | next-mdx-remote or @next/mdx |
| **Styled Components / Emotion** | Runtime CSS-in-JS adds overhead. Harder to optimize SSG. | Tailwind CSS with CVA for variants |
| **jQuery** | Unnecessary with React. Architectural mismatch. | React patterns |
| **Bootstrap / Material UI** | Heavy frameworks. Generic look. Hard to customize for designer portfolio. | Tailwind CSS for custom design |
| **Next.js Pages Router** | Legacy API. App Router is default in v15+. | Next.js App Router |

## Stack Patterns by Use Case

**For this project (clean, minimal portfolio with markdown):**
- Next.js App Router with static generation
- Tailwind for custom minimal aesthetic
- next-mdx-remote for flexible case study rendering
- No database (markdown files in repo)
- Vercel deployment

**If requirements change:**

**Need CMS (client wants admin panel):**
- Add Sanity or Contentful
- Keep next-mdx-remote for markdown rendering
- CMS stores content, portfolio queries via API

**Need animations/interactions:**
- Add Framer Motion for page transitions
- Add Lottie for micro-interactions
- Keep Tailwind for layout/styling

**Need blog with categories/tags:**
- Add content collections (./content/blog/, ./content/projects/)
- Add tag/category filtering with URL params
- Consider Contentlayer for type-safe content

## Version Compatibility

| Package | Compatible With | Notes |
|---------|-----------------|-------|
| next@15.x | react@18.3.x, react-dom@18.3.x | Next 15 requires React 18.3+ |
| next-mdx-remote@5.x | next@15.x | Verify compatibility when v5 releases |
| tailwindcss@3.x | postcss@8.x, autoprefixer@10.x | Auto-installed by create-next-app |
| sharp@0.33.x | node@18+ | Required for next/image in production |
| zod@3.x | typescript@5.x | Works best with TS strict mode |

**IMPORTANT:** Verify latest versions at installation time. Training data is from January 2025.

## Configuration Files Needed

```
.
├── next.config.ts          # Next.js config (image domains, MDX)
├── tailwind.config.ts      # Tailwind customization (colors, fonts)
├── postcss.config.js       # PostCSS (required by Tailwind)
├── tsconfig.json           # TypeScript config
├── .eslintrc.json          # ESLint rules
├── .prettierrc             # Prettier formatting
├── .prettierignore         # Files to skip formatting
└── .husky/pre-commit       # Git pre-commit hooks
```

## Sources & Confidence

| Area | Confidence | Source | Notes |
|------|------------|--------|-------|
| Next.js core | MEDIUM | Training data (Jan 2025) | Version 15 was in RC. Verify current stable. |
| Markdown processing | MEDIUM-HIGH | Standard patterns from training | next-mdx-remote standard, verify v5 release |
| Tailwind CSS | MEDIUM | Training data | v4 may be released by Feb 2026. Check docs. |
| Forms/validation | HIGH | Stable ecosystem | RHF + Zod unlikely to change |
| Image handling | MEDIUM | Next.js built-ins | Sharp version may differ |
| Dev tools | MEDIUM | Standard tooling | Versions from training data |

**Research limitations:**
- Web search/fetch tools unavailable during research
- Version numbers based on January 2025 training data
- Recommend verifying current versions via npm/official docs before installation
- Core recommendations (Next.js, Tailwind, next-mdx-remote) are stable patterns unlikely to change

**Verification recommended:**
1. Check Next.js docs for current stable version (15.x expected)
2. Verify next-mdx-remote v5 release status
3. Check if Tailwind v4 stable (v3.4.x confirmed from training)
4. Confirm sharp version compatible with current Next.js

---
*Stack research for: UX/UI design portfolio with Next.js + markdown*
*Researched: 2026-02-13*
*Confidence: MEDIUM (web verification unavailable, training data Jan 2025)*
