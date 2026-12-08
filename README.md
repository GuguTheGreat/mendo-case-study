# Mendô — Institutional website & custom CMS

![Mendô brand and cookie photography](assets/mendo-cover.jpg)

**Project case study | React · Vite · Supabase · Cloudflare Workers**

Mendô is an institutional website and content management platform designed for a café. The goal was to create a distinctive, mobile-first experience while giving the owner independent control of campaigns, menu items, photographs and business information. Unlike an e-commerce platform, it focuses on presenting the brand and encouraging visits, without a cart or payment integration.

## Features

- Responsive editorial layout with distinct mobile and desktop compositions.
- Rotating campaign banners, subtle scroll animations and parallax.
- Editable categories, menu items, descriptions, prices and photographs.
- Administrative dashboard with draft, preview and publish workflow.
- Responsive preview at 390, 768 and 1440 px.
- Media library and browser-side WebP conversion for new uploads.
- SEO metadata, social sharing artwork and favicon.

## Architecture

```mermaid
flowchart LR
  V[Visitor] --> CF[Cloudflare Workers static assets]
  A[Administrator] --> CF
  CF --> UI[React SPA]
  UI -->|Anonymous REST read| DB[(PostgreSQL / published)]
  UI --> CMS[Lazy-loaded CMS]
  CMS --> Auth[Supabase Auth]
  CMS -->|Authorized edits| Draft[(Draft)]
  Draft -->|Publish RPC| DB
  CMS --> Storage[Supabase Storage]
  Git[GitHub main] -->|Build and deploy| CF
```

The public interface reads published content through a REST request. The admin interface loads on demand and uses Supabase Auth and row-level security. Drafts and published content are separate; the publish function checks administrative authorization and the expected draft timestamp. The media bucket exposes image URLs publicly while upload permissions are restricted by policy.

## Engineering decisions

| Challenge | Approach |
|---|---|
| Vertical photos were excessively cropped on desktop | Dedicated desktop composition and separate mobile/desktop campaign assets |
| Hard-coded content flashed before database content loaded | Wait for the published response and expose a retry state |
| Admin code increased the initial JavaScript bundle | Lazy-load the dashboard; use a lightweight public REST reader |
| Large uploads and image delivery | Client-side WebP conversion, responsive local variants and cache rules |
| Owner autonomy without exposing drafts | Authentication, RLS, separate draft/published records and responsive preview |

## Measured results

Lighthouse / PageSpeed Insights laboratory test, 8 December 2026, V1.1.

| Metric | Mobile | Desktop |
|---|---:|---:|
| Performance | 96 | 99 |
| Accessibility | 96 | 96 |
| Best practices | 100 | 100 |
| SEO | 66 | 66 |
| LCP | 2.6 s | 0.7 s |
| TBT | 0 ms | 0 ms |
| CLS | 0 | 0 |

![Mobile Lighthouse results](assets/pagespeed-mobile.jpg)

![Desktop Lighthouse results](assets/pagespeed-desktop.jpg)

Indexing was intentionally disabled during the demonstration phase. These are simulated test results, not production field data or V1.2 scores. Initial infrastructure cost reported during development: BRL 0, using free tiers; future costs are not guaranteed.

## Validation and project status

Database tests verified published-only reads for anonymous and simulated non-admin users, zero affected rows on unauthorized edits, and rejection of an unauthorized publish request (SQLSTATE 42501). Administrative uploads and login/logout were confirmed during manual testing. These checks are not a comprehensive security audit.

V1.2 includes additional image-delivery and accessibility improvements. Final measurements, a negative upload test, real business content, the official domain and launch indexing remain to be confirmed.

## Tools and skills demonstrated

React, JavaScript, CSS, Vite, PostgreSQL, Supabase Auth, REST, Storage, RLS, Git, GitHub, Cloudflare Workers, CI/CD, responsive UX and technical documentation.

## Repository scope

This is a portfolio case study, not the client's application source code. Publish only after the owner approves the brand and imagery for portfolio use. No passwords, secret keys, administrative identities or database exports are included. Campaigns and menu examples may be illustrative.
