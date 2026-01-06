# Additional Problems Beyond Boss's Core 5

These are technical problems discovered in the codebase that extend beyond the boss's identified process/workflow issues.

---

## 6. Security Vulnerabilities

### The risk
**Critical authentication bypass:** JWT tokens validated without signature verification (`middleware.ts:4-11`, `lib/api.ts:3-10`). Token expiration checked by manually parsing with `atob()` but signature never verified. Attacker can craft fake JWT with future expiration and gain unauthorized access.

**XSS vulnerabilities:** Toast notifications use `innerHTML` with unsanitized data (`app/page.tsx:143`, `api.ts:33`). Error messages from backend or user input could inject malicious scripts.

**Dual authentication systems:** Codebase has both custom JWT auth (used everywhere) and Supabase auth (only for password reset). Creates confusion and potential security gaps. Password reset uses Supabase sessions but rest of app ignores them.

**Token storage in localStorage:** Access and refresh tokens stored in localStorage vulnerable to XSS. Backend supports httpOnly cookies but frontend doesn't consistently use them.

### Broader problem
Lack of security-first thinking and proper threat modeling.

Security isn't considered during development. Authentication is implemented as "get it working" rather than "get it secure." No threat modeling, no security review, no penetration testing. The JWT bypass alone is catastrophic—complete authentication system compromise.

This extends to:
- **No security boundaries**: Trust all data from backend/frontend without validation
- **No input sanitization**: User input rendered directly to DOM
- **No secrets management**: Environment variables with empty string fallbacks mean production could run with missing API keys
- **No security headers**: No CSP, no HSTS, no X-Frame-Options
- **No rate limiting**: No protection against brute force or DoS
- **No audit logging**: Can't detect or investigate security incidents

The fundamental issue: security is treated as optional polish, not foundational requirement.

### Broader problem (continued)
Also encompasses the compliance and liability risks:
- **Data protection**: User data (coach info, student info) stored in localStorage accessible to any script
- **Session management**: No proper session invalidation, tokens never rotated
- **Password handling**: Password reset flow disconnected from main auth system creates potential account takeover vectors

### Connection to other problems
- **AI Black Box**: AI-generated auth code not reviewed for security. Developers may not understand security implications of code they're accepting.
- **Quality Erosion**: Security shortcuts taken under time pressure. "Works now" mentality ignores security hardening.
- **Lack of Tests**: No security testing. Vulnerabilities not caught before production.

---

## 7. Data Integrity & State Management Chaos

### The risk
**Race conditions in concurrent fetches:** Course versions fetched sequentially but state updated concurrently (`CoursesTab.tsx:43-73`). Requests completing out of order show inconsistent data. Partial failures swallowed silently—user sees incomplete data without warning.

**Stale state from manual refresh flags:** Components use `coursesFetched`, `versionsFetched` flags that prevent proper refreshing (`CoursesTab.tsx:28-34`). Even clicking "Refresh" button doesn't fetch new data because flags remain true. Changes made by other users never appear.

**Lost data on modal close:** Modals clear state on close without checking for unsaved changes (`EditCourseModal.tsx:70-81`). User fills out complex form, accidentally hits ESC, loses all work. No "Are you sure?" prompt.

**State desynchronization across tabs:** No localStorage sync between browser tabs. User logs out in tab 1, tab 2 still thinks they're logged in until making next request.

### Broader problem
Absence of coherent state management architecture.

State scattered across components with no single source of truth. Each component has its own loading flags, error states, data caches. No coordination mechanism. No way to invalidate stale data. No optimistic updates. The result is unpredictable behavior—sometimes data refreshes, sometimes it doesn't.

This extends to:
- **Competing truth sources**: Data in component state vs localStorage vs URL params, no clear authority
- **Stale data served confidently**: UI shows data that's minutes or hours old without indication
- **Duplicate state**: Same data stored in multiple places, gets out of sync
- **Unclear ownership**: Who owns student list state? The modal? The tab? The parent?
- **No invalidation strategy**: When data changes, what else needs to refresh?

The fundamental issue: reactive state management bolted onto imperative fetching patterns. The two paradigms clash.

### Broader problem (continued)
Also encompasses the user trust problem:
- **Silent staleness**: User sees data, assumes it's current, makes decisions on outdated information
- **Lost work**: Forms don't preserve state, accidental navigation loses minutes of work
- **Phantom state**: UI shows loading, but data already loaded (or vice versa)

### Connection to other problems
- **Integration Fragility**: State scattered across components means changes in one place don't propagate to others. Refactoring risky because unclear what depends on what.
- **Lack of Tests**: State synchronization bugs nearly impossible to test with current architecture.
- **Quality Erosion**: Each new feature adds more state management patterns, increasing chaos.

---

## 8. Performance Degradation

### The risk
**Aggressive token validation polling:** Token checked every 10 seconds AND on every mouse click (`useAuth.ts:161-164`). In active session with 100 clicks over 5 minutes, that's 130+ unnecessary token validations. Burns CPU, drains battery, floods console.

