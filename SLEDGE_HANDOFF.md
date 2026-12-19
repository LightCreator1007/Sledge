# Sledge handoff — 19 December 2026

## Resume here

The user wants a publicly accessible demo including public matchmaking and blockchain settlement. Work paused at initial investigation. Neither feature was enabled or tested live. Read AGENTS.md and check upstream main, open PRs and issue #2 before starting. Use the signed-in AWS CloudShell in us-east-1 per user preference. Verify the account before changes.

## What is saved

This branch snapshots existing uncommitted #143 web work from feature/143-safe-withdrawal at base e695159. It belongs to ongoing withdrawal and recovery work. The original checkout is untouched. Compare it with the active branch before applying anything. Do not merge duplicate work. The first commit contains only the web snapshot. This checkpoint has only had whitespace and file checks. Check scripts/release-build.mjs for Recovery.tsx and signal.svg before building. Reconcile #181, #174 and #183 with current upstream, including the reported mobile contrast failure. Do not assume they have merged.

## Last verified live release

- [Staging](https://lovely-sorbet-c401ed.netlify.app/) uses Netlify with AWS Cognito, API Gateway, Lambda and DynamoDB. Staging stack and table are sledge-staging. CloudFront creation was blocked by account verification.
- #176 merged as a8427fe. The last verified frontend and API builds came from PR head a258b7b. Later main changes have not been verified live. AWS scheduling fix #160 was applied with EnableMaintenance=true. The repair worker runs every minute.
- The API was deployed by revision-guarded code update only. The maintenance function and stack package reference still use the previous bundle. Preserve the API fix in the next reviewed SAM rollout. Do not execute older pending change sets. The account had 10 Lambda concurrency and the staging template omitted reserved concurrency. Review the live template before updating.
- Ten sign-ins passed. Five temporary users completed private create, wrong-inbox rejection, join, readiness, draw, exit, stale purchase rejection, automatic repair, simulated fulfilment, closure and logout. Zero logged 5xx in 501 API invocations and four successful maintenance invocations. Rehearsal users deleted. Five demo accounts retained. Never publish credentials. Original 503s correlated with transaction conflicts. Exact prior login failure remained unconfirmed.
- #176 passed eight CI checks, root checks, integration, E2E, local and hosted browser rehearsal. Those results do not cover the #143 snapshot.

## Next work

1. Cognito is admin-create-only. Review #119 and moderation, privacy, rate limiting and abuse controls before exposing sign-up. Inspect Discover, createPublicPreviewController, services/api/rooms/postcards.ts, transport.ts and lambda.ts. Public pilot was local only. Test separate identities, consent, blocking, reporting, appeals and recovery. Keep synthetic identities out of release assets.
2. Read #120, services/publisher/README.md and packages/verification/README.md. Distinguish Devnet Memo receipt publication from local registry and real payments. Use Solana tools, verify network and publisher authority, protect keys, and test finalization, retries, recovery and independent verification. No live settlement is claimed.
3. Rerun clean release checks, multi-user hosted desktop and phone journeys, negative authorization tests, log review and rollback checks. Record evidence in #2 and #119. Preserve private demo access throughout.

