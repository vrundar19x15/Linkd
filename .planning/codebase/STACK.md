# Technology Stack

**Analysis Date:** 2026-02-13

## Overview

Minimal repository initialized for Chromatic visual testing CI/CD integration. No application source code present.

## Languages

- None (configuration only)

## Runtime

- Node.js v24.13.1
- npm v11.8.0

## Dependencies

**Dev-only:**
- `chromatic@^13.3.5` — Visual regression testing CLI for Storybook

## Configuration

**`package.json`:**
- name: "home"
- Scripts: `test` (stub), `build-storybook`
- Single dev dependency (chromatic)

**`.gitignore`:**
- `node_modules`

## Scripts

```
test              - echo "No tests specified" && exit 0
build-storybook   - build-storybook -o storybook-static
```

## Platform Requirements

- Node.js + npm
- Chromatic account (for visual testing)

---

*Stack analysis: 2026-02-13*
