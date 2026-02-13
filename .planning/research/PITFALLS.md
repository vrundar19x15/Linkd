# Pitfalls Research

**Domain:** UX/UI Design Portfolio Website (Next.js SSG)
**Researched:** 2026-02-13
**Confidence:** MEDIUM-HIGH

## Critical Pitfalls

### Pitfall 1: Image Optimization Neglect

**What goes wrong:**
Portfolios become unusably slow due to unoptimized images. Case study pages with 10-20 high-resolution mockups can exceed 50MB, causing 10+ second load times. Users bounce before seeing work.

**Why it happens:**
Designers export full-resolution images from Figma/Sketch (3000x2000px+ at 2x retina) and drop them directly into markdown. Next.js Image component requires explicit configuration, and developers skip it thinking static export handles everything.

**How to avoid:**
- Use Next.js `<Image>` component with explicit width/height for every image
- Configure `remotePatterns` in `next.config.js` if using external image hosts
- Set appropriate `sizes` prop for responsive images: `sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"`
- Use `quality={75}` for case study images (default is appropriate, but verify)
- Add blur placeholders for above-fold hero images: `placeholder="blur" blurDataURL={...}`
- Implement lazy loading for images below the fold (default behavior)

**Warning signs:**
- Browser DevTools Network tab shows images > 500KB
- Lighthouse Performance score < 50
- First Contentful Paint (FCP) > 3 seconds
- Layout shift (CLS) > 0.1 as images load

**Phase to address:**
Phase 1 (Foundation) - Configure Image component wrapper/helper and establish image optimization workflow before adding content.