**Sequential API calls:** Course versions fetched one at a time in loop (`CoursesTab.tsx:52-63`). With 10 courses at 500ms each, waiting 5 seconds instead of 500ms with parallel requests. User stares at loading spinner.

**Memory leaks from toast DOM elements:** Toast elements created and appended to DOM but cleanup only via setTimeout. If user navigates before timeout, elements orphaned in DOM (`app/page.tsx:143`). Long session accumulates garbage.

**Unnecessary re-renders:** useEffect hooks trigger on broad dependencies that change frequently. `checkTokenValidity` recreated on every render, triggering dependent effects (`app/page.tsx:94-137`).

### Broader problem
Performance not considered during development. "Make it work" without "make it efficient."

No performance budget. No monitoring of bundle size, no profiling of render performance, no measurement of API call frequency. Features added without considering cumulative cost. Each new feature adds overhead until app feels sluggish.

This extends to:
- **Bundle size bloat**: All components lazy-loaded as pages, but modals loaded even when never opened
- **Waterfall loading**: Serial dependencies mean components can't render until previous fetches complete
- **Over-fetching**: Fetching entire objects when only need IDs
- **No caching strategy**: Every navigation refetches everything, even data that hasn't changed
- **No debouncing/throttling**: Event handlers fire on every event with no rate limiting

The fundamental issue: development optimizes for feature velocity, not runtime performance. Technical decisions accumulate into sluggish experience.

### Broader problem (continued)
Also encompasses the scaling problem:
- **O(n²) behaviors**: Loops within loops, fetches within fetches
- **No pagination**: Loading all courses, all students at once. Works with 10, breaks with 1000.
- **Client-side heavy lifting**: Filtering, sorting, transforming data on client when server could do it

### Connection to other problems
- **AI Black Box**: AI generates working code that's inefficient. Developers don't notice O(n²) patterns.
- **Lack of Tests**: No performance regression tests. Each change could degrade performance unnoticed.
- **Quality Erosion**: Performance shortcuts accumulate. "Just add another useEffect" becomes pattern.

---

## 9. Catastrophic Error Handling

### The risk
**No error boundaries:** Zero React error boundaries in entire app. Any unhandled error crashes to white screen. User sees nothing except blank page.

**Generic error messages:** Users see raw backend errors like "HTTP error! status: 500" or technical validation messages "Field 'timetocomplete' must be numeric." Not user-friendly, leaks implementation details.

**Swallowed errors in loops:** Individual failures logged but not surfaced (`CoursesTab.tsx:60-62`). User sees partial data without knowing some requests failed. Course #5's versions silently missing.

**No timeout handling:** Fetch calls have no timeout. If backend hangs, requests wait indefinitely. User sees eternal loading spinner with no escape.

**Uncaught promise rejections:** Async operations in loops without proper error handling. Promise.all() rejections not caught properly, leading to unhandled rejections (`ViewStudentModal.tsx:144-148`).

### Broader problem
Error handling as afterthought instead of first-class concern.

Errors treated as exceptional cases that won't happen. Development path optimizes for happy path. Error paths added as "oh right, what if it fails?" afterthought. Result is inconsistent error UX—some errors show toasts, some show inline messages, some crash app, some silent.

This extends to:
- **No error recovery**: Errors are dead ends. User can't retry, can't escape, stuck refreshing page.
- **No error context**: Error messages don't explain what user was trying to do or how to fix it
- **No error hierarchy**: No distinction between recoverable errors (network timeout) and fatal errors (auth failure)
- **No error monitoring**: Errors logged to console but not tracked. Can't measure error rates.
- **No graceful degradation**: App completely unusable when backend down. Should show cached data or offline mode.

The fundamental issue: errors viewed as developer problem (logs, debugger) not user problem (UI, messaging, recovery).

### Broader problem (continued)
Also encompasses the operational blindness:
- **Can't debug production**: No error context, no user session info, no reproduction steps
- **Can't measure reliability**: Don't know error rates, which features fail most, which errors are common
- **Can't prioritize fixes**: All errors equal. Don't know which affect most users.

### Connection to other problems
- **AI Black Box**: AI generates happy-path code. Developers don't add comprehensive error handling because don't understand all failure modes.
- **Lack of Tests**: Error paths not tested. Edge cases discovered in production.
- **Integration Fragility**: Errors in one component cascade to others because no boundaries contain failures.

---

## 10. Operational Blindness

### The risk
**No monitoring/observability:** Zero error tracking, no analytics, no performance monitoring. When things break in production, complete blindness. Can't see error rates, can't track which features fail, can't measure performance degradation.

**Console logging in production:** 21 files with console.log/error exposing sensitive data (tokens, user data, API responses) to anyone who opens DevTools. Every token validation logs to console—attacker can monitor (`useAuth.ts`, `app/page.tsx`, etc.).

**Build configuration bypasses safety:** TypeScript and ESLint errors ignored during build (`next.config.mjs:3-8`). Build succeeds even with type errors. Type safety completely bypassed. Runtime errors waiting to happen.

**No health checks:** No endpoints to verify backend connectivity. Load balancers can't check health. Deployment succeeds even if backend URL misconfigured. Only discover in production when users report errors.

