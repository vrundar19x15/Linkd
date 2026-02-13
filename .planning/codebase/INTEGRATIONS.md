# External Integrations

**Analysis Date:** 2026-02-13

## Overview

Minimal integration surface. Only Chromatic for visual testing.

## Services

**Chromatic:**
- Purpose: Visual regression testing and Storybook hosting
- SDK: `chromatic@^13.3.5` (dev dependency)
- Auth: Requires `CHROMATIC_PROJECT_TOKEN` environment variable at CI time
- Integration: `build-storybook` script generates static output for Chromatic

## Databases

None.

## Authentication

None.

## APIs

None — no application code, no API calls.

## CI/CD

- Chromatic integration via `build-storybook` script
- Build output: `storybook-static/` directory
- Log: `build-storybook.log` captures Chromatic build output

## Environment Variables

- `CHROMATIC_PROJECT_TOKEN` — required for Chromatic CI (not stored in repo)

---

*Integration audit: 2026-02-13*
