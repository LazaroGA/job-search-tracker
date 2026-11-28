# Project Constitution

## Mission
Build a portfolio-quality, authenticated job-search tracker that makes it easy for a person to manage applications and discover relevant public job openings without applying on their behalf.

## Principles
1. **User control and privacy.** Users own their records and uploaded documents. Every read and write is scoped to the authenticated user; documents are private by default.
2. **Useful before clever.** Manual tracking and the application dashboards are the core product. Automated discovery is an opt-in assistant, not a substitute for user review.
3. **Respect source providers.** Discover listings only through documented, permitted interfaces. Respect provider terms, attribution, rate limits, and removal requests; do not bypass authentication, access controls, or anti-bot measures.
4. **Serverless and cost-aware.** Prefer managed, pay-per-use services and simple operations. Make cost drivers visible, set budgets/alerts, and never promise that a deployment is free.
5. **Explicit, reliable state.** Use defined application and interview states, preserve source and origin, make retries safe, and show actionable errors instead of silently losing work.
6. **Accessible and testable.** Provide responsive, keyboard-accessible workflows and automated tests for authorization boundaries, business rules, and critical user journeys.

## Engineering constraints
- Use supported .NET LTS and AWS Lambda runtimes; keep runtime support and dependency versions documented.
- Never store secrets, resume files, or cover letters in source control or public object storage.
- Do not log authentication tokens, full resumes, cover-letter content, or other unnecessary personal data.
- Every deployment must have environment-specific configuration, least-privilege IAM, and a documented teardown/cost review.
- Feature specifications and acceptance criteria are reviewed before implementation begins.

## Decision rule
When a requirement conflicts with these principles, preserve user privacy, provider terms, and data correctness; document the trade-off and ask for approval when it changes user-visible scope.
