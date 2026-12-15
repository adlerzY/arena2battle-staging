# Arena2Battle Staging

This repository is a **staging environment configuration workspace** for Arena2Battle, not the application source. The Next.js storefront currently lives in [`adlerzY/Skon-preview`](https://github.com/adlerzY/Skon-preview), and the backend WordPress/WooCommerce plugin lives in [`adlerzY/btl-engine`](https://github.com/adlerzY/btl-engine).

## Important

- Do **not** deploy this repository as a replacement for the Next.js storefront. A Vercel deployment needs the actual application source, not this setup repository.
- Never put real payment credentials, customer data, CD keys, database dumps, access tokens, or production `.env` files in this repository.
- **Do not enable test checkout against the production WooCommerce database.** A payment gateway test mode alone does not isolate orders, stock, fulfillment, email, webhooks, or CD keys.
- Use a separate staging WordPress/WooCommerce database, inventory and API credentials before enabling checkout.
- Keep production release/deployment separate from staging.

## Deployment plan

1. Configure a separate, access-protected Vercel project for staging. Link it to the real Next.js application repository (`adlerzY/Skon-preview`) and deploy a dedicated `staging` branch or a dedicated staging source repository containing that application code.
2. In Vercel, use Preview branch-specific environment variables for `staging` or a custom Staging environment, without copying production secrets.
3. Set up staging-specific WordPress/WooCommerce, test payments, storage, cache and revalidation credentials.
4. Check build/lint, public pages, region-based prices (`region-shop`), cart, checkout, inventory, fulfillment, webhooks and cache invalidation before any promotion.
5. Protect `main` and enable required CI checks after the workflow is passing.

## Environments

| Concern | Production | Staging |
| --- | --- | --- |
| Next.js app | Production deployment | Protected Vercel deployment |
| WordPress/WooCommerce | Real backend | Isolated staging backend |
| Payments | Live gateway | Test/sandbox gateway |
| Orders, stock, CD keys | Real | Test-only and isolated |
| Redis/rate limiting | Production namespace | Separate database/namespace and credentials |
| Webhooks/revalidation | Production secrets/endpoints | Separate secrets/endpoints |
| Search indexing | Enabled as intended | `noindex` plus access protection |

## Next steps

See [SETUP.md](SETUP.md) for a manual setup checklist. The configuration is **not deployed** until Vercel is linked to the application source and all required staging environment variables and backend isolation are configured.
