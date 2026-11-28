# Implementation Tasks: Job Search Tracker

**Status:** Planning only. These tasks are not authorization to begin coding; implementation starts after specification review and confirmation of open decisions.

## Phase 0 — Resolve decisions and contracts

- [ ] T001 Confirm initial country/region, currency, target languages, and timezone behavior.
- [ ] T002 Select the initial permitted job-source providers; verify their API access, terms, attribution, retention, rate limits, and credentials.
- [ ] T003 Confirm public self-registration versus invitation-only access for the first deployment.
- [ ] T004 Set resume size/type limit, account deletion behavior, and retention/deletion schedule.
- [ ] T005 Decide whether AI relevance analysis is deferred or included; if included, approve region, model, data sent, usage cap, and cost alert.
- [ ] T006 Confirm AWS deployment region, low/expected/high usage assumptions, and cost alert thresholds.
- [ ] T007 Confirm repository name and visibility; define GitHub organization/account ownership and default branch.
- [ ] T008 Define and review API contracts, DynamoDB access patterns, authorization matrix, and status ranking.

## Phase 1 — Project foundation and deployment

- [ ] T009 Initialize Spec Kit-compatible project structure and approved engineering conventions.
- [ ] T010 Create frontend, .NET 10 API, worker, infrastructure, and test project skeletons.
- [ ] T011 Define AWS CDK stacks, least-privilege roles, environment configuration, secret handling, and teardown path.
- [ ] T012 Provision Cognito, API Gateway HTTP API, DynamoDB, private S3, EventBridge Scheduler, SQS, DLQ, and required alarms.
- [ ] T013 Configure build/test/deploy pipeline using short-lived AWS credentials and environment protection.
- [ ] T014 Deploy the public shell and verify protected routes redirect unauthenticated visitors to sign-in.

## Phase 2 — Authentication and manual tracking (P1)

- [ ] T015 Implement Cognito sign-up/sign-in/sign-out and session-expiry UX.
- [ ] T016 Implement server-side JWT validation and subject-derived ownership checks.
- [ ] T017 Implement application create/read/update/delete with validation and clear persistence errors.
- [ ] T018 Implement progress-ranked application list, status/origin filters, and loading/empty/error states.
- [ ] T019 Implement kanban view and persisted status movement.
- [ ] T020 Implement interview create/read/update/delete, multi-type support, timezone handling, and next-interview summary.
- [ ] T021 Implement private PDF resume upload/download/removal and cover-letter text storage.
- [ ] T022 Add focused unit/integration/browser tests for manual flows and cross-user isolation.

## Phase 3 — Automated discovery (P2)

- [ ] T023 Implement user search preferences, timezone, enable/pause, source selection, and validation.
- [ ] T024 Implement provider adapter contract and the source(s) approved in T002; preserve attribution and source URL.
- [ ] T025 Implement daily dispatcher, SQS work items, bounded worker concurrency, retries, and dead-letter handling.
- [ ] T026 Implement deterministic matching, canonical deduplication, idempotent agent-lead creation, and preservation of user edits.
- [ ] T027 Implement search run history, per-source outcomes, safe errors, and a manual rate-limited run for verification.
- [ ] T028 Add tests for source errors, partial failure, duplicate schedule delivery, rate limits, and no-duplicate retry behavior.

## Phase 4 — Launch readiness

- [ ] T029 Complete optional AI only if T005 approved; retain deterministic fallback and validate output before saving.
- [ ] T030 Complete keyboard/screen-reader/responsive checks and WCAG 2.2 AA review for core flows.
- [ ] T031 Complete security checks, dependency scanning, secret/log review, and resource authorization review.
- [ ] T032 Validate low/expected/high cost estimate, billing alerts, API/upload/search throttles, log retention, and kill switch.
- [ ] T033 Verify provider terms, account deletion, file cleanup, backup/retention policy, and public privacy notice.
- [ ] T034 Run end-to-end acceptance suite in a production-like environment and document known limitations before launch.