**Missing environment variable validation:** Env vars fallback to empty strings. If `NEXT_PUBLIC_BACKEND_URL` missing, app silently fails with cryptic errors instead of failing fast during startup.

### Broader problem
Production environment treated as bigger development environment instead of fundamentally different operational context.

Development thinking: "I can see the logs, I can debug, I know the state of the system." Production reality: distributed, concurrent, hostile environment where you have no direct access. The gap between these creates operational blindness.

This extends to:
- **No deployment verification**: Deploy finishes, assume it worked. No smoke tests, no rollback triggers.
- **No degradation detection**: Performance regresses gradually, nobody notices until users complain.
- **No capacity planning**: Don't know current load, can't predict when will hit limits.
- **No incident response**: When production breaks, no runbook, no escalation, no communication plan.
- **No audit trail**: Can't answer "who changed what when?" for debugging or compliance.

The fundamental issue: treating production like local development. "Works on my machine" is sufficient verification.

### Broader problem (continued)
Also encompasses the organizational risk:
- **Can't measure business impact**: Don't know how many users affected by outages
- **Can't demonstrate reliability**: No uptime metrics, no SLAs
- **Can't root-cause failures**: No correlation between errors and deployments/changes

### Connection to other problems
- **Database Drift**: Without monitoring, can't detect when environments diverge until deployment fails.
- **Integration Fragility**: Without observability, can't see which integration points are fragile.
- **Security Vulnerabilities**: Console logging exposes attack surface. No detection when under attack.
- **Quality Erosion**: Build config that ignores errors enables quality to degrade invisibly.

---

## 11. User Experience Fragility

### The risk
**Lost work on session expiration:** Token expires during long form fill-out, immediate redirect to login, all work lost (`api.ts:61-75`). No warning, no draft saving.

**Destructive actions without confirmation:** Reset student button permanently deletes progress with single click. No "Are you sure?" dialog (`ViewStudentModal.tsx`). Accidental click = data loss.

**Generic loading states:** Tab switching shows generic spinner with no context. User doesn't know if loading courses, students, or stuck (`app/page.tsx:22-27`). Should show skeleton screens or "Loading courses..."

**Poor mobile experience:** Mobile hook exists but rarely used. Tables too wide, modals overflow screen, buttons too small. Responsive design incomplete.

**Inconsistent state across tabs:** User edits course in Courses tab, switches to Home, sees old metrics. Switches back to Courses, sees stale data. No auto-refresh on tab change.

### Broader problem
User experience treated as polish layer instead of core product quality.

UX decisions made technically ("what's easiest to implement?") not user-centered ("what's least frustrating for users?"). Features built for happy path (user succeeds on first try, never makes mistakes, has fast network). Real users make mistakes, get distracted, have slow connections. The gap creates frustration.

This extends to:
- **No progressive disclosure**: Everything shown at once, overwhelming
- **No inline help**: Users expected to understand domain concepts (what's "effort level"?)
- **No empty states**: When no courses exist, just show empty table. Should guide user to create first course.
- **No success feedback**: After creating course, just modal closes. User unsure if succeeded.
- **No keyboard navigation**: Mouse-only interface, accessibility poor

The fundamental issue: building features for ideal users in ideal conditions, not real users in real conditions.

### Broader problem (continued)
Also encompasses the accessibility and inclusion problem:
- **Screen reader support missing**: No ARIA labels, no semantic HTML in places
- **Keyboard traps**: Modals can't be escaped with keyboard
- **Color contrast issues**: Some text hard to read (accessibility audit not run)
- **No internationalization**: Hardcoded English strings, no i18n framework

### Connection to other problems
- **Data Integrity**: Poor UX (no unsaved changes warning) causes data loss, creates integrity issues
- **Error Handling**: Generic error messages (UX issue) mean users can't recover from errors
- **Performance**: Slow loading (performance issue) creates poor UX with long spinners
- **Quality Erosion**: UX shortcuts accumulate. Each shortcut slightly worse experience until unusable.

---

## Summary: New Problem Categories

Boss identified **process/workflow problems**:
1. AI Black Box (code clarity)
2. Integration Fragility (coordination)
3. Database Drift (environment sync)
4. Lack of Tests (verification)
5. Quality Erosion (standards decay)

Codebase scan reveals **technical execution problems**:
6. Security Vulnerabilities (authentication bypass, XSS, token storage)
7. Data Integrity Chaos (race conditions, stale state, lost data)
8. Performance Degradation (polling overhead, sequential fetches, memory leaks)
9. Catastrophic Error Handling (no boundaries, poor recovery, silent failures)
10. Operational Blindness (no monitoring, debug logs in prod, ignored build errors)
11. User Experience Fragility (lost work, poor mobile, destructive actions)

**Key insight:** Boss's problems are about HOW the team works. These problems are about WHAT the team built. Both categories must be addressed—improving process without fixing technical debt leaves a well-organized mess. Fixing technical debt without improving process means creating new mess faster.

These 11 problems are interconnected and mutually reinforcing. Security vulnerabilities become operational incidents. Poor error handling degrades UX. Performance issues amplify as quality erodes. The system needs holistic improvement, not point fixes.
