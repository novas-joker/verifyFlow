VerifyFlow — Full-Stack KYC/KYB Onboarding Platform
Project 1 of 3 | Frontend Engineering Portfolio | Full-Stack Application
VerifyFlow is a digital identity and business onboarding platform that lets applicants submit information and documents, complete a simulated verification workflow, and track application progress. Reviewers process applications, while administrators manage users, assignments, configuration, and audit activity.
1. Project Vision
Build VerifyFlow as a production-quality, accessible, responsive full-stack application—not merely a static dashboard or frontend mock-up.
The project should demonstrate:
Advanced React and TypeScript engineering.
Frontend system design and modular architecture.
Reusable, composable, well-tested components.
Deliberate state ownership and data flow.
API integration and robust error handling.
Browser API integration for files and camera capture.
Performance measurement and optimization.
Secure authentication and backend-enforced authorization.
Database design, migrations, testing, containers, CI/CD, and cloud deployment.
Product boundary
The first version is a demonstration KYC/KYB workflow. Verification providers are simulated. Do not claim that mock checks perform real biometric matching, government-record validation, or legally sufficient identity verification. Real provider integrations, compliance controls, and production handling of regulated personal data require separate assessment.
Success criteria
A user can register, sign in, complete an onboarding application, upload documents, capture a selfie where supported, submit the application, and see its status. A reviewer can inspect an assigned application and make a decision. An administrator can manage users and assignments and inspect operational metrics and audit history.
2. Product Roles and Permissions
Authorization must be enforced by the backend on every protected operation. Hiding a button or route in the frontend is not authorization.
Applicant
Register, sign in, sign out, and manage permitted profile fields.
Create and resume their own draft application.
Complete onboarding steps and validation.
Upload and replace permitted documents.
Capture or upload a selfie.
Review information and provide consent.
Submit an application.
View their own application status and timeline.
Respond to requests for additional information.
View feedback intended for the applicant.
Reviewer
View applications assigned to them.
Search, filter, sort, and paginate assigned applications.
View authorized application information and document previews.
Record internal review notes.
Approve or reject an application.
Request additional information.
View review and application event history.
Administrator
View and search applications across the platform.
Manage users and reviewer accounts.
Assign and reassign reviewers.
Configure supported document types.
View operational dashboard metrics.
View audit logs.
Access administrative workflows permitted by policy.
Permission matrix
Capability
Applicant
Reviewer
Administrator
Create own application
Yes
No
As permitted
View own application
Yes
No
Yes
View assigned application
No
Yes
Yes
Upload applicant documents
Own application
No
No by default
Review application
No
Assigned only
Yes
Approve/reject
No
Assigned only
Yes
Assign reviewer
No
No
Yes
Manage users
No
No
Yes
View audit logs
No
Limited own activity if exposed
Yes
3. Technology Stack
Use stable, mutually compatible releases and commit lockfiles. Do not upgrade major versions casually during implementation.
Frontend
Concern
Technology
Framework
Next.js App Router
UI
React
Language
TypeScript, strict mode
Styling
Tailwind CSS
Accessible primitives
shadcn/ui / Radix UI where appropriate
Icons
Lucide React
Forms
React Hook Form
Validation
Zod
Server state
TanStack Query
Shared client state
Zustand
Charts
Recharts
Animation
Motion, used sparingly
Unit/component tests
Vitest + React Testing Library
Browser E2E
Playwright
Backend
Concern
Technology
Language
Python
API framework
FastAPI
Schemas
Pydantic v2
ORM
SQLAlchemy 2.x
Migrations
Alembic
Database
PostgreSQL
Password hashing
Argon2
Authentication
Short-lived access tokens + rotating refresh session
Cache/rate limiting
Redis where justified
Tests
Pytest
Lint/format
Ruff
Infrastructure
Docker and Docker Compose for local development.
GitHub Actions for CI.
Vercel for the Next.js frontend.
Oracle Cloud Infrastructure (OCI) for the backend.
OCI Object Storage for private production document storage.
Nginx only if required by the chosen OCI deployment topology.
HTTPS, secrets management, health checks, backups, and monitoring for production.
4. System Architecture
High-level architecture
flowchart TD
    B[Applicant / Reviewer / Admin Browser]
    FE[Next.js App Router]
    UI[Feature UI and Shared Components]
    STATE[State Layer: Query / Zustand / Forms]
    API[Typed API Client]
    BE[FastAPI API]
    AUTH[Authentication and RBAC]
    DOMAIN[Domain Services]
    DB[(PostgreSQL)]
    REDIS[(Redis)]
    STORAGE[(Private Object Storage)]
    AUDIT[Audit and Application Events]
    PROVIDER[Mock Verification Providers]

    B --> FE
    FE --> UI
    UI --> STATE
    STATE --> API
    API --> BE
    BE --> AUTH
    BE --> DOMAIN
    DOMAIN --> DB
    DOMAIN --> REDIS
    DOMAIN --> STORAGE
    DOMAIN --> PROVIDER
    DOMAIN --> AUDIT
    AUDIT --> DB
