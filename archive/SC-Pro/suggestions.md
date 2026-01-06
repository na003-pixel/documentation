1. Context & Objective
We are scaling the SuperCoach engineering team to 4 developers. Our stack consists of two front-ends (SEGO, SEPro), one Python API, and a Supabase database. We leverage AI (Cursor) heavily to accelerate coding. Goal: Transition from a rapid POC mindset to a robust, scalable engineering culture without losing the velocity provided by AI tools.

2. Key Risks & Challenges
The "AI Black Box" Risk: Developers (especially juniors) using AI may generate code they do not fully understand. This leads to "magic code" that is hard to debug or maintain.

Integration Fragility: With 4 concurrent streams of work, merging AI-generated code often results in subtle logic bugs or massive merge conflicts if not managed daily.

Database Drift: Manual changes in the Supabase GUI (adding columns, changing types) create a disconnect between local environments and production, leading to deployment failures.

Lack of Tests: High velocity has historically come at the cost of unit tests, making refactoring dangerous.

3. Best Practices & Mandates
A. Frontend (SEGO & SEPro)
Component Modularity: AI struggles with massive files. Enforce strict componentization. A single file should rarely exceed 200 lines.

Strict Types (TypeScript): If we are using TS, any is forbidden. AI often lazily uses any; we must force it to define interfaces.

Visual Validation: Since AI writes the logic, humans must verify the UI.

Mandate: Before opening a PR, the dev must attach a screenshot or screen recording of the feature working in the local environment.

State Management: clear separation of API calls from UI components. AI often mixes them. We need a service layer (e.g., api/user.js) that components call, rather than fetching inside useEffect directly.

B. Backend (Python API)
Type Hinting: Python is dynamic, but large teams need structure. Use Pydantic models for request/response validation.

"Unit Test" as Documentation: Since we lack formal docs, unit tests are the source of truth.

Mandate: No PR is merged without a passing test for the new endpoint. Ask AI to generate the test before the implementation code.

Error Handling: AI often swallows errors or prints generic messages. We need a standardized Error Handler that logs to our observability tool (or console with structured metadata) rather than silent failures.

C. Database (Supabase)
Migration-Based Workflow: Stop using the Supabase Dashboard GUI for schema changes.

Mandate: All DB changes must be SQL migration files stored in the repo (supabase/migrations).

Additive-Only Changes: Never rename or delete a column/table in a live environment without a 2-step deprecation process.

Rule: If you need to change a column, add the new one, copy data, then deprecate the old one in a later release.

Local Development: Developers must run Supabase locally for testing to ensure they aren't corrupting the shared Dev DB.

4. Automation & Process (The "Guardrails")
To mitigate the risks above, we need to build the following automation pipeline:

Immediate Priorities:
Pre-Commit Hooks (Husky):
Prevent commits if the code isn't formatted (Prettier/Black).
Prevent commits if there are console logs or debugger statements left behind.

CI Gatekeeper (GitHub Actions):
Block merges to dev if unit tests fail.
Block merges if the build fails.

Pull Request Template:
A standardized checklist in GitHub that forces the dev to confirm: "I have manually verified the UI," "I have added tests," "I have synced with Dev branch."

Next:
Automated Release Notes: Using Conventional Commits (e.g., feat:, fix:) to auto-generate changelogs so we know exactly what is in each release.

Visual Regression Testing: Tools that automatically screenshot pages to detect if a CSS change in SEPro accidentally broke a layout in SEGO.

Your Mission
As the systems lead, your first task is not just to write code, but to setup the "Assembly Line" that allows Varshith, Sainath, and the rest of the team to code fast (using AI) without breaking the factory. Start by setting up the CI Pipeline to enforce testing on every PR.