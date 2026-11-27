# Local Next.js security repair

28 November 2026 HKT. Owner approved the next prioritized app's local dependency repair and compatibility verification, with no deployment. Entry: `1c9c424` on `security/gpt-typescript-pilot`. Delivery uses `security/next-16.4.5-local`, preserving that original branch and all earlier renderer/lifecycle work.

## Change and intended security behavior

Pin Next.js 16.4.3 to 16.4.5, the patch identified in the [official November security release](https://nextjs.org/blog/november-2026-security-release) and [release notes](https://github.com/vercel/next.js/releases/tag/v16.4.5). Package and lock updates remove the selected affected framework version; application code, React/React DOM 19.2.9, pdf-lib 1.17.1 and pdfjs-dist 4.10.38 remain unchanged.

The lock changes its root metadata and ten Next-family entries. npm also fills six previously absent optional Tailwind WASI child records; no existing unrelated dependency version changes. Installed Next, @next/env and Windows SWC manifests were verified as 16.4.5 after `npm ci --ignore-scripts --no-audit --no-fund`.

Fresh OSV queries returned the same seven advisories for old Next 16.4.3 and none for 16.4.5. All sixteen changed/added package identities returned no matches. This is exact-version evidence, not whole-app clearance. Source inspection found no application cache-components, Edge cookie-setting or upstream-Response forwarding paths. Ordinary image tags do not disable the framework's global image endpoint; no exploitability conclusion is inferred from source absence.

## Executed verification

Tests used a tracked-source export without `.env` files or user PDFs. Its dependency junction pointed to this checkout's installed modules; no credentials were copied. The initial attempted build used stale installed 16.4.3 despite the updated lock and failed the framework security check. Its logs are preserved. The successful build below ran only after reinstalling and checking actual package manifests.

- `npm run build -- --webpack` passed, including TypeScript and all static routes. The existing PDF.js recommendation to use its legacy build in Node remains a warning.
- Four frozen Toolkit suites through `tests/toolkit-cancellable-host.cjs lifecycle|errors|boundary|mixed`: 35 passed. `toolkit-render-cancellation.cjs`: 16 passed. `pdf-renderer-security.cjs` with the installed TypeScript compiler: 42 passed. Total: 93 existing checks, no modified test expectations or new unit tests.
- Local production server: home, merge, split and toolkit returned HTTP 200; the RSC response was 200 `text/x-component`. Bundled PDF worker bytes served over loopback matched the built asset. An ordinary SVG optimization request returned 400; this is a normal rejection check, not an advisory bypass reproduction.
- Chrome UI with synthetic PDFs: merge, selected-page extraction, range extraction, rotation plus deletion and drag reorder, Reset, invalid-file error and valid-file recovery worked. All four actual downloaded PDFs were independently parsed; page identities/order/rotation matched expectations. Browser console showed no errors or warnings.
- Desktop and mobile screenshots were inspected. Observed CSS widths were 1152 and 390 for Toolkit, and 312 for a narrower Split check; document scroll width equalled client width. Chrome's Blob download-event/media APIs were unavailable, so ordinary browser downloads were verified from their exact filenames and moved into durable evidence.

Independent read-only review confirmed the narrow lock delta, unchanged React/PDF entries, installed/source/build identities, regression receipts and downloaded-file hashes. It did not replay browser actions or represent an exploit test.

Evidence: `C:/Users/User/ai-vulnerability-manager/workspaces/pdf-next-20261128/`. Portable report/index: `docs/PDF-NEXT-REPAIR-20261128.md` and `assessments/pdf-next-repair-20261128.json` in AI Vulnerability Manager. Original failed attempts remain separate from passing results. The historical portfolio tracker is not rewritten or closed by this receipt.

The owned verification server was stopped and port 3105 released. Tool policy rejected removal of `C:/Users/User/AppData/Local/Temp/codex-pdf-next-20261128-2fq1394o` before execution, returning only `blocked by policy`. The export and its dependency junction are retained; no alternative deletion was attempted. Four generated downloads were moved to durable evidence after byte verification.

## Deployment readiness

This app's local dependency/compatibility checks have passed; the remaining portfolio need not finish before this app can be released. Deployment remains explicitly excluded from this task.

Before an authorized rollout, verify the current Vercel project/environment, actual production source and a retained rollback deployment. The last recorded production source is `c7c7189`; the candidate branch also contains later Toolkit, Dropzone, PDF operations and renderer changes. Confirm that full release scope rather than describing this branch as a production-only Next bump. Then build the exact approved commit, deploy, verify the provider's framework/build identity and repeat synthetic merge/split/toolkit smoke on the deployed URL. Local success alone does not establish deployed remediation.

Keep `vercel.json` Git deployment disabled. Do not merge the original pilot branch, enable automation, restart held shadow reviews or deploy without owner authorization. OSCP remains a separate local-only app.
