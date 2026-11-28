# Job Search Tracker

Portfolio application for tracking job applications and reviewing job leads from permitted public sources.

## Project status

**Specification review — implementation has not started.** The product requirements, proposed architecture, technology research, and implementation breakdown are in the Spec Kit-style artifacts below. Coding is intentionally deferred until the specifications and open decisions are reviewed.

## Specification artifacts

- [Initial product prompt](<initial prompt.md>)
- [Project constitution](.specify/memory/constitution.md)
- [Technology research](specs/001-job-search-tracker/research.md)
- [Feature specification](specs/001-job-search-tracker/spec.md)
- [Implementation plan](specs/001-job-search-tracker/plan.md)
- [Implementation tasks](specs/001-job-search-tracker/tasks.md)

## Proposed technology direction

React + TypeScript frontend; .NET 10 Lambda API and workers; AWS Cognito, API Gateway HTTP API, DynamoDB on-demand, private S3, EventBridge Scheduler, SQS, and Amplify Hosting. AI matching remains optional and disabled by default.

## Before implementation

Please review the feature specification and confirm the open decisions listed in `research.md` and `spec.md`, especially initial countries/job sources, registration policy, document retention/limits, AI scope, and deployment region.
