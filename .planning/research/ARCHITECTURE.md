# Architecture Patterns: Next.js Portfolio Site

**Domain:** UX/UI Design Portfolio
**Researched:** 2026-02-13
**Confidence:** HIGH

## Recommended Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    App Router (app/)                         │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  Layout  │  │   Page   │  │   Page   │  │   Page   │    │
│  │ (root)   │  │  (home)  │  │ (about)  │  │(projects)│    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │             │              │             │          │
├───────┴─────────────┴──────────────┴─────────────┴──────────┤
│                   UI Components Layer                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Content Processing                       │   │
│  │  (Markdown → React Components)                        │   │
│  └──────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│                      Data Layer                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                   │
│  │ Markdown │  │  Images  │  │  Config  │                   │
│  │  Files   │  │ (public/)│  │  Data    │                   │
│  └──────────┘  └──────────┘  └──────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Root Layout | Global shell (nav, footer, fonts, metadata) | `app/layout.tsx` with nav/footer components |
| Page Components | Route-specific UI, data fetching | `app/page.tsx`, `app/about/page.tsx` |
| UI Components | Reusable presentation components | `components/` or `app/components/` |
| Content Loader | Parse markdown, extract frontmatter | Server-side utilities in `lib/` |
| Image Handler | Optimize and serve images | Next.js Image component + `public/` |
| Contact Form | Handle form submission | Client component + API route or external service |

## Recommended Project Structure

```
portfolio/
├── app/                          # App Router (Next.js 13+)
│   ├── layout.tsx                # Root layout (nav, footer, fonts)
│   ├── page.tsx                  # Home page (project grid)
│   ├── about/
│   │   └── page.tsx              # About page
│   ├── projects/
│   │   ├── page.tsx              # Projects listing (optional)
│   │   └── [slug]/
│   │       └── page.tsx          # Individual project/case study
│   ├── contact/
│   │   └── page.tsx              # Contact form
│   └── api/                      # API routes (if needed)
│       └── contact/
│           └── route.ts          # Contact form handler
├── components/                   # Reusable UI components
│   ├── ProjectCard.tsx           # Project preview card
│   ├── Navigation.tsx            # Site navigation
│   ├── Footer.tsx                # Site footer
│   ├── ContactForm.tsx           # Contact form (client component)
│   └── MDXComponents.tsx         # Custom MDX component overrides
├── content/                      # Markdown case studies
│   └── projects/
│       ├── project-one.md
│       ├── project-two.md
│       └── project-three.md
├── lib/                          # Utility functions
│   ├── markdown.ts               # Parse markdown files
│   ├── projects.ts               # Project data access layer
│   └── utils.ts                  # Shared utilities
├── public/                       # Static assets
│   ├── images/
│   │   └── projects/             # Project images
│   ├── fonts/                    # Custom fonts (optional)
│   └── favicon.ico
├── styles/                       # Global styles (optional)
│   └── globals.css
├── next.config.js                # Next.js configuration
├── tailwind.config.ts            # Tailwind config (if using)
└── tsconfig.json                 # TypeScript config
```

### Structure Rationale

- **`app/` follows App Router conventions**: File-system routing with colocation support
- **`components/` for reusability**: Keeps UI components separate from route structure
- **`content/` for markdown files**: Clear separation of content from code
- **`lib/` for data access**: Centralized utilities for loading/parsing content
- **`public/` for static assets**: Standard Next.js convention for static files

## Architectural Patterns

### Pattern 1: File-System Based Routing

**What:** Next.js App Router uses folder structure to define routes. Each folder represents a URL segment, and special files (`page.tsx`, `layout.tsx`) define UI.

**When to use:** Always with App Router (default for Next.js 13+)

**Trade-offs:**
- **Pros:** Intuitive, reduces boilerplate, automatic code splitting
- **Cons:** Less flexible than manual route configuration

**Example:**
```typescript
// app/projects/[slug]/page.tsx
export async function generateStaticParams() {
  const projects = await getProjects()
  return projects.map((project) => ({
    slug: project.slug,
  }))
}

export default async function ProjectPage({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  const project = await getProject(slug)
  return <div>{project.title}</div>
}
```

### Pattern 2: Server Components by Default

**What:** All components in `app/` are Server Components unless marked with `'use client'`. Server Components fetch data on the server and don't send JavaScript to the client.

**When to use:** Use Server Components for data fetching, content rendering. Use Client Components only for interactivity (forms, animations, state).

**Trade-offs:**
- **Pros:** Better performance, smaller bundle size, direct database/filesystem access
- **Cons:** Cannot use browser APIs, hooks like `useState`, `useEffect`

**Example:**
```typescript
// app/projects/page.tsx (Server Component - default)
import { getProjects } from '@/lib/projects'

export default async function ProjectsPage() {
  const projects = await getProjects() // Direct filesystem access
  return (
    <div>
      {projects.map(project => (
        <ProjectCard key={project.slug} project={project} />
      ))}
    </div>
  )
}

// components/ContactForm.tsx (Client Component)
'use client'

import { useState } from 'react'

export function ContactForm() {
  const [email, setEmail] = useState('')
  // Interactive form logic
}
```

