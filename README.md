<h1 align="center">Shivam Panchal</h1>
<p align="center">Senior Integrations Engineer · .NET &amp; Azure · composable commerce</p>

<p align="center">
  <a href="https://www.linkedin.com/in/cvam29/">LinkedIn</a> ·
  <a href="https://cvam29.github.io">Portfolio</a> ·
  <a href="mailto:cvam.jnv@gmail.com">Email</a>
</p>

---

I build and run the backend of a production headless commerce platform: a .NET 10 isolated-worker Azure Functions estate behind API Management, fronted by a Next.js storefront, with commercetools as the system of record.

Most of my day is the unglamorous part of e-commerce: payments that must settle exactly once, carts that race, search indexes that drift, and an Azure bill that wants trimming. I like it that way.

## What I work on

- **Checkout and payments.** Adyen webhooks, split-tender with loyalty points, refunds that survive partial failure, 3DS edge cases on mobile.
- **commercetools integrations.** Carts, orders, discounts, custom types, Merchant Center custom apps. Update actions and 409 handling, never read-modify-replace.
- **Azure platform work.** Functions on .NET 10 isolated, APIM, Service Bus, Key Vault via managed identity, Terraform for all of it. Migrated the estate off in-process .NET and retired two legacy environments.
- **Search and content.** Algolia indexing pipelines, Contentstack GraphQL, product feeds for Google Merchant Center.
- **Auth.** DPoP-bound tokens (RS256 proofs, AES-GCM refresh tokens, JWKS rotation) replacing a legacy session model.
- **Production debugging.** App Insights and KQL, APIM traces, Cloudflare WAF rules. Finding the real cause before touching code.

## Selected repositories

| Repo | What it is |
|---|---|
| [MACH](https://github.com/cvam29/MACH) | Portfolio-grade MACH reference: microservices, API-first, cloud-native, headless |
| [Commerectools-Adyen-Refund-App](https://github.com/cvam29/Commerectools-Adyen-Refund-App) | Failure-resilient refund platform for commercetools orders paid via Adyen |
| [DPoP](https://github.com/cvam29/DPoP) · [DPoP-POC](https://github.com/cvam29/DPoP-POC) | Demonstrating Proof-of-Possession token binding, server (C#) and client (TypeScript) |
| [FeatureFlags.Sample](https://github.com/cvam29/FeatureFlags.Sample) | Azure Functions with Microsoft Feature Management |
| [ResponseCompressionPOC](https://github.com/cvam29/ResponseCompressionPOC) | Response compression for in-process Azure Functions |
| [biodata-builder](https://github.com/cvam29/biodata-builder) | Privacy-first React app, runs entirely in the browser |

## Stack

**Core:** C# · .NET 10 · Azure Functions · ASP.NET Core · xUnit
**Commerce:** commercetools · Adyen · Algolia · Contentstack · NetSuite integrations
**Cloud:** Azure (APIM, Service Bus, Key Vault, App Insights, SQL) · Terraform · Cloudflare
**Also:** TypeScript · Next.js · React · GraphQL · Python · Playwright

## How I work

- Smallest correct diff. If the change feels large, the plan is wrong.
- Failing test first, then the fix.
- Timeouts, cancellation, retries with jitter on every outbound call.
- Correlation ids on logs, no PII in them.
- Evidence before claims. "Should work" is not done.
