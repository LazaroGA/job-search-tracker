# Implementation Plan: Job Search Tracker

**Status:** Proposed; implementation intentionally deferred until the specification is reviewed.

## Architecture

### Components
1. **Web client:** React/TypeScript SPA hosted by Amplify Hosting. Public landing/sign-in routes; all tracker routes require a valid session.
2. **Identity:** Cognito User Pool. The API validates JWT issuer, audience, expiry, and subject. Client-provided owner IDs are never authorization evidence.
3. **Application API:** API Gateway HTTP API routes protected by JWT authorization and backed by .NET 10 Lambda handlers.
4. **Persistence:** DynamoDB stores application, interview, search preference, and run metadata. Keys/access patterns enforce subject-scoped queries; status/origin list access patterns are designed before implementation.
5. **Documents:** Private S3 bucket for PDF resumes. API issues short-lived pre-signed upload/download requests only after verifying application ownership. Metadata remains in DynamoDB.
6. **Discovery pipeline:** One daily EventBridge Scheduler trigger starts a dispatcher. The dispatcher creates per-user/source work messages in SQS. .NET 10 worker Lambdas fetch permitted provider APIs, normalize/map records, match criteria, and idempotently insert leads. SQS retry and dead-letter policy handles transient/permanent failures separately.
7. **Optional relevance analysis:** A provider-neutral interface may call Amazon Bedrock after source and deterministic checks. It is disabled by default; no model is allowed to decide whether to apply or contact a recruiter.
8. **Operations:** CloudWatch metrics/logs/alarms, AWS Budgets alerts, throttling, retention policies, and a documented schedule/worker kill switch.

### Trust boundaries
- Browser -> Cognito: authentication only; no AWS credentials embedded in the SPA.
- Browser -> API: bearer token; API derives subject and performs ownership checks.
- API -> S3: private object references, short-lived presigned URLs, strict MIME/size validation and authorization.
- Worker -> external provider: outbound request to documented permitted APIs only; use secret storage for provider credentials.
- Provider data -> UI: untrusted text with safe rendering and validated URL schemes.

### Data design guidance
- Partition all user-owned data by Cognito `sub`; use server-generated application/interview IDs.
- Design DynamoDB indexes for the actual access patterns: per-user application listing ordered by status progression, per-user origin/status filtering, application/interview retrieval, enabled search preference lookup, and run history.
- Keep uploaded resume bytes out of DynamoDB. Store S3 object key and safe metadata only.
- Make lead insertion conditional/idempotent on provider identity or canonical URL. Store provider listing ID, source attribution, discovery time, and deduplication key.
- Use a distinct run/work-item state to make retries safe and expose partial provider failures.

## Technology choices

| Concern | Proposed choice | Reason / alternative |
|---|---|---|
| Frontend | React + TypeScript + Vite | Small SPA and mature ecosystem; Next.js SSR is unnecessary for authenticated tracker routes. |
| Hosting | AWS Amplify Hosting | Git-based static app deployment. Compare against S3 + CloudFront if cost or control warrants it. |
| Backend | .NET 10 Lambda | Fits the requested .NET expertise and current managed Lambda runtime; revalidate support at delivery time. |
| API | API Gateway HTTP API | Lower-price HTTP API feature set fits JSON endpoints plus JWT auth; choose REST API only for a demonstrated feature gap. |
| Identity | Cognito User Pools | Managed OIDC identity, self-service registration for test users. |
| Database | DynamoDB on-demand | Serverless, low idle operations, pay-per-request; relational alternative is Aurora Serverless if relational reporting/joins become necessary. |
| File store | S3 private bucket | Suitable object storage for PDFs, with per-object access control and lifecycle management. |
| Schedule/queue | EventBridge Scheduler + SQS | Recurring schedule and durable/retriable fan-out; avoid one schedule per user at initial scale. |
| IaC | AWS CDK (TypeScript) | Strong AWS coverage and typed constructs. CloudFormation templates are an alternative if the team prefers declarative YAML. |
| AI | Amazon Bedrock, optional | Keeps model calls in AWS; defer until region/model/privacy/cost choice is approved. Deterministic matching is mandatory fallback. |

## API outline

All tracker routes require authentication; request/response details are implementation-time contracts derived from the spec.

- `GET/POST /applications`
- `GET/PATCH/DELETE /applications/{applicationId}`
- `POST /applications/{applicationId}/resume-upload` and authorized download endpoint
- `POST/GET/PATCH/DELETE /applications/{applicationId}/interviews[/{interviewId}]`
- `GET/PUT /search-preferences`
- `POST /search-runs` (manual, rate-limited run for testing)
- `GET /search-runs`

Never expose provider secrets, S3 object keys, internal error traces, or another user's data.

## Search-provider strategy

- Implement a provider adapter interface only after agreeing on initial countries and sources.
- Prefer official APIs/feeds with explicit permission for this use; preserve required attribution and original listing links.
- Store provider credentials in AWS Secrets Manager or another approved secrets facility, never in the browser or repository.
- Set per-provider timeouts, rate limits, retry policy, and a source-specific circuit breaker.
- Do not include a provider until its terms are checked for authenticated display, data retention, and deduplication behavior. Remotive's published API terms require link-back/attribution and exclude some signup-collection use cases; seek permission or leave it out.
- Recheck source terms and runtime/model availability before implementation because provider policies and AWS offerings change.

## Delivery sequence

1. Resolve geography, first job sources, registration policy, document limits/retention, AI decision, AWS region, and repository visibility.
2. Define DynamoDB access patterns, API contracts, authorization matrix, and source-provider compliance notes.
3. Create infrastructure and deploy a minimal authenticated shell to a non-production environment.
4. Implement manual application and interview workflows, list/kanban, and private resume handling.
5. Add search preferences, provider adapters, scheduled queue pipeline, deduplication, and run history.
6. Add optional relevance AI only after a cost/privacy decision and comparative evaluation.
7. Run security, accessibility, integration, and cost validation before public launch.

## Verification strategy

- Unit tests: validation, status ranking, URL normalization, source mapping, deterministic matching, and duplicate handling.
- API/integration tests: JWT authorization, ownership isolation, DynamoDB access patterns, file upload/download permissions, and persistence-failure responses.
- Worker tests: provider partial failure, throttling, retries, duplicate delivery, dead-letter behavior, and idempotent creation.
- Browser tests: sign-up/sign-in, manual entry, editing, status movement, list/kanban parity, resume lifecycle, interview history, and agent-lead review.
- Security checks: cross-user IDOR tests for every resource, unsafe URL/content handling, auth/session behavior, least-privilege IAM, and secret/log scanning.
- Release checks: supported runtime, provider terms/keys, estimated cost ranges, budgets/alarms, cleanup procedure, and a disabled-by-default/kill-switch test for scheduled search.
