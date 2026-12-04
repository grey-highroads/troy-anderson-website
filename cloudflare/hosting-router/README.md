# Hosting ingress Worker

This separate Worker receives traffic entering the hr-host.com SaaS zone and forwards only explicitly approved hostnames to the existing Troy Worker through a service binding. It does not rebuild, redeploy or change the website. Unconfigured hosts fail closed with 404; missing configuration/bindings fail closed with 503.

## December 4, 2026: live HTTPS redirect and indexing checks

The public site is live at https://www.lifecoachtroy.com/. On December 4, hr-host-router was updated in Cloudflare's dashboard: source version a16aacd6 adds optional forceHttps handling, and the subsequent HOST_ROUTES deployment enables it only for www.lifecoachtroy.com. Other mappings, TROY binding, compatibility date and observability were preserved. The source and hostname map in this repository match that release. This commit records the already-live change; it does not deploy the router.

HTTP www requests return permanent 308 redirects to the same HTTPS path/query, preserving request methods. Bare HTTP/HTTPS addresses keep their existing one-hop 301 redirects to HTTPS www. Six local routing tests passed. Twenty live address/page checks passed, including all five indexable pages, intentionally noindex Press, real 404 handling, robots, sitemap and sample Googlebot-user-agent requests. All five linked homepage CSS/JS assets returned 200. Provider/test hosts still work and unknown router hosts still return 404.

The contact page rendered after HTTP-to-HTTPS navigation, query preserved; public form configuration remained available and the bot widget initialized. No test inquiry was sent, so mailbox delivery/reply was not retested. DNS, email, CMS content and website application code were unchanged. Search Console inspection by the client team is still needed to diagnose Google's crawl/indexing state; a simulated user agent does not verify access from Google's servers. Google showed an outdated Namecheap homepage result and a current About result on December 4; this is not an exhaustive indexing inventory or proof of the cause.

Rollback: remove forceHttps from the www hostname mapping and deploy that variable. Prior complete router version: 0798e28d. Do not redeploy the website to change the ingress router.

## December 3, 2026: legacy publish trigger retired

Disabled only Sanity hook K4jYcpGxzZRlLMqp, Rebuild website when connected content is published, which dispatched pages.yml. Readback verified it disabled and the separate Cloudflare hook I5eWUUQiZvkpHFFy enabled. Latest available recorded Cloudflare deliveries were successful (HTTP200, November 21). The live Book page loaded December 3; no new CMS publish or publish-to-browser timing test was performed.

GitHub Pages remains available with push/manual builds, but CMS publishes no longer trigger it. The December 10 GitHub token renewal is unnecessary for this disabled integration; other uses of that exact token were not audited. No token was revoked or regenerated. Cloudflare publishing and runtime Sanity reads use separate credentials. Rollback: re-enable the legacy hook with valid GitHub authorization if needed.

Initial setup was deployed through the signed-in Cloudflare dashboard November 19, 2026:

| Setting | Value |
| --- | --- |
| Worker | hr-host-router |
| Account | 4fe56b3b11951a260d67361df9b864a0 |
| Compatibility date | 2026-11-19 |
| Source | worker.mjs, pasted into the dashboard worker.js module |
| Service binding | TROY to troy-anderson-website, production, default entrypoint |
| Text variable | HOST_ROUTES, serialized contents of host-routes.json |
| Logs | Enabled, invocation logs enabled |
| Traces | Enabled, 1% sampling |
| Zone route | */* in hr-host.com only, to hr-host-router |

The more-specific sites.hr-host.com/* route still points directly to troy-anderson-website. Preserve it: it predates the router and keeps the provider endpoint unchanged. The SaaS fallback origin remains sites.hr-host.com.

Actual www.lifecoachtroy.com is registered in SaaS. On November 20 Grey clarified there is no existing website and approved adding all four DNS records together. The www mapping is **deployed** and `host-routes.json` matches live HOST_ROUTES; the pending file was removed. Existing provider/test mappings and TROY binding are preserved. Earlier verification-first deployment hold is superseded by this explicit follow-up. December 4 public checks confirmed working client HTTPS and redirects; see the current verification record above. See [launch status](../../docs/LAUNCH_STATUS.md).

The current plan uses Cloudflare SaaS for www and redirect.pizza for managed bare-address HTTPS forwarding. The bare address needs no router mapping or SaaS registration. Preserve existing test/provider mappings and the TROY service binding. ALIAS testing is off the plan. The existing root-test mapping proves the router's redirect behavior; the separately tested forwarding service handles the actual bare address. See [hosting preparation](../../docs/HR_HOST_PREPARATION.md) and [Matthew's complete DNS sheet](../../docs/MATTHEW_DNS_RECORDS.md).

The router preserves the original Request and streams the backend Response. It does not buffer videos or submit inquiry messages. X-Forwarded-Host and similar visitor-controlled headers cannot override URL-hostname matching. Redirects replace the hostname on the parsed URL and clear any port, preserving path and query without treating a // pathname as an external destination.

Run the routing tests with:

```sh
node --test cloudflare/hosting-router/worker.test.mjs
```

This folder is independent of the existing website's cloudflare.config.ts and deployment workflow. Do not run the website deploy command to publish this router. Current CLI authentication is unavailable; dashboard deployment was used without adding credentials or modifying repository deployment permissions. A future CLI/CI setup needs an explicitly separate configuration preserving the bindings, host variable and observability above.

See docs/HR_HOST_PREPARATION.md for live evidence, DNS resources, the certificate test, limitations and rollback. The source/configuration/tests, hosting operations notes and shareable evidence under docs/hosting-evidence/2026-11-19 are published together in a separate hosting-only commit. This publication does not deploy the router or rebuild the website. Browser screenshots remain local.