Architectural principles
Keep UI, domain rules, API transport, and infrastructure concerns separate.
Organize the frontend by product feature, with shared UI primitives below feature-level components.
Use Next.js Server Components by default; introduce Client Components only for interactivity, client state, or browser APIs.
The backend is the source of truth for application status, permissions, and persisted business data.
TanStack Query represents remote server state; do not mirror it in Zustand.
Keep API request/response contracts typed and versioned.
Validate all untrusted input on the backend, regardless of frontend validation.
Use explicit application state transitions rather than arbitrary status updates.
Record security-relevant and business-significant actions in an audit trail.
Prefer simple designs that satisfy actual requirements; avoid speculative abstractions.
5. Frontend Architecture and Folder Structure
Use feature-based modular architecture. Features own their business-specific components, hooks, schemas, types, and API operations. Shared components must not import from a feature.
Suggested structure:
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── (public)/
│   │   │   ├── page.tsx
│   │   │   ├── features/
│   │   │   └── how-it-works/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   ├── forgot-password/
│   │   │   └── reset-password/
│   │   ├── (applicant)/
│   │   │   ├── dashboard/
│   │   │   ├── onboarding/
│   │   │   ├── applications/
│   │   │   └── profile/
│   │   ├── (reviewer)/
│   │   │   └── reviewer/
│   │   ├── (admin)/
│   │   │   └── admin/
│   │   ├── layout.tsx
│   │   ├── error.tsx
│   │   ├── not-found.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   ├── forms/
│   │   └── feedback/
│   ├── features/
│   │   ├── auth/
│   │   ├── onboarding/
│   │   ├── applications/
│   │   ├── documents/
│   │   ├── verification/
│   │   ├── reviewer/
│   │   └── admin/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── stores/
│   ├── schemas/
│   ├── types/
│   └── constants/
├── tests/
├── package.json
└── ...
A feature may use this internal structure where useful:
features/onboarding/
├── components/
├── hooks/
├── services/
├── schemas/
├── types/
├── utils/
└── index.ts
Do not create empty directories or abstraction layers without a current use case.
Dependency direction
app composes layouts and feature entry points.
features may use shared components, lib, and service infrastructure.
components/ui must remain business-agnostic.
API services must not import React components.
Domain types and schemas must not depend on page components.
Avoid circular imports between features.
6. Design System and Visual Requirements
Design direction
Create a premium, calm, professional fintech interface. Prioritize clarity and trust over decoration.
Initial palette (adjust only through documented design decisions):
Token
Value
Primary navy
#142B4A
Secondary blue
#A9D8F5
Background
#F7F9FC
Surface
#FFFFFF
Main text
#172033
Muted text
#697586
Border
#E5EAF0
Success
#16865B
Warning
#D68A20
Error
#D64545
Create semantic design tokens for colors, typography, spacing, radii, shadows, breakpoints, and focus rings. Components should consume tokens rather than scattering raw color values.
UI requirements
Consistent type scale and line heights.
Consistent spacing and alignment.
Clear page hierarchy and predictable navigation.
Accessible contrast and visible focus states.
Responsive desktop, tablet, and mobile layouts.
Meaningful loading, empty, error, success, and disabled states.
Subtle motion; respect prefers-reduced-motion.
Avoid excessive gradients, shadows, cards, and decorative animation.
Use realistic demo content, not lorem ipsum.
Never display fake controls as if they work.
Core shared components
Primitives
Button with variants, sizes, loading, and disabled states.
Input, Textarea, Checkbox, Radio, Select.
Badge, Avatar, Spinner, Skeleton, Tooltip.
Composite components
FormField.
DataTable with sorting, filtering, and pagination.
SearchInput.
FileUploader.
DocumentPreview.
ConfirmationDialog.
Toast/notification system.
Pagination.
ProgressIndicator.
Date input where appropriate.
MultiStepForm primitives.
Feature components
OnboardingWizard.
ApplicationTimeline.
ApplicationStatusPanel.
VerificationResultsPanel.
ReviewerApplicationPanel.
AdminAnalyticsDashboard.
Component contract
Every reusable component should have:
Explicit TypeScript props and sensible defaults.
Defined variants and predictable behavior.
Semantic HTML and accessible naming.
Keyboard support for interactive controls.
Focus management where needed.
Loading, error, and disabled states where relevant.
Responsive behavior.
Unit tests for important behavior.
Usage examples or concise documentation.
Use composition and controlled/uncontrolled patterns where they solve real problems. Do not build a generalized component framework for a single use case.
7. State Management and Data Flow
Choose state management according to ownership, lifetime, and sharing needs.
State category
Owner
Examples
Server state
TanStack Query
Applications, profile, dashboard data, review results
Shared client UI state
Zustand
Sidebar preference, shared transient UI state
Local component state
React useState / useReducer
Modal open, active tab, temporary interaction
Form state
React Hook Form + Zod
Onboarding field values and validation
Navigable/shareable state
URL search params
Filters, search, sorting, pagination
Session identity
Backend session + auth bootstrap
Current authenticated user and role
TanStack Query requirements
Centralize query-key conventions.
Define query functions in service modules.
Configure stale times based on data freshness needs.
Use pagination and filters in query keys.
Invalidate or update relevant queries after mutations.
Handle loading, empty, and error states explicitly.
Cancel obsolete requests where useful.
Avoid aggressive automatic retries for non-idempotent mutations.
Pause or reduce polling when the tab is hidden if polling is introduced.
Do not duplicate query results in Zustand.
Zustand requirements
Keep stores small and purpose-specific.
Use selectors to subscribe to only required values.
Do not put backend-owned application status or lists in a global store.
Do not persist credentials, identity numbers, document contents, or other sensitive data.
Persist only non-sensitive preferences when persistence is genuinely useful.
Form requirements
Use React Hook Form and Zod.
Define step-level and complete-form schemas.
Validate before moving to the next step and before final submission.
Keep field subscriptions narrow to avoid unnecessary rerenders.
Distinguish client validation from authoritative backend validation.
Display actionable, accessible error messages.
Do not store sensitive form data in localStorage or sessionStorage.
Persist drafts to the backend using deliberate save behavior.
Authentication state
The backend owns the authenticated session.
Use an HttpOnly refresh cookie with Secure and appropriate SameSite attributes in production.
Keep short-lived access credentials in memory if using bearer access tokens.
Do not place tokens in localStorage.
Restore sessions through a controlled refresh/bootstrap process.
Handle expired sessions, logout, and concurrent refresh attempts.
Protect cookie-authenticated state-changing endpoints against CSRF.
Do not treat client-side role state as an authorization boundary.
Example data flow
sequenceDiagram
    participant Page
    participant Feature as Feature Component
    participant Hook as TanStack Query Hook
    participant Service as API Service
    participant API as FastAPI
    participant DB as PostgreSQL

    Page->>Feature: Render application list
    Feature->>Hook: useApplications(filters)
    Hook->>Service: Fetch applications
    Service->>API: GET /api/v1/applications
    API->>DB: Query authorized records
    DB-->>API: Application data
    API-->>Service: Typed response
    Service-->>Hook: Parsed data
    Hook-->>Feature: Data / loading / error
    Feature-->>Page: Render UI
