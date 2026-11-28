# AI Handoff

Updated 28 November 2026 HKT. Branch security/next-16.4.5-local. Production source 47d7fe9; subsequent documentation commit contains this handoff. Owner authorized repair, verification and deployment after checks pass.

Split replacement state, cancellation, generation guards and standalone errors are repaired. Local native-install default Turbopack/types build and all 93 existing regressions passed. Local and production Edge browser each passed 13 checks, including first/replacement 201-page errors, invalid/rapid replacements, valid recovery, matching extracted bytes, merge/rotation and mobile bounds. Five actual downloads per run were parsed; screenshots inspected. Independent source review found no new blocker.

Production dpl_FQWujWrMk2VwqML82xRw3997xgDd is READY on both PDF Toolkit aliases. Cloud Next 16.4.5 Turbopack build passed; nine uploaded source files match the release. Explicit gitCommitSha and source bytes are authoritative; the export inherited unrelated enclosing Git ref/message metadata. Future exports must avoid this. Report docs/DEPLOYMENT-20261128.md; central evidence/index use pdf-split-release-20261128.

Rollback artifact dpl_7ZcwAtVkHbphXrLhZReqpcaWYAjV (c7c7189, Next 16.4.3) was retained/current before promotion; no rollback performed. Keep Git deployment disabled and pilot 1c9c424 unchanged. Existing same-document selection/result-label behavior is outside this fix; Chromium/Edge verification does not prove Safari/native-phone compatibility. Build warnings remain recorded.

Local server stopped, port 3107 released; source exports/dependencies retained. Prior Temp untouched. No user PDFs, secret changes, shadow calls or tracker closures. OSCP remains local-only. Next: continue the next prioritized app locally; recheck target/rollback before any later deployment.