**Source:** [Next.js Image Documentation](https://nextjs.org/docs/pages/api-reference/components/image) (MEDIUM confidence - verified with official docs)

---

### Pitfall 2: Missing `sizes` Attribute on Responsive Images

**What goes wrong:**
Browser downloads unnecessarily large images. A mobile user on 375px viewport downloads 1920px images because Next.js assumes `sizes="100vw"` when the `fill` prop is used without explicit sizes. Wastes bandwidth and slows load times by 2-3x.

**Why it happens:**
Developers use `fill` prop for flexibility but forget that browsers need the `sizes` hint to choose appropriate image from srcset. Next.js generates full srcset (640w, 750w, 828w, 1080w...) but browser picks wrong size without guidance.

**How to avoid:**
- Always pair `fill` prop with explicit `sizes` attribute
- Calculate sizes based on actual layout: `sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"`
- For full-width hero images: `sizes="100vw"`
- For grid layouts: `sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"`
- Test in DevTools Network panel - verify correct image size downloads at different viewports

**Warning signs:**
- Mobile devices download desktop-sized images
- Network tab shows 1920px images on 375px viewport
- Unnecessary data usage spikes
- DevTools Console warning: "Image with `fill` is missing `sizes` prop"

**Phase to address:**
Phase 1 (Foundation) - Document in component guidelines and add to Image wrapper component with sensible defaults.

**Source:** [Next.js Image Documentation - sizes property](https://nextjs.org/docs/pages/api-reference/components/image#sizes) (HIGH confidence - official docs)

---

### Pitfall 3: Forgetting Remote Image Configuration

**What goes wrong:**
Build fails or images return 400 Bad Request errors. External images (from CMS, Figma exports hosted on S3, etc.) fail to load because Next.js blocks unconfigured remote domains for security.

**Why it happens:**
Next.js Image Optimization API requires explicit configuration of allowed remote patterns. Developers test with local images during development, then deploy and discover remote images are blocked. Adding just the domain isn't enough - need protocol, pathname patterns, and search parameters.

**How to avoid:**
Configure `remotePatterns` in `next.config.js` before deploying:

```js
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 's3.amazonaws.com',
        port: '',
        pathname: '/your-bucket/portfolio-images/**',
        search: '', // Empty string blocks query params
      },
    ],
  },
}
```

- Be specific with pathname patterns - use `/portfolio/**` not `/**`
- Omit `search` property if query strings are needed (versioning, CDN parameters)
- Never use wildcard hostname like `**` in production (security risk)
- For development, consider separate config with broader patterns

**Warning signs:**
- 400 Bad Request on image URLs
- Console error: "Invalid src prop (...) on `next/image`, hostname is not configured"
- Images work in dev but fail in production
- Build succeeds but runtime image loading fails

**Phase to address:**
Phase 1 (Foundation) - Configure during initial setup, before adding any remote images. Add to deployment checklist.

**Source:** [Next.js Image Documentation - remotePatterns](https://nextjs.org/docs/pages/api-reference/components/image#remotepatterns) (HIGH confidence - official docs)

---

### Pitfall 4: Static Export Configuration Mismatch

**What goes wrong:**
Project configured for SSG but uses features incompatible with static export (`next export`). Build fails or dynamic features silently break. Common with contact forms, image optimization, or dynamic routing.

**Why it happens:**
Next.js has two "static" modes: SSG (pre-render pages) and Static Export (pure HTML/CSS/JS). Static Export disables Image Optimization API by default. Developers assume "SSG portfolio" means `output: 'export'` but this breaks `<Image>` component without custom loader.

**How to avoid:**
- For Vercel/Netlify deployment: Use SSG without `output: 'export'` - Image Optimization works automatically
- For true static export (GitHub Pages, S3):
  - Set `output: 'export'` in next.config.js
  - Add `images.unoptimized = true` OR configure custom loader
  - Consider using `next-image-export-optimizer` package
- Test build locally: `npm run build` then check `.next/` or `out/` directory structure
- Verify images load in production preview before deploying

**Warning signs:**
- Image component renders but images don't display in production
- Build output shows `Error: Image Optimization using Next.js' default loader is not compatible with export`
- Contact form submission works in dev but not production
- Dynamic routes generate 404s in production

**Phase to address:**
Phase 1 (Foundation) - Decide deployment target and configure accordingly. Document in README.

**Source:** [Next.js Static Export Documentation](https://nextjs.org/docs/pages/building-your-application/deploying/static-exports) (MEDIUM confidence - based on training data, needs verification for Next.js 16)

---

### Pitfall 5: Markdown Rendering Security Vulnerabilities

**What goes wrong:**
XSS vulnerabilities if markdown allows raw HTML. Case studies with embedded scripts or malicious content can execute in browser. Even self-authored content becomes risky if markdown files are ever edited via CMS or third-party tools.

**Why it happens:**
Popular markdown parsers like `marked` enable HTML by default. Developers assume "I control the content" means security doesn't matter, but markdown files get committed to git, edited by collaborators, or eventually moved to a CMS.

**How to avoid:**
- Use `react-markdown` with default settings (HTML disabled by default)
- If using `marked` or similar, explicitly disable HTML: `marked.setOptions({ mangle: false, headerIds: false })`
- Sanitize any HTML with `DOMPurify` if HTML support is required
- Use `remark-gfm` for GitHub Flavored Markdown features (tables, task lists) instead of raw HTML
- Implement Content Security Policy (CSP) headers in `next.config.js`

**Warning signs:**
- Markdown parser allows `<script>` tags
- Inspector shows inline event handlers (`onclick`, `onerror`) in rendered HTML
- DevTools Console shows CSP violations
- Security audits flag XSS vulnerabilities

**Phase to address:**
Phase 2 (Content System) - Configure markdown parser with security settings before adding case studies.

**Source:** Based on training data about markdown parsers (LOW confidence - needs verification with specific library docs)

---

### Pitfall 6: Missing Width/Height on Static Images

**What goes wrong:**
Layout shift (CLS) as images load. Content jumps around, frustrating UX. Hero sections collapse then expand, pushing content down. Google penalizes in Core Web Vitals.

**Why it happens:**
Next.js requires explicit `width` and `height` props on Image component (except when using `fill`). Developers importing static images (local files) get automatic dimensions, but forget to add them for remote URLs or when using dynamic imports. Browser can't reserve space without dimensions.

**How to avoid:**
- For static imports: dimensions automatic `import hero from './hero.png'` → use `<Image src={hero} />`
- For remote URLs: always provide width/height: `<Image src="https://..." width={1200} height={800} />`
- For unknown dimensions: use `fill` prop with parent container sizing
- Store image metadata in frontmatter:
  ```yaml
  heroImage: "/images/hero.jpg"
  heroWidth: 1200
  heroHeight: 800
  ```
- Use `aspect-ratio` CSS on container with `fill` prop as fallback

**Warning signs:**
- Lighthouse flags "Image elements do not have explicit width and height"
- CLS score > 0.1
- Visible content jumping as page loads
- Console warning: "Image is missing required `width` and `height` properties"

**Phase to address:**
Phase 2 (Content System) - Enforce in markdown processing pipeline. Add image metadata validation.

**Source:** [Next.js Image Documentation - width and height](https://nextjs.org/docs/pages/api-reference/components/image#width-and-height) (HIGH confidence - official docs)

---

### Pitfall 7: Font Loading Flash (FOUT/FOIT)

**What goes wrong:**
Text renders in system font then "flashes" to custom font (FOUT - Flash of Unstyled Text) or text is invisible until font loads (FOIT - Flash of Invisible Text). Jarring visual experience, especially on slow connections.

**Why it happens:**
Custom fonts loaded via `<link>` in `<head>` or `@import` in CSS. Browser renders page before fonts download. Developers don't use Next.js font optimization or forget to preload critical fonts.

**How to avoid:**
- Use `next/font/google` for Google Fonts (auto-optimized, self-hosted)
- Use `next/font/local` for custom fonts
- Apply fonts in `_app.js` or `_document.js` globally:
  ```tsx
  import { Inter } from 'next/font/google'
  const inter = Inter({ subsets: ['latin'] })

  export default function MyApp({ Component, pageProps }) {
    return (
      <main className={inter.className}>
        <Component {...pageProps} />
      </main>
    )
  }
  ```
- For critical text (hero headlines), add `font-display: optional` or ensure font loads fast
- Include only necessary subsets: `subsets: ['latin']` not all weights

**Warning signs:**
- Visible font swap on page load
- Text flickers between fonts
- Hero text invisible for 1-2 seconds
- Lighthouse flags "Ensure text remains visible during webfont load"

**Phase to address:**
Phase 1 (Foundation) - Configure fonts before adding content. Test on throttled connection.

**Source:** [Next.js Font Optimization Documentation](https://nextjs.org/docs/pages/building-your-application/optimizing/fonts) (HIGH confidence - official docs)

---

### Pitfall 8: Over-nesting Case Study Routes

**What goes wrong:**
URLs become unwieldy: `/work/projects/case-studies/saas-redesign` instead of `/work/saas-redesign`. Breaks user expectations, harder to share, worse SEO. Deep nesting makes static generation configuration complex.

**Why it happens:**
Developers mirror file system structure from Figma/design tools or overthink taxonomy. "Projects" folder contains "Case Studies" folder contains actual work. Unnecessary hierarchy from design organization bleeds into URL structure.

**How to avoid:**
- Keep it flat: `/work/[slug]` not `/work/projects/case-studies/[slug]`
- Use single dynamic route: `pages/work/[slug].js`
- Store taxonomy in frontmatter, not file paths:
  ```yaml
  category: "Product Design"
  type: "Case Study"
  year: 2024
  ```
- Filter/organize at render time, not in routing
- Reserve nested routes for truly hierarchical content (e.g., `/blog/[category]/[slug]` if categories are navigable)

**Warning signs:**
- URLs longer than 3-4 segments
- Need to explain URL structure to users
- Complex `getStaticPaths` logic
- Many redirects from previous URL structures

**Phase to address:**
Phase 1 (Foundation) - Define URL structure before creating pages. Document in architecture decisions.

**Source:** Based on training data (LOW confidence - general web best practices)

---

### Pitfall 9: Contact Form Without Validation + Rate Limiting

**What goes wrong:**
Spam submissions fill inbox. Bots discover form and submit thousands of entries. Serverless function costs spike. Email quota exhausted. Legitimate inquiries buried in spam.

**Why it happens:**
Simple contact form with no protection: direct POST to serverless function that sends email. No client-side validation, no server-side verification, no rate limiting, no CAPTCHA. Developers prioritize "get it working" over "make it secure."

**How to avoid:**
- Client-side validation: Required fields, email format, character limits
- Server-side validation: Never trust client data, re-validate everything
- Rate limiting:
  - IP-based: Max 3 submissions per hour per IP
  - Email-based: Max 1 submission per email per day
  - Use Vercel Edge Config or Redis for rate limit storage
- Add honeypot field (hidden input, reject if filled)
- Implement CAPTCHA (reCAPTCHA v3, hCaptcha, Cloudflare Turnstile)
- Use form service (Formspree, Netlify Forms, Basin) instead of custom serverless function
- Email notifications: Include timestamp, IP, user agent for spam tracking

**Warning signs:**
- Inbox flooded with identical messages
- Serverless function invocations spike
- Email service shows "quota exceeded"
- Contact form submissions from suspicious IPs/countries
- Forms submitted faster than humanly possible

**Phase to address:**
Phase 3 (Contact Form) - Add validation and rate limiting from day one. Don't "add security later."

**Source:** Based on training data about form security (MEDIUM confidence - general security best practices)

---

### Pitfall 10: No Build-Time 404 Detection for Broken Links

**What goes wrong:**
Case study links to other projects break silently. Internal navigation fails. Users encounter 404s. No awareness of broken links until production or user reports.

**Why it happens:**
Markdown links point to `/work/old-project-slug` but slug changed or project removed. Static site generation doesn't validate internal links. No CI check for broken references.

**How to avoid:**
- Add link validation to build process:
  ```js
  // scripts/validate-links.js
  // Parse all markdown, extract internal links, verify targets exist
  ```
- Use remark plugin: `remark-validate-links` or `remark-lint-no-dead-urls`
- Create link helper component that validates in dev mode:
  ```tsx
  <ProjectLink slug="saas-redesign" /> // Warns if project doesn't exist
  ```
- Generate sitemap during build - forces discovery of all routes
- Add to CI/CD: fail build if broken links detected
- Implement fallback route that suggests similar projects

**Warning signs:**
- 404 errors in production analytics
- Users report "project not found"
- Hover tooltips show dead links
- Manual click-testing required to verify navigation

**Phase to address:**
Phase 2 (Content System) - Add validation when implementing markdown processing. Include in deployment checklist.

**Source:** Based on training data (LOW confidence - needs verification with specific tooling)

---

## Technical Debt Patterns

Shortcuts that seem reasonable but create long-term problems.

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Storing images in `/public` unoptimized | Fast to implement, no config | Slow load times, no auto-optimization, large bundle | Never for production - prototyping only |
| Using `<img>` instead of `<Image>` | No props required, simpler syntax | No optimization, layout shift, poor performance | Never in Next.js - always use `<Image>` |
| Markdown files without frontmatter schema | Easy to start writing | Inconsistent metadata, hard to query, breaks features | Only in MVP phase, migrate ASAP |
| Inline styles instead of CSS modules | Faster initial development | Harder to maintain, no theme system, specificity issues | Quick prototypes, never final implementation |
| No TypeScript types for frontmatter | Less boilerplate | Runtime errors, poor DX, hard to refactor | Only if time-constrained, add types by Phase 2 |
| Using `getStaticProps` without revalidation | Simpler config | Stale content, manual rebuilds required | Acceptable if content rarely changes |
| Hardcoded colors instead of CSS variables | No abstraction overhead | Impossible to theme, painful updates | Only in MVP if brand undefined, never after Phase 1 |
| Single large CSS file | No import management | Poor performance, everything loads everywhere | Never - split by route/component from start |

## Integration Gotchas

Common mistakes when connecting to external services.

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Email service (SendGrid, Resend) | API key in client code | Use serverless function, store key in env vars |
| Analytics (GA, Plausible) | Blocking render, loading synchronously | Use Next.js Script component with `strategy="afterInteractive"` |
| CMS (Contentful, Sanity) | Fetching in client component | Use `getStaticProps`, fetch at build time |
| Form service (Formspree) | Exposing form ID in open source | Use proxy serverless function or accept exposure with rate limits |
| Image CDN (Cloudinary, Imgix) | Not configuring custom loader | Configure loader in next.config.js for automatic optimization |
| Font files (self-hosted) | Loading from CDN | Use `next/font/local`, self-host in `/public` or import directly |

## Performance Traps

Patterns that work at small scale but fail as usage grows.

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Loading all case studies on homepage | Slow initial load, large bundle | Paginate or limit to 6-9 featured projects | > 12 projects |
| No image lazy loading | Long FCP, poor LCP | Use default `loading="lazy"` except above-fold | > 5 images per page |
| Reading all markdown files in `getStaticPaths` | Slow builds | Cache parsed results, use incremental static regeneration | > 50 markdown files |
| No code splitting by route | Large initial JavaScript bundle | Use dynamic imports for heavy components: `const Gallery = dynamic(() => import('./Gallery'))` | > 300KB JS bundle |
| Embedding videos without lazy loading | Massive page weight | Use `<video>` with poster, or YouTube embed with `facade` | > 2 videos per page |
| No `revalidate` in `getStaticProps` | Stale content, slow deploys | Add `revalidate: 3600` for content that changes occasionally | Content updates > 1/week |
| Loading analytics scripts in `<head>` | Blocks render, poor FCP | Use `next/script` with `strategy="afterInteractive"` or `lazyOnload` | Always - no scale threshold |

## Security Mistakes

Domain-specific security issues beyond general web security.

| Mistake | Risk | Prevention |
|---------|------|------------|
| Allowing HTML in markdown | XSS attacks, code injection | Use `react-markdown` with HTML disabled, sanitize with DOMPurify if needed |
| Exposing email directly in markup | Spam, scraper bots | Use contact form, or obfuscate with `email[at]domain[dot]com` + JS reveal |
| No CORS on API routes | CSRF attacks, data leakage | Configure CORS headers in `next.config.js` or serverless functions |
| Storing secrets in `.env` without `.gitignore` | Credentials exposed in git history | Verify `.env` in `.gitignore`, use `.env.local` for secrets |
| No rate limiting on serverless functions | DOS attacks, cost spike | Implement rate limiting with Vercel Edge Config or Upstash Redis |
| Including private projects in public repo | NDA violations, client data exposed | Use environment-based content filtering, store sensitive work in private CMS |

## UX Pitfalls

Common user experience mistakes in this domain.

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| No loading states on case study page | Blank screen, user confusion | Add skeleton screens or loading indicators |
| Images without alt text | Inaccessible to screen readers, poor SEO | Enforce alt text in markdown schema, fail build if missing |
| Tiny click targets on mobile | Frustrating navigation, mis-taps | Minimum 44x44px touch targets, test on real devices |
| No back-to-top button on long case studies | Tedious scrolling | Add sticky back-to-top button after scrolling 2 viewports |
| No image zoom/lightbox | Can't see design details | Implement click-to-zoom or lightbox gallery |
| Contact form success shows on same page | User unsure if submitted | Redirect to `/thanks` page or show prominent confirmation |
| Case studies load slowly with no feedback | User assumes site broken | Add progress bar or loading animation |
| No breadcrumb navigation | Lost in site hierarchy | Add breadcrumbs: Home > Work > Project Name |
| External links open in same tab | User loses place in portfolio | Add `target="_blank" rel="noopener noreferrer"` to external links |

## "Looks Done But Isn't" Checklist

Things that appear complete but are missing critical pieces.

- [ ] **Images:** Often missing `alt` text — verify every image has descriptive alt (not "image" or filename)
- [ ] **Links:** Often missing `target="_blank"` on external links — verify external links open new tab with `rel="noopener"`
- [ ] **Forms:** Often missing error states — verify each field shows validation error styling and message
- [ ] **Forms:** Often missing loading state — verify submit button shows loading indicator and is disabled during submission
- [ ] **Case studies:** Often missing meta descriptions — verify each page has unique meta description for SEO
- [ ] **Case studies:** Often missing Open Graph images — verify social share preview with og:image tag
- [ ] **Navigation:** Often missing active state — verify current page highlighted in nav
- [ ] **Analytics:** Often missing conversion tracking — verify contact form submission tracked as goal/event
- [ ] **Mobile:** Often missing viewport meta tag — verify `<meta name="viewport" content="width=device-width, initial-scale=1">` in `_document.js`
- [ ] **Fonts:** Often missing fallback fonts — verify `font-family` includes system fallbacks
- [ ] **404 page:** Often using default Next.js page — verify custom 404 page exists with navigation back to site
- [ ] **Sitemap:** Often missing XML sitemap — verify sitemap.xml generated and submitted to Google Search Console

## Recovery Strategies

When pitfalls occur despite prevention, how to recover.

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Unoptimized images deployed | MEDIUM | 1. Wrap all `<img>` with `<Image>`, 2. Add width/height props, 3. Configure remotePatterns, 4. Rebuild and redeploy |
| Broken internal links in production | LOW | 1. Add link validation script, 2. Fix broken links, 3. Add CI check, 4. Redeploy |
| Spam from contact form | LOW-MEDIUM | 1. Add rate limiting immediately, 2. Implement honeypot, 3. Add CAPTCHA if spam continues, 4. Review and delete spam |
| Poor performance scores | MEDIUM-HIGH | 1. Run Lighthouse audit, 2. Fix image optimization, 3. Add lazy loading, 4. Optimize fonts, 5. Code split heavy components |
| Missing alt text | LOW | 1. Audit all images with script, 2. Add alt text to markdown, 3. Rebuild |
| Layout shift (CLS) issues | MEDIUM | 1. Add width/height to all images, 2. Reserve space for dynamic content, 3. Test on throttled connection |
| XSS vulnerability in markdown | HIGH | 1. Switch markdown parser to secure option, 2. Audit all content, 3. Add CSP headers, 4. Security audit, 5. Deploy immediately |
| Deep URL structure deployed | HIGH | 1. Implement redirects from old URLs, 2. Refactor to flat structure, 3. Update all internal links, 4. Submit new sitemap |
| Wrong Next.js export mode | MEDIUM | 1. Review deployment target, 2. Update next.config.js, 3. Reconfigure images, 4. Test locally, 5. Redeploy |

## Pitfall-to-Phase Mapping

How roadmap phases should address these pitfalls.

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Image optimization neglect | Phase 1: Foundation | Lighthouse score > 90, images < 200KB |
| Missing sizes attribute | Phase 1: Foundation | DevTools shows correct image sizes per viewport |
| Remote image config | Phase 1: Foundation | Production build succeeds, images load |
| Static export mismatch | Phase 1: Foundation | `npm run build` succeeds, preview matches dev |
| Font loading flash | Phase 1: Foundation | No visible font swap on page load |
| Over-nested routes | Phase 1: Foundation | URLs match structure in architecture doc |
| Markdown security | Phase 2: Content System | Security audit passes, no HTML injection |
| Missing image dimensions | Phase 2: Content System | CLS score < 0.1, no layout shift |
| Broken link detection | Phase 2: Content System | CI fails on broken links, build validates |
| Contact form security | Phase 3: Contact Form | Rate limiting works, honeypot catches bots |

## Sources

**HIGH Confidence (Official Docs):**
- [Next.js Image Component Documentation](https://nextjs.org/docs/pages/api-reference/components/image) - Image optimization, sizes, remotePatterns
- [Next.js Font Optimization](https://nextjs.org/docs/pages/building-your-application/optimizing/fonts) - Font loading, FOUT/FOIT prevention
- [Next.js Static Site Generation](https://nextjs.org/docs/pages/building-your-application/rendering/static-site-generation) - getStaticProps, getStaticPaths

**MEDIUM Confidence (Training Data + Common Patterns):**
- Contact form security (general security best practices)
- URL structure recommendations (SEO best practices)

**LOW Confidence (Needs Verification):**
- Markdown security specifics (depends on chosen parser)
- Link validation tooling (depends on chosen implementation)
- Static export behavior in Next.js 16 (needs current docs verification)

---
*Pitfalls research for: UX/UI Design Portfolio Website (Next.js SSG)*
*Researched: 2026-02-13*
