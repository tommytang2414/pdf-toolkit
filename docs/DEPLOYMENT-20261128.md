# PDF Toolkit production release

28 November 2026 HKT. Owner explicitly authorized Split repair, Turbopack/compatibility verification and deployment after successful checks. Completed production release source: `47d7fe9e95332611c69583c500276d4513f9c531`, branch `security/next-16.4.5-local`.

## Result

Production deployment `dpl_FQWujWrMk2VwqML82xRw3997xgDd` is READY. Both `https://pdf-toolkit-hazel.vercel.app` and `https://pdf-toolkit-tommytangcc-3823s-projects.vercel.app` resolve through provider lookup to it. Home, Merge, Split and Toolkit return 200.

Split clears prior document, thumbnails, selected pages, range, errors and download on selection start, including rejected replacements. It cancels obsolete rendering and awaits worker cleanup. Only the current successful render publishes matching document bytes and thumbnails; generation guards reject old render/extraction completion. Errors render outside the thumbnail grid. This resolves the prior synthetic A-thumbnail/B-output failure.

This release also includes the previously reviewed Toolkit lifecycle/rotation, Dropzone and renderer repairs, Next 16.4.5, two build-dependency updates and optional lock completions. Full historical scope is in `PREDEPLOY-20261128.md`; its BLOCKED judgment is superseded by this repair and verification.

## Verification performed

- Independent tracked-source export with native npm install, excluding environment files/user PDFs: default `npm run build` passed Next 16.4.5 Turbopack, TypeScript and route generation. The earlier dependency-junction export failed root resolution; no build configuration change was required.
- All 93 existing regression assertions passed. Independent source review found no new replacement-flow blocker.
- Local and production Edge browser runs each passed 13 checks: first 201-page rejection, A-to-201-page replacement clearing thumbnails/output/actions, valid-file recovery, malformed replacement, rapid file selection, selected/range extraction identity, Merge, Toolkit rotation, mobile bounds and no page errors.
- Each browser run downloaded five actual PDFs; real pdf-lib parsing confirmed page identities/order/angles. Desktop 1280px and mobile 390px screenshots were inspected.
- Staged production cloud build passed with default Turbopack and Next 16.4.5. Nine provider source files match the exact release bytes, including Split, package/lock, renderer, Toolkit, Dropzone, operations and configs. Only then was the deployment promoted and production browser verification performed.

Existing PDF.js legacy-build recommendation and Vercel npm cache-dir warning remain non-fatal build warnings. Same-document selection changes can still leave the previous extraction link/banner; this existing behavior is outside the file-replacement correction. Browser coverage is Chromium/Edge, not Safari or native phone QA. No whole-portfolio finding closure is claimed.

The CLI inherited enclosing AI Vulnerability Manager Git ref/message metadata for the export directory. Those fields are not release provenance; explicit gitCommitSha and retrieved source-byte comparison establish the application identity. No Scanner source was included.

## Recovery and evidence

Immediate prior production remains `dpl_7ZcwAtVkHbphXrLhZReqpcaWYAjV`, source `c7c7189` (Next 16.4.3). It was READY/current immediately before promotion. Rollback would restore old dependencies and functionality; it was not executed. Recheck artifact eligibility before any recovery action.

Evidence: `C:/Users/User/ai-vulnerability-manager/workspaces/pdf-split-release-20261128`; portable index: central `assessments/pdf-split-release-20261128.json`. Local QA server stopped and port 3107 has no listener. Source exports/dependencies are retained as release evidence; older task Temp remains untouched. Git deployment suppression, original pilot branch, OSCP local-only scope, Scanner records and held experiment remain unchanged.