### Pattern 3: Content from Markdown Files

**What:** Store case studies as markdown files with frontmatter. Parse them server-side at build time for static generation.

**When to use:** Portfolio sites, blogs, documentation - any content-heavy site

**Trade-offs:**
- **Pros:** Easy content editing, version control friendly, no database needed
- **Cons:** Requires build step for updates, not suitable for frequently changing content

**Example:**
```typescript
// lib/projects.ts
import fs from 'fs'
import path from 'path'
import matter from 'gray-matter'

const projectsDirectory = path.join(process.cwd(), 'content/projects')

export function getProject(slug: string) {
  const fullPath = path.join(projectsDirectory, `${slug}.md`)
  const fileContents = fs.readFileSync(fullPath, 'utf8')
  const { data, content } = matter(fileContents)

  return {
    slug,
    frontmatter: data,
    content,
  }
}

export function getAllProjects() {
  const filenames = fs.readdirSync(projectsDirectory)
  return filenames
    .filter(filename => filename.endsWith('.md'))
    .map(filename => {
      const slug = filename.replace(/\.md$/, '')
      return getProject(slug)
    })
}
```

### Pattern 4: Static Site Generation (SSG)

**What:** Pre-render all pages at build time using `generateStaticParams`. Results in fast page loads with no server required.

**When to use:** Portfolio sites where content doesn't change frequently

**Trade-offs:**
- **Pros:** Maximum performance, can host on CDN, no server costs
- **Cons:** Requires rebuild to update content

**Example:**
```typescript
// app/projects/[slug]/page.tsx
export async function generateStaticParams() {
  const projects = await getAllProjects()
  return projects.map((project) => ({
    slug: project.slug,
  }))
}

// This tells Next.js to disallow dynamic routes not in generateStaticParams
export const dynamicParams = false
```

### Pattern 5: Image Optimization with Next.js Image

**What:** Use `next/image` component for automatic image optimization (resizing, format conversion, lazy loading).

**When to use:** All images, especially case study images

**Trade-offs:**
- **Pros:** Automatic optimization, responsive images, better performance
- **Cons:** Requires configuration for external images

**Example:**
```typescript
import Image from 'next/image'

export function ProjectHero({ image, alt }: { image: string; alt: string }) {
  return (
    <div className="relative w-full h-[60vh]">
      <Image
        src={image}
        alt={alt}
        fill
        sizes="100vw"
        priority
        className="object-cover"
      />
    </div>
  )
}
```

## Data Flow

### Request Flow (Static Site)

```
[Build Time]
    ↓
[generateStaticParams] → Get all project slugs
    ↓
[Page Component] → Fetch markdown content for each slug
    ↓
[Markdown Parser] → Parse frontmatter + content
    ↓
[React Rendering] → Convert markdown to HTML/JSX
    ↓
[Static HTML Files] → Generated and cached
    ↓
[User Request] → Instant page load (served from CDN)
```

### Content Loading Flow

```
[Markdown File]
    ↓
[gray-matter] → Extract frontmatter (title, date, tags, etc.)
    ↓
[markdown parser] → Convert markdown to HTML/JSX
    ↓
[React Component] → Render with custom components
    ↓
[Static HTML] → Served to user
```

### Component Composition

```
[Root Layout (Server Component)]
    ↓ (children prop)
[Page (Server Component)] → Fetches data
    ↓ (props)
[UI Components (Server Components)] → Presentation
    ↓ (props)
[Interactive Components (Client Components)] → User interactions
```

### Key Data Flows

1. **Project Loading:** Filesystem → Markdown parser → Frontmatter extraction → Page rendering
2. **Image Loading:** `public/images/` → Next.js Image optimizer → Responsive srcset → Browser
3. **Navigation:** Link component → Client-side routing → Prefetched pages → Instant navigation
4. **Contact Form:** Client input → API route or external service → Email/database

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-50 projects | Current architecture is perfect. Static generation handles this easily. |
| 50-200 projects | Consider incremental static regeneration (ISR) for subset of projects. Keep most popular ones static. |
| 200+ projects | Consider moving to on-demand rendering for older projects. Use edge caching. May need CMS for content management. |

### Scaling Priorities

1. **First bottleneck:** Build time with many projects
   - **Fix:** Use ISR (`revalidate`) for less popular projects
   - **Fix:** Implement `dynamicParams = true` to render on first visit
2. **Second bottleneck:** Image storage and optimization
   - **Fix:** Use external image hosting (Cloudinary, Imgix) with `remotePatterns`
   - **Fix:** Implement image CDN with edge caching

## Anti-Patterns to Avoid

### Anti-Pattern 1: Using Client Components Everywhere

**What people do:** Mark all components with `'use client'` "just in case"

**Why it's wrong:**
- Sends unnecessary JavaScript to browser
- Loses benefits of server components (direct data access, no hydration cost)
- Slower page loads

