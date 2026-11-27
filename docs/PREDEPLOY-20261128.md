# PDF Toolkit predeployment review

28 November 2026 HKT. **NOT READY FOR DEPLOYMENT.** Target, retained rollback artifact and full release scope are verified, but a reproducible Split correctness blocker and a build-method verification gap remain. No deployment, promotion, rollback, application-source repair, environment change or shadow experiment was performed.

## Candidate and target

Reviewed application candidate: `1aa05072218edf7a8fcf28364e6f52802ed8d7f0`, branch `security/next-16.4.5-local`. Later documentation-only commits do not change this application identity. Original pilot branch remains `1c9c424`.

| Item | Verified value |
| --- | --- |
| Account / scope | `tommytangcc-3823` / `tommytangcc-3823s-projects` |
| Project / ID | `pdf-toolkit` / `prj_vrL19cogpNL5DH3ItLaN0ukDG8WI` |
| Team | `team_oKVmSVgvUSKBV3YjDhdpqGOm` |
| Environment / URL | Production / <https://pdf-toolkit-hazel.vercel.app> |
| Other production alias | <https://pdf-toolkit-tommytangcc-3823s-projects.vercel.app> |
| Framework / Node / root | Next.js / 24.x / repository root |
| Build / install / output overrides | Unset; framework/package-manager defaults |
| Git deployment | `vercel.json` retains `git.deploymentEnabled=false` |

Local `.vercel/project.json`, CLI inspection and provider project/deployment IDs agree. Production is READY at `dpl_7ZcwAtVkHbphXrLhZReqpcaWYAjV`, source metadata `c7c7189800a2372aa378f4ae658c8da272aafa3d`. Nine retrieved files match that commit byte for byte: package/lock, Next/Vercel configs, Split/Toolkit, Dropzone, PDF operations and renderer. Manifest and lock pin Next 16.4.3.

GETs returned 200 for `/`, `/merge`, `/split` and `/toolkit` on the public alias. The immutable URL redirects unauthenticated visitors to Vercel login; its final login-page 200 is **not** application-health evidence. Provider metadata binds the public alias to the retained deployment. No production PDF interaction or protection bypass was attempted.

## Rollback prepared, not exercised

Intended immediate rollback after the next authorized release:

- Artifact: `dpl_7ZcwAtVkHbphXrLhZReqpcaWYAjV`.
- Source: `c7c7189800a2372aa378f4ae658c8da272aafa3d`.
- Immutable URL: <https://pdf-toolkit-f7fk6dfly-tommytangcc-3823s-projects.vercel.app>.

This artifact is retained and READY. `rollback status` reports no rollback in progress; `lastAliasRequest` is null when queried with `rollbackInfo=true`. The deployment records Hobby plan. Vercel documents that Hobby rollback is limited to the immediately previous production deployment, restoring its earlier build/configuration. Recheck the production pointer, retention and eligibility immediately before release or rollback. [Vercel Instant Rollback](https://vercel.com/docs/instant-rollback)

These incident-response commands are recorded only, **not executed**:

```powershell
vercel rollback dpl_7ZcwAtVkHbphXrLhZReqpcaWYAjV --scope tommytangcc-3823s-projects
vercel rollback status pdf-toolkit --scope tommytangcc-3823s-projects
```

After an authorized rollback, inspect status and both aliases. It restores Next 16.4.3 and removes pending functional repairs: service recovery, not security remediation. No database/schema migration is introduced. Older May artifacts are retained but are not the selected recovery target.

## Complete shipping scope

`c7c7189..1aa0507`: 20 commits, 19 changed files; four runtime source files plus dependencies, regression harnesses and documentation.

| Area | Included behavior |
| --- | --- |
| Dependencies | Next family 16.4.3 to 16.4.5; earlier `baseline-browser-mapping` 2.10.33 to 2.11.35 and `source-map-js` 1.2.1 to 1.2.2; six optional Tailwind WASI lock records |
| Toolkit lifecycle | Cancel obsolete rendering on replacement/Reset/unmount; reject stale async results; invalidate old download output after edits |
| PDF operations | Correct rotation after deletion/reordering; preserve existing PDF rotation when applying relative adjustments |
| Shared Dropzone | Report ignored non-PDF selections and parsing errors; discard stale parsing completion |
| Replacement selection | Toolkit clears previous edits/output at selection start, including replacements later rejected as invalid or too large |
| Shared renderer | Cleanup resources; maximum 200 pages, four concurrent renders, 512px thumbnails and 16,777,216 cumulative data-URL characters; affects Split and Toolkit |

React/DOM and PDF library versions are unchanged. No new env variables, auth logic, upload API or database/schema changes appear in the diff. Next/Vercel configs are unchanged. PDF handling remains client-side implementation; this review is not network-isolation proof.

## Blocker and verification gap

**P1 — Split can retain A thumbnails while extracting B bytes.** `app/split/page.tsx:35` assigns replacement `pdfFile` before rendering without clearing old `pages`. The renderer rejects a valid 201-page PDF at `lib/pdf-renderer.ts:175`. After failure, selecting an old thumbnail extracts from the new document at `app/split/page.tsx:105`. First oversized selection also leaves `pages=[]`, while its error is nested in the nonempty-pages JSX block at lines 142/194.

An adapter executed exact committed Split handlers, renderer and operations with synthetic PDFs and real `pdf-lib`. A supplied widths `[101,102]`; replacing it with 201-page B retained those thumbnail widths, but selecting index 0 produced PDF bytes with width `201`, from B. React state/hooks, PDF.js loading/painting and canvas used adapters. This is not browser E2E or a browser download; raw result field `downloaded_page_widths` means adapter-captured extraction bytes. Hidden first-load error visibility is source-inspected.

**Build-method gap.** Existing evidence passed `npm run build -- --webpack`; candidate package script and Vercel defaults execute `next build`, and current production metadata reports Turbopack. Webpack success does not verify the configured release path. No new cloud build or provider change occurred. After correcting Split, verify the exact final candidate with the intended production build command; any release-configuration change must be explicit.

All 49 prior local-repair artifact hashes were rechecked, preserving webpack/types success, 93 assertions and four parsed browser downloads. Those checks did not cover Split replacement failure. The initial failed stale-install build and PDF.js warning remain preserved. Earlier local success does not clear these release gates.

## Next action and evidence

Correct Split replacement/error state locally, verify first/replacement oversized-file paths and matching extracted-document identity, then validate the intended build method on the final commit. Refresh scope and target/rollback checks before the owner's deployment decision. Other apps do not need to finish first. This review authorizes no deployment and closes no vulnerability records.

Durable sanitized evidence: `C:/Users/User/ai-vulnerability-manager/workspaces/pdf-predeploy-20261128`. Portable index: `C:/Users/User/ai-vulnerability-manager/assessments/pdf-predeploy-20261128.json`. Provider source retrieval uses documented [file-list](https://vercel.com/docs/rest-api/deployments/list-deployment-files) and [file-content](https://vercel.com/docs/rest-api/deployments/get-deployment-file-contents) GET endpoints.
