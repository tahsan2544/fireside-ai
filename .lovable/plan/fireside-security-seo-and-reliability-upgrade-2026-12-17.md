# Fireside security, SEO, and reliability upgrade

## Goal
Deliver a balanced, evidence-led upgrade across security, search visibility, and error cleanup. Fix confirmed issues without changing Fireside's core behavior or adding unrelated features.

## Current evidence
- Fireside uses TanStack Start and Lovable Cloud, with public home, pricing, help, and reflection pages; public page metadata and a sitemap that includes published reflections are already present.
- The latest database-security and supply-chain scans are current and report no findings. The code-level deep security scan is stale (last recorded November 11, 2026), so it cannot establish the current application security posture.
- A captured preview log contains successful account and settings requests, but that is not a full app health check. No current build-errors log was available in this planning pass.
- The conversation records the December 17 live publication as requested but not yet confirmed. The recurring blank-screen report about missing Cloud browser settings therefore needs a fresh preview/live verification, not an assumed diagnosis.

## Build order
1. **Establish a fresh baseline.** Verify the current preview and published app, starting with the reported missing-Cloud-settings blank screen. Capture current build, type, browser, network, and server errors; reproduce each before changing code. Run fresh database and deep code-level security scans, the dependency advisory scan, and the SEO foundations review.
2. **Harden confirmed security issues.** Triage each current finding and verify the affected route, server function, policy, or storage operation. Review sign-in and admin authorization, owner-scoped data access, database grants and row policies, uploads and signed URLs, input validation, and sensitive information in responses or logs. Make the smallest effective fixes, preserving existing authentication and admin-only boundaries. Do not ignore or close findings without a verified correction; handle each actionable finding separately. Make Cloud policy or schema changes only when required and through the approved Cloud flow.
3. **Strengthen technical SEO.** Use current scan results to audit public-route titles and descriptions, self-canonicals, social metadata, structured data, index/noindex rules, crawlable server-rendered content, and HTTP behavior. Verify that the sitemap contains the intended public routes and only published blog posts, and check robots directives and internal links. Keep account, chat, admin, and other private pages out of search. Change only confirmed gaps; avoid unsupported claims or keyword-stuffed copy.
4. **Clean up errors and protect reliability.** Group confirmed failures by build/type, server, browser, network, and user flow; fix root causes and keep safe, understandable recovery states. Add regression coverage for the recurring Cloud-settings blank screen and for any changed business rule. Exercise sign-in, Hearth conversation loading and streaming, settings, Commons, admin-only actions, blog publishing, and sitemap generation without exposing private data.
5. **Recheck and close the loop.** Run the prescribed typecheck, project build, relevant tests, and Playwright checks. Repeat security and SEO scans; verify every fixed finding against the actual behavior before managing it as fixed. Confirm the preview and live site separately. Publishing and any Search Console sitemap resubmission happen only after the changes are approved for release; search ranking or indexing timing is not guaranteed.

## Technical details
- Keep the existing TanStack Start routes, Lovable Cloud, authenticated streaming endpoint, and established separation between user settings and admin-only functions.
- Retain the light-only appearance and existing product behavior. Do not add schema or dependencies unless a confirmed issue requires them.
- Follow the repository's existing route metadata conventions, Cloud authorization model, and error boundaries. Use the latest platform build result; run the prescribed typecheck if that result is missing or timed out, and verify visible behavior in the browser.
