# Feature Specification: Job Search Tracker

**Feature branch:** `001-job-search-tracker`
**Status:** Draft for user review
**Input:** `initial prompt.md`

## 1. Purpose

Provide a portfolio-quality, authenticated web application for managing an active software-development job search. Users can record and progress applications, prepare for interviews, keep supporting documents, and optionally receive deduplicated leads from permitted public job sources.

## 2. Scope

### In scope
- Publicly reachable web app with authenticated user accounts and isolated per-user data.
- Manual creation and management of job applications.
- Application list ordered by progress, with manual/agent origin classification.
- Kanban view grouped by application status.
- Interview records associated with applications.
- Private PDF resume upload and cover-letter text.
- User-configurable job-search criteria and daily agent-discovered leads.
- Clear lead provenance, source attribution, and user-controlled progression.

### Out of scope for the first release
- Automatically applying to jobs, sending emails/messages, or contacting recruiters.
- Scraping sites that prohibit automated access, bypassing login/CAPTCHA/anti-bot measures, or storing credentials for job boards.
- Publicly sharing users' applications, resumes, or cover letters.
- AI-generated application materials or autonomous decisions about applying.
- Guaranteed free operation or a hard AWS spend cap.
- Native mobile apps.

## 3. Users and primary journeys

### User types
- **Job seeker:** signs up, tracks their own applications, and optionally enables job discovery.
- **Portfolio visitor:** can view the public product landing page; must sign in before viewing or changing personal records.

### User stories and acceptance criteria

#### US1 — Create and maintain an application (P1)
As a job seeker, I can capture a job manually and update its details and status.

Acceptance:
- Given an authenticated user, when they create an application with a position name and hiring company, the system creates a unique ID, sets origin to `Manual`, and defaults status to `New`.
- The record supports position date, salary range and currency, position summary, source name/URL, English requirement and level, work type, recruiter email, cover-letter requirement and text, PDF resume, and status.
- Required fields, email/URL formats, salary ordering, enum values, and upload constraints are validated with field-level feedback.
- Users can view, edit, and delete their own applications only. Requests for another user's records do not reveal whether those records exist.

#### US2 — Review progress in list and kanban views (P1)
As a job seeker, I can see what needs attention and move applications through a consistent workflow.

Acceptance:
- List view contains all accessible applications and supports filtering by origin and status.
- List ordering follows this progress rank: `New` < `Reviewed` < `Started` < `Resume Sent` < `Cover Letter Sent` < `Recruiter Contacted` < `Interviewing`; within a status, most recently updated appears first.
- Every row/card clearly labels `Manual` or `Found by agent`.
- Kanban view has a column for each status and shows enough information to identify an application; status changes are persisted and reflected in both views.
- Loading, empty, error, and retry states are available; an API failure must not look like a successful update.

#### US3 — Record interview events (P1)
As a job seeker, I can keep a history of interview sessions and preparation notes for each application.

Acceptance:
- An application can have zero or more interview records.
- Each record supports type(s) (`Screening`, `Technical`, `System Design`, `Behavioral`; multiple types allowed), start and end times with timezone, attended, comments, lessons learned, company attendees, and interview topics.
- Start must precede end; times are displayed in the user's local timezone while the stored instant remains unambiguous.
- The application displays its next scheduled interview, derived from the earliest future interview that is not marked attended; the user can add/edit interview details from the application.
- Updating an interview does not overwrite other interview records.

#### US4 — Store application documents safely (P1)
As a job seeker, I can attach the PDF resume used for a particular application and retain the cover letter.

Acceptance:
- A user can upload, replace, download, and remove a PDF resume for an application they own.
- Only PDF uploads within the configured size limit are accepted; declared MIME type alone is not trusted.
- Documents are private, encrypted at rest, and accessed only after authorization through a short-lived URL.
- Cover-letter text is saved with the application and is never included in public pages or routine logs.
- Deleting an application also removes or schedules deletion of its document objects according to the retention policy.

#### US5 — Configure job discovery (P2)
As a job seeker, I can define the types of roles the agent should look for and enable or pause scheduled searches.

Acceptance:
- Criteria support one or more job titles/keywords, work-arrangement preferences (`On-site`, `Hybrid`, `Remote`), employment-type preferences (including `Part-time`), country/region, optional location, and optional experience constraints once specified.
- The user can see configured sources, last successful run, next run, and recent run outcome.
- Discovery is opt-in and can be paused or disabled without deleting saved applications.
- Unavailable source credentials or provider failures are reported in run status, not silently treated as an empty result.

#### US6 — Receive and review agent-found leads (P2)
As a job seeker, I can review relevant public listings without losing their source or confusing them with applications I entered myself.

Acceptance:
- Scheduled discovery runs at most once per user per day, subject to retries of an existing run.
- Each newly matched listing creates a record with origin `Agent`, status `New`, a stable application ID, position title, hiring company when available, work type when available, requirements/position summary when available, source name, source URL, and discovered timestamp.
- Duplicate provider listings are not added again; deduplication uses provider listing ID when available and a normalized canonical URL otherwise.
- A lead retains source attribution and links to the original listing. The system does not claim incomplete fields are known; unavailable data is shown as unknown.
- A user can edit a lead and move it through normal statuses; user edits are not silently overwritten by later discovery runs.
- Job descriptions are treated as untrusted source data and are displayed as text, never executed or rendered as raw HTML.

#### US7 — Account and data isolation (P1)
As a user, I can sign in and trust that another account cannot access my data.

