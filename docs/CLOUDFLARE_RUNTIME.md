# Cloudflare runtime and publishing operations

Use [the handoff](CURRENT_HANDOFF.md) for source behavior and [launch status](LAUNCH_STATUS.md) for dated external setup/acceptance. November 20 records the production www mapping as deployed; older verification-first holds and old “current version” IDs are historical. Confirm the deployed version in Actions/provider records rather than treating a code merge as proof.

## December 4, 2026: live HTTPS redirect and indexing checks

The public site is live at https://www.lifecoachtroy.com/. On December 4, hr-host-router was updated in Cloudflare's dashboard: source version a16aacd6 adds optional forceHttps handling, and the subsequent HOST_ROUTES deployment enables it only for www.lifecoachtroy.com. Other mappings, TROY binding, compatibility date and observability were preserved. The source and hostname map in this repository match that release. This commit records the already-live change; it does not deploy the router.

HTTP www requests return permanent 308 redirects to the same HTTPS path/query, preserving request methods. Bare HTTP/HTTPS addresses keep their existing one-hop 301 redirects to HTTPS www. Six local routing tests passed. Twenty live address/page checks passed, including all five indexable pages, intentionally noindex Press, real 404 handling, robots, sitemap and sample Googlebot-user-agent requests. All five linked homepage CSS/JS assets returned 200. Provider/test hosts still work and unknown router hosts still return 404.

The contact page rendered after HTTP-to-HTTPS navigation, query preserved; public form configuration remained available and the bot widget initialized. No test inquiry was sent, so mailbox delivery/reply was not retested. DNS, email, CMS content and website application code were unchanged. Search Console inspection by the client team is still needed to diagnose Google's crawl/indexing state; a simulated user agent does not verify access from Google's servers. Google showed an outdated Namecheap homepage result and a current About result on December 4; this is not an exhaustive indexing inventory or proof of the cause.

Rollback: remove forceHttps from the www hostname mapping and deploy that variable. Prior complete router version: 0798e28d. Do not redeploy the website to change the ingress router.

## December 3, 2026: legacy publish trigger retired

Disabled only Sanity hook K4jYcpGxzZRlLMqp, Rebuild website when connected content is published, which dispatched pages.yml. Readback verified it disabled and the separate Cloudflare hook I5eWUUQiZvkpHFFy enabled. Latest available recorded Cloudflare deliveries were successful (HTTP200, November 21). The live Book page loaded December 3; no new CMS publish or publish-to-browser timing test was performed.

GitHub Pages remains available with push/manual builds, but CMS publishes no longer trigger it. The December 10 GitHub token renewal is unnecessary for this disabled integration; other uses of that exact token were not audited. No token was revoked or regenerated. Cloudflare publishing and runtime Sanity reads use separate credentials. Rollback: re-enable the legacy hook with valid GitHub authorization if needed.

## Architecture and deployment

The website Worker is `troy-anderson-website`, with SQLite-backed `ContentCache` Durable Objects. `vite.config.ts` substitutes `cloudflare/client.ts` for static Next.js CMS reads. The native vinext RSC/SSR build is packaged by `scripts/package-cloudflare.mjs`; preserve that bridge and the Durable Object export/storage configuration when upgrading tooling. Version pins live in `package.json` and the lockfile.

The separate `hr-host-router` forwards allowlisted hosts to the website through its `TROY` service binding. See [router operations](../cloudflare/hosting-router/README.md). Its dashboard deployment is separate from the website pipeline. The bare domain uses redirect.pizza, not a bare-host router mapping.

`.github/workflows/cloudflare-test.yml` builds and deploys the website Worker on matching main pushes or manual dispatch. Despite the test name, production routing uses this same Worker. `.github/workflows/pages.yml` builds the secondary static preview. Studio schema changes need a separate Studio deployment. Pages remains available; its Sanity rebuild hook was disabled December 3. Keep the independent Cloudflare publish hook enabled.

## Publishing behavior

Sanity's dedicated document webhook `I5eWUUQiZvkpHFFy` targets `/api/sanity/refresh`. Its configured filter covers Homepage, About, Book, Contact, Media page, Press page, and shared Site settings; drafts and content-release versions are excluded. The webhook filter uses supported API version `v2025-02-19`; content queries retain `2026-09-11` with `perspective=published`.

The endpoint requires the private bearer publish secret, POST JSON, the expected project/dataset, a supported type, and a published document identity. Bodies are bounded to 8 KiB. Requests carry identity only: the server fetches current published content, so duplicate or out-of-order events cannot replay old field values. Refresh failures return 503 so Sanity can retry.

Each type has a persistent successful snapshot. Its refreshes are serialized within its Durable Object. A temporary CMS error retains that snapshot and produces a structured log; a cold cache fails clearly instead of pretending placeholder content is a successful hosted read. Successful deletion returns null and uses the existing intentional empty/fallback rendering.

Application cache TTL is 20 seconds. Normal page reads synchronously check stale snapshots. Active objects also refresh on a 60-second alarm, including with no page visits; alarms stop after five minutes without use and the next page visit performs its stale check. A visible browser refreshes server content every 20 seconds and on navigation/tab restoration, without a hard reload. HTML/RSC and refresh responses have browser and CDN `no-store` headers; static assets retain their asset caching.

Shared Site settings use their own snapshot and affect all connected routes. The framework page cache is bypassed with `connection()` in runtime reads. Browser navigation/refresh must be retested whenever vinext is upgraded.


## Local commands and secrets

```sh
pnpm cloudflare:check
pnpm cloudflare:build
pnpm cloudflare:dev
pnpm cloudflare:preview --port 8787
```

Local Worker runtime requires ignored `.dev.vars` containing `SANITY_API_READ_TOKEN` and `SANITY_PUBLISH_SECRET`. Never print or commit their values. Builds without these secrets can validate packaging but cannot prove authenticated runtime page rendering. Static Next.js fallback behavior is different from the Worker's cold-cache failure behavior.

The CI secrets are `CLOUDFLARE_TROY_DEPLOY_TOKEN`, `CLOUDFLARE_SANITY_READ_TOKEN` and `SANITY_PUBLISH_SECRET`. The Pages read token remains separate. Do not put a Cloudflare management credential in Worker bindings.

`scripts/verify-cloudflare-publishing.mjs` is the existing deployed verification tool. Read its options before use; `--publish-revisions` creates published revisions and exercises notification recovery. Do not run content-mutating or secret-failure drills as routine housekeeping. `scripts/configure-sanity-webhook.mjs` changes external webhook configuration and is not a normal setup requirement.

## Recovery and verification

Review the intended prior release, credential compatibility and Durable Object exports before any rollback. Preserve content snapshots and rerun relevant page/shared-settings/refresh checks. Code rollback does not undo CMS edits. Router/domain recovery is separate and documented in [launch status](LAUNCH_STATUS.md).

Earlier tests measured publish refresh in 1.28–3.90 seconds, request recovery at 20.81 seconds and background recovery at 59.98 seconds. These are dated evidence, not a fresh service guarantee. The [archived runtime guide](archive/2026-11-20-before-housekeeping/docs/CLOUDFLARE_RUNTIME.md) preserves detailed drills, resource IDs, old versions and measured results. Never choose a rollback version merely because it appears in that history; it includes an intentionally broken secret-test version.

Contact uses no-store GET `/api/contact` configuration and browser-direct Formspree submissions; see [contact operations](CONTACT_DELIVERY.md). External plans, usage and dataset visibility must be checked before billing/access decisions; historical subscription observations are in the archive and [service plan](CLIENT_ACCOUNT_SETUP.md).