8. Product Features and Pages
8.1 Public website
Routes:
/
/features
/how-it-works
/privacy
/terms
Landing page sections:
Navigation.
Hero and primary call to action.
Product workflow explanation.
Feature overview.
Security and privacy explanation that does not make unsupported compliance claims.
Footer.
8.2 Authentication
Routes:
/login
/register
/forgot-password
/reset-password
Requirements:
Field validation.
Useful server error messages.
Password visibility toggle.
Loading and disabled states.
Session restoration.
Safe redirect handling.
Rate-limit feedback.
Accessible labels and keyboard operation.
8.3 Applicant dashboard
Route: /dashboard
Show:
Welcome section.
Current application status.
Onboarding completion.
Required actions.
Application timeline.
Recent activity.
Continue onboarding action.
Metrics must come from backend data or clearly labelled demo seed data.
8.4 Multi-step onboarding
Route: /onboarding
Step 1 — Personal information
Full name.
Date of birth.
Email.
Phone.
Country.
Address.
Step 2 — Identity information
Document type.
Document number.
Issuing country.
Expiry date.
Step 3 — Document upload
Front and back images where applicable.
Drag-and-drop and file picker.
File type and size checks.
Preview and remove/replace.
Upload progress.
Retry and error handling.
Step 4 — Selfie capture
Explicit camera permission request after user action.
Live preview.
Capture and retake.
Upload captured image.
Manual image upload fallback where appropriate.
Step 5 — Review and consent
Review submitted details.
Edit earlier sections.
Explicit consent checkbox and clear consent text.
Final validation.
Step 6 — Confirmation
Application reference.
Submission time.
Current status.
Next steps.
Workflow rules:
Validate each step independently.
Prevent invalid progression.
Allow return to completed steps.
Save and resume drafts through backend APIs.
Prevent duplicate submission using backend idempotency.
Clearly distinguish local unsaved changes from saved draft state.
Handle network interruption without falsely claiming data was saved.
Do not persist identity documents or sensitive identity fields in browser storage.
8.5 Application tracking
Route: /applications/[id]
Show:
Application reference.
Current status.
Submission date.
Timeline and permitted events.
Required applicant actions.
Applicant-visible reviewer feedback.
Resubmission flow when requested.
Application statuses:
DRAFT → IN_PROGRESS → SUBMITTED → UNDER_REVIEW
Possible subsequent states:
ADDITIONAL_INFORMATION_REQUIRED
APPROVED
REJECTED
Define and enforce allowed transitions on the backend. A reviewer decision must not be implemented as an unrestricted status patch.
8.6 Reviewer dashboard
Routes:
/reviewer
/reviewer/applications
/reviewer/applications/[id]
Features:
Assigned application queue.
Search, filters, sorting, pagination.
Application detail.
Authorized document preview.
Internal notes.
Approve, reject, and request-information actions.
Confirmation for consequential decisions.
Clear validation and server error handling.
Internal notes must never be exposed to applicants.
8.7 Admin dashboard
Routes:
/admin
/admin/users
/admin/applications
/admin/reviewers
/admin/document-types
/admin/audit-logs
Features:
Total and pending applications.
Approved and rejected counts.
Applications requiring information.
Trends over time.
Recent applications.
Reviewer workload.
User and reviewer management.
Assignment management.
Document type configuration.
Audit history.
Use Recharts only where charts improve understanding. Include accessible labels and useful empty states.
9. Browser API Engineering
Encapsulate browser APIs in small, reusable, testable hooks or utilities. Browser-only code must run on the client and must not execute during server rendering.
9.1 File API
Use:
File
Blob
FileList
URL.createObjectURL()
URL.revokeObjectURL()
Requirements:
Validate file size and allowed file types in the UI for fast feedback.
Backend must independently validate file signature, size, content, and authorization.
Create previews only when needed.
Revoke object URLs on replacement and unmount.
Show upload progress and failure states.
Do not assume file extensions or browser MIME values prove file safety.
9.2 MediaDevices API
Use navigator.mediaDevices.getUserMedia() for user-initiated camera access.
Requirements:
Camera access only after an explicit user action.
Handle denied permission, missing device, unavailable device, and browser errors.
Attach the stream to a video element.
Stop all media tracks when capture is finished, the component unmounts, or the user exits.
Support retake and upload fallback.
Avoid leaving the camera active in background routes.
Require HTTPS or localhost.
Do not claim that selfie capture performs liveness or face matching.
9.3 Network status
Use navigator.onLine and online / offline events to display connectivity hints.
Important: navigator.onLine does not prove that the API server is reachable. Confirm actual API availability through requests and handle request failures.
9.4 Clipboard API
Use navigator.clipboard.writeText() to copy non-sensitive values such as application reference numbers. Handle permission and browser failures. Never offer copying sensitive identity data by default.
9.5 Intersection Observer
Use for:
Lazy rendering or loading of non-critical content.
Viewport visibility detection.
Deferring expensive sections where appropriate.
9.6 Page Visibility API
Use document.visibilityState to reduce unnecessary polling or background work when the tab is hidden. Resume appropriately when visible.
Browser API testing
Mock browser APIs in unit tests. Include tests for permission denial, unavailable camera, cleanup, file validation, upload failure, and offline/online transitions.
10. Performance Engineering
Performance must be measured rather than assumed.
Rendering
Server Components by default.
Client Components only for interactive requirements.
Keep client boundaries narrow.
Avoid unnecessary hydration.
Use route-level loading and error boundaries.
Avoid putting the entire application inside one large client component.
Loading and bundle size
Use dynamic imports for genuinely heavy, non-critical modules.
Lazy-load document preview or camera UI when appropriate.
Optimize images with Next.js image tooling.
Inspect bundle output before adding dependencies.
Avoid importing entire libraries for small utilities.
Data and rendering
Use TanStack Query caching deliberately.
Use server-side pagination for large application lists.
Use virtualization only when measured list size and rendering cost justify it.
Keep table columns and expensive calculations stable where useful.
Use useMemo, useCallback, and memo only when profiling or clear reference-stability needs justify them.
Avoid broad context updates that rerender unrelated consumers.
Use narrow Zustand selectors and form subscriptions.
Performance measurement
Tools:
Lighthouse.
Chrome DevTools Performance and Network panels.
React DevTools Profiler.
Next.js Bundle Analyzer.
Web Vitals.
Target Google's "good" Core Web Vitals thresholds at the 75th percentile:
Metric
Target
LCP
≤ 2.5 seconds
INP
≤ 200 milliseconds
CLS
≤ 0.1
These are targets, not guarantees. Record baseline results and document changes that improve or regress them.
11. Backend Architecture
Use a modular layered architecture:
backend/
├── app/
│   ├── api/
│   │   └── v1/
│   ├── core/
│   ├── domain/
│   ├── models/
│   ├── schemas/
│   ├── repositories/
│   ├── services/
│   ├── infrastructure/
│   ├── middleware/
│   └── main.py
├── migrations/
├── tests/
├── pyproject.toml
└── ...
Responsibilities:
API: HTTP routes, request/response handling, dependency wiring.
Domain: Business rules and valid state transitions.
Services: Use-case orchestration.
Repositories: Persistence operations and query boundaries.
Infrastructure: Database, object storage, cache, and provider adapters.
Schemas: Pydantic request and response validation.
Models: SQLAlchemy persistence models.
Keep route handlers thin. Use dependency injection. Use database transactions for multi-step operations. Add centralized exception handling, structured logging, and pagination.
Health endpoints
GET /health — process liveness.
GET /ready — readiness, including required dependency checks where appropriate.
Do not expose secrets or detailed infrastructure internals through public health responses.
12. Authentication and Authorization
Implement:
Registration.
Login.
Logout.
Short-lived access token.
Refresh token rotation.
Session revocation.
Current-user endpoint.
Forgot/reset password workflow.
Argon2 password hashing.
Rate limiting on sensitive authentication operations.
Security requirements:
Store refresh credentials in HttpOnly cookies.
Use Secure cookies in production and appropriate SameSite settings.
Protect cookie-authenticated state-changing requests against CSRF.
Validate token issuer, audience, expiry, and signature as applicable.
Rotate refresh tokens and detect reuse.
Do not store tokens in localStorage.
Do not expose password hashes.
Enforce role and resource ownership checks on the backend.
Return generic login errors where appropriate to reduce account enumeration.
Keep secrets in environment/secret management, never source control.
13. Database Design
Use PostgreSQL and Alembic migrations. Use UUID primary keys where appropriate and timezone-aware timestamps.
users
id
full_name
email (unique, normalized)
phone
password_hash
role
is_active
created_at
updated_at
applications
id
reference_number (unique)
applicant_id (FK to users)
assigned_reviewer_id (nullable FK to users)
application_type (individual/business)
status
current_step
submitted_at
reviewed_at
created_at
updated_at
applicant_profiles
id
application_id (FK)
date_of_birth
address
country
Other minimum required profile fields
Sensitive identity numbers should be minimized, access-controlled, and protected at rest. Do not expose them in ordinary API responses or logs. If a full value is not required after validation, do not retain it.
documents
id
application_id (FK)
document_type
storage_key
original_filename (sanitized)
mime_type
file_size
upload_status
created_at
Store document bytes in private object storage, not PostgreSQL. Store only metadata and storage references in the database.
verification_checks
id
application_id (FK)
check_type
provider
result
status
failure_reason (sanitized)
created_at
completed_at
reviews
id
application_id (FK)
reviewer_id (FK)
decision
internal_notes
applicant_feedback
created_at
application_events
id
application_id (FK)
actor_id (nullable FK)
previous_status
new_status
event_type
description
created_at
audit_logs
id
actor_id (nullable FK)
action
resource_type
resource_id
metadata (allowlisted, non-sensitive)
ip_address (only where justified by policy)
created_at
Database requirements
Foreign keys and referential integrity.
Unique constraints and indexes for common lookups.
Check constraints where useful.
Explicit cascade behavior.
Transaction boundaries.
Migration and rollback strategy.
Seed data that is clearly synthetic.
No real personal identity data in development fixtures.
14. API Design
Base path: /api/v1
Authentication
POST   /auth/register
POST   /auth/login
POST   /auth/refresh
POST   /auth/logout
POST   /auth/forgot-password
POST   /auth/reset-password
GET    /auth/me
Applications
POST   /applications
GET    /applications
GET    /applications/{id}
PATCH  /applications/{id}
POST   /applications/{id}/submit
GET    /applications/{id}/timeline
Documents
POST   /documents/upload
GET    /documents/{id}
DELETE /documents/{id}
Verification
POST   /verification/{application_id}/run
GET    /verification/{application_id}/status
Reviewer
GET    /reviewer/applications
GET    /reviewer/applications/{id}
POST   /reviewer/applications/{id}/approve
POST   /reviewer/applications/{id}/reject
POST   /reviewer/applications/{id}/request-information
Administration
GET    /admin/dashboard
GET    /admin/users
GET    /admin/applications
POST   /admin/assign-reviewer
GET    /admin/audit-logs
API standards
Use correct HTTP methods and status codes.
Validate path, query, and body parameters.
Add pagination, filtering, and sorting where needed.
Use consistent error response schemas.
Generate OpenAPI documentation from FastAPI.
Document authorization requirements per endpoint.
Prevent insecure direct object references by checking resource ownership/assignment.
Use idempotency keys for operations such as final submission where duplicate requests could cause duplicate effects.
Keep API response schemas separate from database models.
Never return internal reviewer notes to applicants.
Example error response:
{
  "code": "VALIDATION_ERROR",
  "message": "The submitted information is invalid.",
  "details": {
    "field": "document_expiry_date"
  }
}
15. Verification Engine
Build a provider-independent verification layer with explicit interfaces.
Initial mock providers:
DocumentValidationProvider
DocumentExpiryProvider
FaceComparisonSimulationProvider
RiskAssessmentSimulationProvider
Requirements:
Keep provider-specific behavior behind interfaces/adapters.
Return structured, typed results.
Track attempts and timestamps.
Handle timeouts and provider failures.
Prevent duplicate execution where appropriate.
Store outcomes and sanitized failure reasons.
Make mock status visible in the UI and documentation.
Do not claim that simulated face comparison is biometric verification or liveness detection.
Do not make an application approval decision solely from an invented mock score without explicit, documented demo rules.
Example result:
{
  "check_type": "DOCUMENT_VALIDATION",
  "provider": "MOCK_PROVIDER",
  "status": "COMPLETED",
  "result": "PASSED"
}
16. Document Storage and Upload Security
Development
Use a local storage adapter outside the public static directory. Do not commit uploaded files.
Production
Use a private OCI Object Storage bucket.
Requirements:
Private bucket access.
Short-lived authorized access URLs or an authorized backend streaming endpoint.
Server-generated object keys.
File size limits.
File signature/content validation, not just extension checks.
Allowlisted file types.
Malware scanning before documents are made available for review.
Access control on every read and delete.
Safe filename handling.
No document content in logs.
Retention and deletion policy documented before real personal data is used.
The backend must verify that the authenticated user is permitted to upload, read, replace, or delete a document belonging to the specified application.
17. Testing Strategy
Frontend unit/component tests
Use Vitest and React Testing Library.
Test:
Component rendering and variants.
Form validation.
Keyboard and accessibility behavior.
Modal focus and dismissal.
Dropdown interactions.
Custom hooks.
State transitions.
Loading, error, empty, and success states.
Frontend integration tests
Test:
Authentication bootstrap.
Onboarding step transitions.
Draft save/resume.
API loading and failure.
File upload progress and failure.
Reviewer actions and cache invalidation.
Playwright E2E journeys
Applicant registers.
Applicant logs in.
Applicant completes onboarding.
Applicant uploads documents.
Applicant submits application.
Reviewer logs in.
Reviewer opens an assigned application.
Reviewer requests information or makes a decision.
Applicant sees the updated permitted status/feedback.
Administrator views assignment and audit activity.
Backend tests
Use Pytest with an isolated test database.
Test:
Password hashing and authentication.
Refresh token rotation and revocation.
Role and ownership authorization.
Application creation and update.
Valid and invalid status transitions.
Duplicate submission handling.
Upload validation and access control.
Verification provider success and failure.
Reviewer actions.
Audit event creation.
Transaction rollback behavior.
Quality gates
A milestone is not complete merely because code exists. Run the relevant formatter, linter, type checks, unit tests, integration tests, and build. Record commands and actual outcomes in the milestone report.
18. Accessibility and Responsive Quality
Target WCAG 2.2 AA practices where applicable.
Semantic HTML.
Labels and instructions for all form controls.
Keyboard-accessible navigation and controls.
Visible focus indicators.
Correct dialog focus management.
Accessible validation announcements.
Sufficient text and control contrast.
Alternative text for meaningful images.
Reduced-motion support.
Responsive layouts without horizontal overflow.
Touch-friendly controls.
Screen-reader-friendly status and progress announcements.
Do not use color alone to communicate status.
19. DevOps and Deployment
Local Docker Compose
Run:
Frontend.
Backend.
PostgreSQL.
Redis.
Use health checks, persistent database volumes, separate service environments, and non-root containers where practical.
Production topology
flowchart TD
    USER[Browser]
    VERCEL[Vercel: Next.js Frontend]
    OCI[OCI: FastAPI Container]
    DB[(PostgreSQL)]
    CACHE[(Redis)]
    OBJECT[(Private OCI Object Storage)]

    USER --> VERCEL
    VERCEL -->|HTTPS API requests| OCI
    OCI --> DB
    OCI --> CACHE
    OCI --> OBJECT