Acceptance:
- All application, interview, search-criteria, search-run, and file operations require a valid authenticated identity.
- The server derives ownership from the verified identity token; it never trusts a user ID supplied by the browser as authorization.
- Newly registered users see only their own empty workspace.
- Sign-out removes access to protected data; expired/invalid sessions return to sign-in without exposing stored content.

## 4. Functional requirements

### FR-1 Application record

Each application includes:
- `applicationId` (server-generated stable ID)
- `positionName` (required)
- `hiringCompany` (required)
- `positionDate` (optional date)
- `salaryMin`, `salaryMax`, `salaryCurrency` (optional; min cannot exceed max)
- `positionSummary` (optional text)
- `sourceName`, `sourceUrl` (optional for manual entry; required for agent leads)
- `requiresEnglish` and `requiredEnglishLevel` (level optional unless required)
- `workArrangement`: `On-site`, `Hybrid`, `Remote`, or `Unknown`
- `employmentType`: `Full-time`, `Part-time`, `Contract`, `Temporary`, `Internship`, or `Unknown` (source/user may omit it)
- `recruiterContactEmail` (optional valid email)
- `requiresCoverLetter`, `coverLetterText`
- `resumeDocument` metadata and private S3 object reference
- `status`: `New`, `Reviewed`, `Started`, `Resume Sent`, `Cover Letter Sent`, `Recruiter Contacted`, `Interviewing`
- `origin`: `Manual` or `Agent`
- `createdAt`, `updatedAt`, optional `discoveredAt`
- zero or more interview records.

Do not store an ID supplied by the client as the authoritative owner key. Keep ownership and origin fields server-controlled.

### FR-2 Interview record

Each interview includes a stable ID, one or more interview types, scheduled start/end instants, attendance boolean (default false for the requested initial model), comments, lessons learned, attendee names/roles, and topic list. The system validates chronological times and preserves multiple interview events.

### FR-3 Search preferences and runs

Each user can configure matching criteria, enabled state, permitted sources, and the user's timezone for the daily schedule. Store a run record with start/end time, source-level outcomes, counts (fetched/matched/created/duplicate/rejected), and a safe error summary. Do not store provider secrets in preferences.

### FR-4 Matching and deduplication

Apply deterministic filters first (region, work type, title/keywords, and user-configured exclusions). Matching thresholds must be understandable and tunable. In v1, any AI use is optional and may rank/summarize already-permitted results, but it must not be required for correctness or create/update a lead without deterministic validation.

### FR-5 Deletion and retention

Users can delete individual applications and their associated interviews/files. Users can disable discovery and delete search preferences. Account deletion must provide a defined cleanup path for records, S3 documents, and search-run metadata. Retention period and deletion completion timing require a product decision before release.

## 5. Data and validation rules

- All timestamps are stored as UTC instants; the user's timezone is retained for schedule presentation.
- Source URLs are normalized for deduplication, but the original source URL is retained for attribution.
- Salary values include currency; do not infer currency from a numeric value alone.
- Unknown source fields remain null/unknown rather than guessed.
- Text lengths and upload size are bounded at API, UI, and storage boundaries.
- User-visible provider content is untrusted; encode text and reject unsafe URL schemes.
- Application status changes are explicit user actions. Do not automatically advance a lead to a later status.
- Interviewing status is controlled by the user; creating an interview does not silently alter status.

## 6. Non-functional requirements

### Security and privacy
- Authentication required for every personal-data API route; public access limited to static landing/sign-in resources.
- Strict tenant isolation in service logic, data keys, file keys, and tests.
- Least-privilege IAM, encrypted storage, secure transport, secrets kept in a managed secret store, and no credentials in frontend bundles.
- Rate limit sign-up, API calls, file upload initiation, and search execution to reduce abuse and cost.
- Logs exclude tokens, resume contents, cover-letter text, and unnecessary personally identifiable information.

### Availability and reliability
- A failed source adapter must not block processing of other configured sources.
- Scheduled delivery is at-least-once; run processing and lead creation are idempotent.
- User actions show success only after persistence succeeds.
- Use bounded retries, dead-letter handling, and an operator-visible failure path.

### Performance and accessibility
- At up to 200 applications per user, list and kanban views should load within 2 seconds at p95 under the agreed test conditions.
- Core workflows work on modern desktop and mobile browsers, support keyboard navigation, visible focus, labels, and screen-reader status announcements.
- Meet WCAG 2.2 AA for core flows where feasible; report any verified exceptions.

### Cost
- No fixed monthly cost is promised. Prelaunch estimates use actual AWS region, provider, usage, and pricing assumptions.
- Provide billing alerts and resource limits; scheduled discovery and AI have kill switches.

## 7. Success measures

- A new user can register, create an application, upload a resume, and view it on list and kanban in one uninterrupted flow.
- All seven statuses and both origins are visible and sortable/filterable.
- Interview records preserve multiple types and event history.
- Duplicate test listings are never inserted twice across retries.
- Authorization tests demonstrate that one test user cannot read, modify, or download another test user's data.
- A daily run failure is visible and recoverable without creating duplicate leads.
- Before launch, low/expected/high operating-cost estimates and known provider restrictions are documented.

## 8. Assumptions and questions

- The product is a public portfolio web experience with public account registration, but all job-search data is private.
- Agent discoveries become `New` records that the user can review; there is no automated application submission.
- The initial supported geographic market, provider list, file-size cap, retention, and AI inclusion are not specified and must be confirmed before implementation.
- The application must preserve source attribution and obey provider-specific terms. Any provider that does not permit this use is excluded.
- The "next scheduled date/type/topics" on an application are represented by its next upcoming interview record rather than a second independent copy of the same data.
