# Tallaby

**A multi-tenant store builder: merchants launch and run an online store without code.** I founded it, and I design, build and operate it.

**Live:** [tallaby.com](https://www.tallaby.com/en) · **Docs:** [docs.tallaby.com](https://docs.tallaby.com)

> This repository is an overview of the product and its architecture.

## Architecture

One TypeScript monorepo (pnpm + Turborepo) with shared packages for the database, UI, emails and store sections.

| App | Purpose | Stack |
| --- | --- | --- |
| Storefronts | Every merchant's store, on a subdomain or custom domain | Next.js, next-intl |
| Dashboard | Products, inventory, orders, analytics and the store editor | Next.js, TanStack Query, Drizzle ORM |
| Admin | Platform management | Next.js, Drizzle ORM |
| Marketing | Public website | Next.js, next-intl |
| Backend | API service | Hono, Zod |

**Data:** PostgreSQL on Supabase, with Drizzle ORM.

**Infrastructure:** Docker, GitHub Actions, Hetzner, Cloudflare.

## Problems I solved

**Multi-tenancy:** dynamic subdomain routing, custom domains and automated SSL for each store.

**No-code editing:** a storefront builder with themes, reusable sections and AI-powered customization.

**Commerce:** product, inventory, order and checkout workflows, payment integrations and transactional emails.

## Contact

[Omar Mohamed Abdelhamid](https://www.omar-mohamed.dev/) · [LinkedIn](https://www.linkedin.com/in/omar-m-abdelhamid-b78151195/) · I'm happy to walk through the code in an interview.
