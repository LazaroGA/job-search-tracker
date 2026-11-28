# Technology Research: Job Search Tracker

**Status:** Research complete; proposed stack awaits specification review
**Research date:** 2026-11-28

## Recommendation

Build a responsive React + TypeScript single-page application, a .NET 10 serverless API and worker tier, and an AWS-managed serverless data plane. Deploy the static client through AWS Amplify Hosting; use Amazon Cognito for sign-in, API Gateway HTTP API and Lambda for application APIs, DynamoDB on-demand for records, and private S3 storage for PDF resumes. Use EventBridge Scheduler, SQS, and Lambda for daily job discovery. Keep AI-assisted relevance analysis optional and behind an explicit feature/configuration flag.

This keeps the portfolio UI publicly reachable while requiring sign-in to access user data. The core product remains useful if AI or a job-source provider is unavailable.

## Evidence and trade-offs

| Area | Finding | Decision |
|---|---|---|
| Spec-driven workflow | GitHub Spec Kit's documented SDD flow creates a project constitution, then a feature specification, plan, and tasks; implementation follows review. | Use `.specify/memory/constitution.md` and `specs/001-job-search-tracker/{spec,plan,tasks}.md`. Stop before implementation pending review. |
| .NET runtime | AWS Lambda documentation lists the managed `dotnet10` runtime and gives a deprecation date of 2028-11-14. | Choose .NET 10 for API and worker code; re-check supported runtime status at implementation/deployment time. |
| API | API Gateway HTTP APIs integrate with Lambda, support OIDC/OAuth 2.0 authorization, and are positioned as a lower-price option than REST APIs when their smaller feature set is sufficient. | Use HTTP API with Cognito JWT authorization; use a REST API only if an actual feature requires it. |
| Authentication | Cognito user pools provide a user directory and OIDC identity provider. AWS notes that enabling self-service sign-up permits anyone on the internet to register. | Enable registration for public portfolio/test access, but require authentication for all personal-data routes and apply abuse/cost controls. |
| Data | DynamoDB is serverless; on-demand capacity is pay-per-request and can scale down to zero throughput charges when idle. Its NoSQL model requires access patterns to be designed explicitly. | Use a small, user-partitioned data model and on-demand capacity for a low/variable-traffic launch; model list/sort queries before implementation. |
| File storage | S3 supports object storage and storage-management controls. | Keep resumes private in S3; use short-lived, authorized upload/download URLs and lifecycle rules where appropriate. |
| Scheduled discovery | EventBridge Scheduler supports recurring schedules, retries, and at-least-once delivery. | Use one daily schedule to dispatch work; make processing idempotent and tolerate duplicate delivery. |
| Frontend hosting | Amplify Hosting supports React SPA deployments through Git-based workflows and charges based on usage. | Use Amplify Hosting for the portfolio UI; compare its actual regional price with a static S3/CloudFront deployment before launch. |
| Job-source access | Adzuna documents a REST search API requiring registered app credentials. USAJOBS documents search APIs and feeds. Remotive's public API terms require attribution/link-back and restrict use in signup-collection contexts. | Use source adapters, require explicit provider/terms approval, attribute every lead, and do not scrape login-protected boards. Select initial sources and target region before coding. Remotive is not an initial source without confirming permission for this product. |
| AI | Bedrock provides managed access to foundation models; inference adds variable cost and model availability differs by region. | AI is optional, not required for matching or creation. Start with deterministic filtering; evaluate Bedrock only if it measurably improves relevance, with usage limits and user-visible review. |

## Proposed stack

- **Web:** React, TypeScript, Vite, accessible component patterns, responsive layout.
- **Identity:** Amazon Cognito User Pools; hosted or custom sign-in to be selected during implementation.
- **API:** API Gateway HTTP API + .NET 10 Lambda functions.
- **Persistence:** DynamoDB on-demand, with all item ownership keyed by the Cognito subject.
- **Files:** Private S3 bucket; short-lived presigned URLs; server-side file checks and strict size/type limits.
- **Discovery:** EventBridge Scheduler -> dispatcher Lambda -> SQS -> .NET worker Lambda; provider-specific adapters with retries, rate limits, attribution, and idempotent deduplication.
- **Optional AI:** Amazon Bedrock through a narrow relevance-analysis interface; disabled by default until region, model, privacy, and budget are approved.
- **Infrastructure and delivery:** AWS CDK in TypeScript is the proposed infrastructure-as-code choice; GitHub Actions for checks and deployment with short-lived AWS federation rather than long-lived AWS keys.
- **Validation:** .NET unit/integration tests, frontend unit/component tests, and browser-based critical-flow tests. Local AWS emulation can be evaluated if it reduces test friction; production-like tests should use isolated AWS resources.

## Cost and operational guardrails

“Pay as you go” does not guarantee a zero bill. Costs can include hosting/build minutes and transfer, API requests, Lambda duration, DynamoDB reads/writes/storage, S3 storage/requests/egress, queue requests, logs, identity features, and optional model inference. Region, traffic, retention, and current AWS pricing matter.

Before any public deployment:
- choose a region and estimate representative low/expected/high usage from current AWS pricing;
- configure AWS Budgets and billing alerts (alerts do not themselves cap spend);
- set Lambda timeouts/concurrency, SQS redrive limits, API throttles, upload limits, and log retention;
- keep AI disabled or tightly capped until its incremental value and cost are reviewed;
- document how to disable scheduled discovery and remove all resources.

## Sources

- [GitHub Spec Kit README](https://github.com/github/spec-kit) and [Spec-Driven Development walkthrough](https://github.github.io/spec-kit/quickstart.html)
- [AWS Lambda with C# and runtime lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-csharp.html)
- [API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [Amazon Cognito user pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)
- [DynamoDB introduction and on-demand capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Amazon S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
- [Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [Adzuna API overview](https://developer.adzuna.com/overview)
- [USAJOBS Developer Site](https://developer.usajobs.gov/)
- [Remotive public API terms and documentation](https://github.com/remotive-com/remote-jobs-api)
- [Amazon Bedrock overview](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)

## Decisions needed before implementation

1. Initial job-search country/region(s), currency, and expected languages.
2. Initial job sources and the credentials/terms for each; this determines coverage and whether a daily search is feasible.
3. Whether a public visitor can self-register immediately or access should initially be invitation-only.
4. Resume file size limit and retention/deletion expectations.
5. Whether AI-assisted matching is in the first release or remains deferred.
6. GitHub repository visibility and final repository name.
