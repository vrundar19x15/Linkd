# Requirements: Vrundar's Design Portfolio

**Defined:** 2026-02-13
**Core Value:** Visitors can explore design case studies and understand the thinking behind each project — the problem, the process, and the outcome.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Foundation

- [ ] **FOUND-01**: Site loads with Next.js App Router and TypeScript configured
- [ ] **FOUND-02**: Tailwind CSS provides utility-first styling with design tokens (colors, typography, spacing)
- [ ] **FOUND-03**: Custom fonts load without flash (FOUT/FOIT) via next/font
- [ ] **FOUND-04**: Root layout provides consistent navigation header and footer across all pages
- [ ] **FOUND-05**: Markdown processing pipeline transforms .md files into rendered React components
- [ ] **FOUND-06**: Images load optimized (WebP/AVIF, lazy loading, responsive sizes) via next/image

### Home Page

- [ ] **HOME-01**: Visitor sees a brief introduction/headline communicating who you are and what you do
- [ ] **HOME-02**: Visitor sees a grid of project cards linking to individual case studies
- [ ] **HOME-03**: Project cards display thumbnail image, project title, and brief description
- [ ] **HOME-04**: Project cards show graceful fallback when thumbnail image is missing

### Case Studies

- [ ] **CASE-01**: Each case study renders from a markdown file in the repo
- [ ] **CASE-02**: Case study pages follow a consistent structure: context, problem, process, solution, outcome
- [ ] **CASE-03**: Case study pages display high-quality images with proper optimization
- [ ] **CASE-04**: Dynamic routes generate static pages at build time via generateStaticParams
- [ ] **CASE-05**: Case study frontmatter provides metadata (title, description, thumbnail, tags, date)

### About Page

- [ ] **ABOUT-01**: Visitor can read bio and background information
- [ ] **ABOUT-02**: Visitor can see skills and areas of expertise
- [ ] **ABOUT-03**: About page has a professional, personal tone consistent with brand

### Contact

- [ ] **CNTC-01**: Visitor can submit a message via contact form with name, email, and message fields
- [ ] **CNTC-02**: Contact form validates input client-side before submission
- [ ] **CNTC-03**: Visitor can reach you via displayed email link
- [ ] **CNTC-04**: Visitor can find social links (LinkedIn)

### Visual Design

- [ ] **VISL-01**: Site uses clean, minimal aesthetic with consistent brand identity
- [ ] **VISL-02**: Typography hierarchy is clear and readable (16px+ body text)
- [ ] **VISL-03**: Color palette is cohesive and meets WCAG AA contrast requirements
- [ ] **VISL-04**: Whitespace and layout let the work breathe (Swiss design energy)

### Responsive & Performance

- [ ] **RESP-01**: Layout adapts gracefully to mobile, tablet, and desktop viewports
- [ ] **RESP-02**: Touch targets are minimum 44x44px on mobile
- [ ] **RESP-03**: Pages load in under 3 seconds on standard connections
- [ ] **RESP-04**: Site achieves 90+ Lighthouse performance score

### Accessibility

- [ ] **A11Y-01**: Semantic HTML with proper heading hierarchy across all pages
- [ ] **A11Y-02**: All images have descriptive alt text
- [ ] **A11Y-03**: Site is fully navigable via keyboard
- [ ] **A11Y-04**: Navigation includes skip-to-content link

### SEO & Metadata

- [ ] **SEO-01**: Each page has unique title and meta description
- [ ] **SEO-02**: Open Graph tags generate proper social media previews
- [ ] **SEO-03**: Sitemap generated for search engine indexing

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Enhancements

- **ENH-01**: Dark mode toggle respecting system preference
- **ENH-02**: Resume/CV download (PDF)
- **ENH-03**: Project filtering by category/role/tools
- **ENH-04**: Interactive prototypes or Figma embeds in case studies
- **ENH-05**: Micro-interactions and loading states
- **ENH-06**: Testimonials section from clients/colleagues
- **ENH-07**: Additional case studies beyond initial 3-4

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Blog/articles section | Not requested, scope creep risk — add in future milestone if committing to regular writing |
| CMS integration | Markdown files preferred for simplicity — no external service dependency |
| Analytics dashboard | Not prioritized for v1 — focus on content quality first |
| Complex animations/motion | Clean & minimal aesthetic — not bold & expressive |
| Auto-playing video backgrounds | Accessibility nightmare, performance killer |
| Custom cursor effects | Accessibility problem, breaks user expectations |
| Parallax scrolling | Motion sickness risk, performance cost, often gratuitous |
| Social media feed integration | Breaks when APIs change, content you don't control |
| Password-protected work | Friction for viewers, defeats SEO |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| — | — | — |

**Coverage:**
- v1 requirements: 30 total
- Mapped to phases: 0
- Unmapped: 30 ⚠️

---
*Requirements defined: 2026-02-13*
*Last updated: 2026-02-13 after initial definition*