GitHub Actions
On pull requests:
Install locked dependencies.
Run frontend lint.
Run TypeScript checks.
Run frontend tests.
Run backend lint.
Run backend tests.
Build frontend.
Build backend container.
On approved deployment:
Build and publish the backend image.
Deploy the backend to OCI.
Run controlled database migrations.
Deploy the frontend to Vercel.
Perform health and smoke checks.
Production configuration
Provide .env.example with variable names and safe placeholders. Configure:
Database URL.
Redis URL.
JWT/session secrets.
Frontend origin and CORS allowlist.
Object storage configuration.
Upload limits.
Logging level.
Environment mode.
Never commit real secrets. Configure database backups, monitoring, log retention, and a rollback strategy.
20. Documentation Requirements
Maintain these files:
README.md
docs/
├── architecture.md
├── frontend-architecture.md
├── component-system.md
├── state-management.md
├── performance.md
├── browser-apis.md
├── database-design.md
├── api-design.md
├── security.md
├── deployment.md
└── adr/
    ├── ADR-001-feature-based-architecture.md
    ├── ADR-002-server-components-by-default.md
    ├── ADR-003-tanstack-query-server-state.md
    ├── ADR-004-zustand-client-state.md
    ├── ADR-005-react-hook-form-and-zod.md
    ├── ADR-006-centralized-api-client.md
    ├── ADR-007-browser-api-abstractions.md
    ├── ADR-008-route-code-splitting.md
    └── ADR-009-url-filter-state.md