**Do this instead:** Use Server Components by default. Only add `'use client'` when you need:
- State (`useState`, `useReducer`)
- Effects (`useEffect`, `useLayoutEffect`)
- Event handlers (`onClick`, `onChange`)
- Browser APIs (`window`, `localStorage`)

### Anti-Pattern 2: Fetching Data in Client Components

**What people do:** Use `useEffect` + `fetch` in client components for initial data

**Why it's wrong:**
- Waterfall requests (HTML → JS → Data)
- Flash of loading states
- SEO problems (content not in initial HTML)

**Do this instead:** Fetch in Server Components, pass as props to Client Components:
```typescript
// Good: Server Component fetches
async function ProjectPage() {
  const project = await getProject() // Server-side fetch
  return <ProjectDisplay project={project} /> // Pass to client
}

// Bad: Client Component fetches
'use client'
function ProjectPage() {
  const [project, setProject] = useState(null)
  useEffect(() => {
    fetch('/api/project').then(...)  // Client-side waterfall
  }, [])
}
```

### Anti-Pattern 3: Not Using generateStaticParams

**What people do:** Rely on dynamic rendering for static content

**Why it's wrong:**
- Slower page loads (requires server processing)
- Higher hosting costs (need server instead of CDN)
- Worse SEO (slower Time to First Byte)

**Do this instead:** Always use `generateStaticParams` for portfolio projects:
```typescript
export async function generateStaticParams() {
  const projects = await getAllProjects()
  return projects.map(p => ({ slug: p.slug }))
}
```

### Anti-Pattern 4: Hardcoding Image Dimensions

**What people do:** Use fixed pixel dimensions for all images

**Why it's wrong:**
- Not responsive
- Layout shift on mobile
- Poor mobile experience

**Do this instead:** Use responsive patterns:
```typescript
// Responsive: fills container
<Image
  src="/project.jpg"
  alt="Project"
  fill
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
  className="object-cover"
/>
```

### Anti-Pattern 5: Deeply Nested Route Groups

**What people do:** Create complex nested folder structures with route groups

**Why it's wrong:**
- Hard to navigate codebase
- Confusing URL structure
- Over-engineering for simple portfolio

**Do this instead:** Keep it flat:
```
✅ Good:
app/
  page.tsx          → /
  about/page.tsx    → /about
  projects/[slug]/page.tsx → /projects/[slug]

❌ Bad:
app/
  (marketing)/
    (home)/
      (components)/
        page.tsx
```

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Contact Form | API route → Email service (Resend, SendGrid) | Use API route to hide email credentials |
| Analytics | Script in root layout or third-party component | Google Analytics, Plausible, Vercel Analytics |
| Image Hosting | `remotePatterns` in `next.config.js` | Cloudinary, Imgix for large portfolios |
| Font Loading | `next/font` with local or Google Fonts | Automatic optimization, no layout shift |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Page ↔ Components | Props (Server) or Context (Client) | Pass data down, keep components pure |
| Components ↔ Lib | Direct imports | Lib functions are utilities, no state |
| Content ↔ Parser | File system APIs (server-side) | Use `fs`, `path` in Server Components or lib |
| Client ↔ API Routes | `fetch` from Client Components | For form submissions, dynamic actions |

## Build Order Implications for Roadmap

### Phase 1: Foundation (Build First)
**Why:** Everything depends on these
- Root layout (navigation, footer)
- Basic styles and typography
- Markdown parsing utilities (`lib/markdown.ts`)
- Project data access layer (`lib/projects.ts`)

### Phase 2: Static Pages (Build Second)
**Why:** Independent, no complex dependencies
- Home page (can start with placeholder project cards)
- About page
- Contact page (without form functionality first)

### Phase 3: Dynamic Project Pages (Build Third)
**Why:** Depends on markdown utilities from Phase 1
- `app/projects/[slug]/page.tsx`
- `generateStaticParams` implementation
- MDX/Markdown rendering

### Phase 4: Enhancement (Build Last)
**Why:** Polish layer on top of working site
- Contact form functionality
- Image optimization
- SEO metadata
- Analytics integration

### Critical Path
```
Markdown Parser → Project Data Layer → Dynamic Routes → UI Components
```

This is the dependency chain. You cannot build dynamic project pages without the markdown parser, so start there.

## Sources

**HIGH confidence** - All patterns verified from official Next.js documentation (version 16.1.6, accessed 2026-02-13):

- [Next.js App Router Routing](https://nextjs.org/docs/app/building-your-application/routing)
- [Server and Client Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
- [Data Fetching](https://nextjs.org/docs/app/building-your-application/data-fetching)
- [generateStaticParams API](https://nextjs.org/docs/app/api-reference/functions/generate-static-params)
- [MDX Integration](https://nextjs.org/docs/app/building-your-application/configuring/mdx)
- [Image Component](https://nextjs.org/docs/app/api-reference/components/image)
- [Portfolio Starter Kit](https://vercel.com/templates/next.js/portfolio-starter-kit) (Official template reference)

---
*Architecture research for: Next.js UX/UI Design Portfolio*
*Researched: 2026-02-13*
