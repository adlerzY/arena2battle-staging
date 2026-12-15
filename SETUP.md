# Staging setup checklist

## 1. Application code and Git workflow

The existing `adlerzY/arena2battle-staging` repository is currently a setup/documentation repository. The live Next.js code is in `adlerzY/Skon-preview`. You must either deploy Vercel directly from the `staging` branch of `Skon-preview`, or deliberately synchronize the reviewed application code into a dedicated staging source repository. Do not copy production `.env` files. A separate staging code repository is not required if the branch-based workflow meets your needs.

Recommended: keep `main` for the production release process and `staging` for staging on the application repository. Feature branches should merge into staging after CI, then be promoted to production through reviewed pull requests.

## 2. Create and protect the Vercel project

Vercel dashboard > Add New > Project > Import Git Repository > `adlerzY/Skon-preview` (NOT this setup-only repository). Name the new Vercel project `arena2battle-staging`, set Framework to Next.js, Root Directory to the folder containing `package.json` (repository root unless the code is moved), and use the repository's existing install/build settings.

If you use `main` as the Vercel Production Branch of this **staging-only Vercel project**, it is important to understand that main pushes will deploy to that Vercel project. Prefer configuring the Production Branch to `staging` for this project where supported, while keeping production site deployments separate; or use a preview deployment for `staging`.

Enable Deployment Protection / Vercel Authentication for the staging deployment and verify an unauthenticated browser cannot access it. Set `noindex` responses, but do not rely on `noindex` for privacy.

## 3. Environment variables

Vercel > Project > Settings > Environment Variables. Read the actual application configuration to identify each required key. Configure Preview values scoped to the `staging` Git branch, or Staging custom-environment values. Prefer unique credentials even where the same secret name is used in production. Do not paste secrets into GitHub or commit `.env.local`.

Important categories: WordPress GraphQL endpoint; WordPress API/session credentials; checkout/payment configuration; revalidation/webhook secret; Redis/rate limiting connection; public site/base URL and canonical URLs. The names must exactly match what is read by the application source. `NEXT_PUBLIC_*` values are exposed in browser JavaScript: never put credentials under that prefix.

## 4. Backend sandbox

Before enabling checkout, provision a **separate** WordPress/WooCommerce staging instance with its own database, order tables, inventory, CD-key pool, payment gateway test credentials, outgoing email controls and webhook endpoints. Confirm staging traffic cannot mutate production orders or inventory; do not rely on a boolean sandbox flag or test payment credentials alone.

Disable or redirect real customer notifications in staging, protect admin/API access, avoid indexing, and never import real production CD keys or identifiable customer data. Implement explicit idempotency/replay tests for gateway webhooks, refunds, and fulfillment. Keep production and staging cache/revalidation secret values distinct.

## 5. Continuous integration

In the **application** repository, add a GitHub Actions workflow to run the package manager's install, `npm run lint`, `npx tsc --noEmit` and `npm run build` (with staging-safe, non-secret build dependencies). If a build needs private infrastructure, restrict secret-bearing jobs to trusted branches and environments, or stub external calls for build validation. Pin reviewed action versions to immutable SHAs.

When CI passes reliably, enable Branch Protection / Ruleset on the application repo's `main`: required pull request, required CI status check, block force pushes/deletion and optionally require reviews. Add appropriate controls to `staging` as well. Check your GitHub plan for available ruleset enforcement on public/private repositories.

## 6. Pre-release smoke checks

- Deployments and access protection: authenticated preview works; anonymous requests denied.
- Product archives, product detail, search, region filter and the `region-shop` product attribute behavior.
- Region-specific price consistency across cards, product, cart, checkout and final order totals.
- Staging-only order creation, sandbox payment success/failure, gateway callback signature verification, repeated webhooks, cancellations and refunds.
- Inventory and manual/automatic CD-key fulfillment remain isolated from production.
- Cache invalidation for price/stock, home/archive updates and sitemap behavior.
- Ensure no outgoing real customer emails, no real payments, no accidentally exposed secrets or public staging indexing.

Only consider deploying to production after all blocking checks are green. For the existing self-hosted production, a Vercel staging deployment is not the same artifact as the PM2-hosted production build; review differences before a release.