Each ADR should include:
Context.
Decision.
Alternatives considered.
Trade-offs.
Consequences.
The README should be updated as implementation progresses and should include setup, environment, architecture, screenshots, testing, deployment, limitations, and demo instructions.
21. Implementation Roadmap
Work incrementally. Complete and verify each milestone before moving to the next.
Milestone 1 — Repository inspection and architecture
Deliver:
Repository audit.
Requirements clarification and assumptions.
Architecture diagram.
Frontend folder structure.
Backend folder structure.
Initial ADRs.
Dependency plan.
Exit criteria: Architecture and implementation plan reviewed before code changes.
Milestone 2 — Application foundation
Deliver:
Next.js application.
FastAPI application.
TypeScript and lint configuration.
PostgreSQL and Redis local services.
Docker Compose.
Environment configuration.
Health and readiness endpoints.
Exit criteria: Frontend starts, backend starts, and backend dependency readiness is verifiable.
Milestone 3 — Design system and component engineering
Deliver:
Design tokens.
Button, Input, Select, Checkbox, Dialog.
FormField.
StatusBadge.
Loading, error, and empty states.
Component tests and usage examples.
Exit criteria: Shared components are accessible, typed, tested, and used in a sample page.
Milestone 4 — Database and authentication
Deliver:
SQLAlchemy models.
Alembic migrations.
Registration and login.
Refresh rotation and logout.
Current-user endpoint.
Role-based backend authorization.
Authentication tests.
Exit criteria: Protected API access and role restrictions are verified by automated tests.
Milestone 5 — Frontend data and state architecture
Deliver:
Typed API client.
TanStack Query provider and query conventions.
Focused Zustand store(s).
Authentication bootstrap.
Error normalization.
Query invalidation patterns.
URL-driven table filters.
Exit criteria: A real protected API-backed screen works without duplicated server state.
Milestone 6 — Applicant onboarding
Deliver:
Multi-step form.
Zod validation.
Draft save/resume.
Document upload.
Selfie camera flow.
Review and consent.
Idempotent submission.
Exit criteria: Applicant can complete the entire flow against the real backend.
Milestone 7 — Verification engine and application tracking
Deliver:
Provider interfaces.
Mock providers.
Verification results.
Validated application state transitions.
Application timeline.
Applicant-visible status updates.
Exit criteria: Mock checks and state transitions are recorded and clearly labelled.
Milestone 8 — Reviewer and administrator workflows
Deliver:
Reviewer queue and detail view.
Review notes and decisions.
Additional-information request.
Admin dashboard.
User and reviewer management.
Assignment management.
Audit log view.
Exit criteria: Reviewer and admin journeys work with backend authorization.
Milestone 9 — Quality and performance
Deliver:
Unit, integration, and E2E tests.
Accessibility review.
Lighthouse baseline.
React profiling.
Bundle analysis.
Performance improvements based on evidence.
Security review.
Exit criteria: Critical user journeys pass, known defects are documented, and performance measurements are recorded.
Milestone 10 — Production deployment
Deliver:
Production Docker image.
OCI backend deployment.
Production database and private object storage.
Vercel frontend deployment.
CI/CD workflows.
HTTPS and CORS configuration.
Migration and backup procedure.
Health and smoke checks.
Public demo and documentation.
Exit criteria: Deployed application works end-to-end using production configuration and synthetic demo data.
22. Engineering Workflow for Every Feature
Follow this sequence:
Understand the requirement and acceptance criteria.
Identify the domain rules and user permissions.
Design the user flow and screen states.
Define component responsibilities and TypeScript interfaces.
Decide state ownership.
Define or update API contracts.
Implement backend rules and tests.
Implement reusable frontend components.
Integrate the API.
Test success, loading, empty, error, permission-denied, and edge cases.
Check accessibility and responsive behavior.
Measure performance where relevant.
Update documentation and ADRs.
Commit the completed feature with a meaningful message.
Do not begin with a large generated page. Build and validate the smallest useful vertical slice.
23. AI Coding Agent Instructions
The coding agent must act as a senior engineer and implementation partner.
Before each milestone
Inspect relevant existing files.
State the goal and acceptance criteria.
Explain the proposed design.
Identify files to create or modify.
Identify security, data, and compatibility risks.
Ask for clarification only when an essential requirement is genuinely ambiguous.
During implementation
Work in small, reviewable changes.
Preserve existing working functionality.
Use actual API integration.
Do not invent successful responses.
Do not silently omit requirements.
Do not add dependencies without explaining why.
Avoid giant components and giant files.
Keep frontend and backend contracts synchronized.
Add tests alongside implementation.
Use synthetic data only.
After each milestone
Report:
What was implemented.
Files created or modified.
Architectural decisions and trade-offs.
Commands executed.
Tests and actual results.
Known issues and remaining work.
Next milestone.
Do not proceed to the next major milestone until the current milestone's exit criteria are met and reviewed.
Initial instruction
Start with Milestone 1 only. Inspect the existing repository, summarize its current structure and state, identify constraints, propose the architecture and implementation plan, and list the files that would be created or changed. Do not generate the entire application immediately.
24. Final Definition of Done
Functional
All three roles have working, authorized workflows.
Authentication and session handling work.
Applicant onboarding works end-to-end.
Document upload and authorized preview work.
Camera capture works on supported secure browser contexts.
Draft save/resume works.
Application status and timeline work.
Reviewer decisions and information requests work.
Admin assignment and dashboard workflows work.
Engineering
Feature-based frontend architecture.
Reusable and tested component system.
Documented state ownership.
Typed API contracts.
Backend-enforced authorization.
Validated database migrations.
Meaningful automated tests.
Accessibility review.
Measured performance.
Secure configuration and deployment documentation.
Portfolio
Public GitHub repository without secrets or personal data.
Professional README.
Architecture and ER diagrams.
ADRs.
Screenshots and demo credentials for synthetic accounts.
Live frontend.
Live backend API documentation, with sensitive operational details protected.
Working end-to-end demo.
Documented limitations and future improvements.
25. Explicitly Out of Scope for the Initial MVP
Do not add these unless separately approved:
Real government identity-provider integrations.
Production biometric matching or liveness detection.
Legal or regulatory compliance certification claims.
Complex microservice decomposition.
Kubernetes unless deployment scale or a specific learning objective justifies it.
Multi-region infrastructure.
Machine-learning fraud detection.
Unnecessary event streaming infrastructure.
Keep the first release small enough to finish, test, deploy, and explain confidently in an engineering interview.
26. Project Principle
Build the system so that every architectural decision can be explained, every important workflow can be demonstrated, every critical behavior can be tested, and every performance claim can be measured.
First action: inspect the repository and complete Milestone 1.