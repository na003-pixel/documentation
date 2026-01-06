# Boss's Core Problems

## 1. The "AI Black Box" Risk

### The risk
"Developers (especially juniors) using AI may generate code they do not fully understand. This leads to 'magic code' that is hard to debug or maintain."

When something breaks, nobody knows how to fix it because nobody understands what the code was supposed to do in the first place.

### Broader problem
Lack of code clarity and self-documentation.

Code doesn't express intent. When you read a function months later, you can't understand what it does, why it exists, or what assumptions it makes. The system becomes a black box not just because AI wrote it, but because there's no inherent clarity in the structure, naming, or organization.

This extends to:
- **Knowledge transfer**: New team members can't onboard without original author explaining everything
- **Maintainability**: Changing code requires understanding it first; if code isn't self-explanatory, changes become guesswork
- **Debugging**: When bugs appear, can't reason about what went wrong because can't reason about what should have happened
- **Code review**: Reviewers can't verify correctness if they can't understand intent

The fundamental issue: code is write-only. Easy to generate, impossible to read.

### Connection to other problems
- **Integration Fragility**: Can't coordinate changes across 4 developers if nobody understands how different parts interact. Unclear interfaces and implicit contracts lead to integration bugs.
- **Quality Erosion**: Unclear code accumulates faster because reviewers can't spot issues they don't understand.
- **Lack of Tests**: When code doesn't document its own behavior, tests become critical as the only source of truth for "what is this supposed to do?"

---

## 2. Integration Fragility

### The risk
"With 4 concurrent streams of work, merging AI-generated code often results in subtle logic bugs or massive merge conflicts if not managed daily."

Multiple developers working in parallel break each other's work. Merge conflicts become unresolvable. Changes in one area have unexpected ripple effects elsewhere.

### Broader problem
Coordination overhead at scale and system coupling.

The system is too interconnected. Components aren't isolated. Changes can't be made independently. This manifests as:
- **Merge conflicts**: Multiple people editing the same large files
- **Breaking changes**: Modifying one module silently breaks another module that depended on old behavior
- **Integration bugs**: Each piece works in isolation but breaks when combined
- **Collision surface area**: No clear boundaries between what Developer A owns and what Developer B owns

The fundamental issue: the system wasn't designed for parallel development. Implicit dependencies and tight coupling mean developers can't work independently.

### Broader problem (continued)
Also encompasses the coordination mechanisms:
- **Unclear ownership**: Who is responsible for auth? For course logic? For state management?
- **No integration points**: Components talk to each other in ad-hoc ways rather than through defined interfaces
- **Late integration**: Developers work in isolation for days/weeks, then try to merge, discovering conflicts too late

### Connection to other problems
- **AI Black Box**: Hard to coordinate when you don't understand what your code does or what others' code does. Unclear interfaces lead to integration mismatches.
- **Database Drift**: Database schema is a shared resource. Uncoordinated schema changes break other developers' code.
- **Quality Erosion**: Under pressure to resolve merge conflicts, developers take shortcuts that degrade quality.
- **Lack of Tests**: Integration bugs from merges aren't caught because there's no automated verification.

---

## 3. Database Drift

### The risk
"Manual changes in the Supabase GUI (adding columns, changing types) create a disconnect between local environments and production, leading to deployment failures."

Developer makes schema change locally via GUI. Other developers don't know. Code gets deployed expecting new schema. Production still has old schema. Everything breaks.

### Broader problem
Environment consistency and reproducibility.

The broader issue is treating infrastructure and schema as manual, unversioned artifacts instead of versioned code. This extends beyond just database to:
- **Environment drift**: Dev, staging, and production have different configurations, different data shapes, different behavior
- **Irreproducibility**: Can't recreate production environment locally to debug issues
- **Deployment coupling**: Frontend and backend deployments are coupled through database schema but aren't coordinated
- **Rollback impossibility**: Can't roll back to previous version because database schema has changed in incompatible ways

The fundamental issue: treating database as a stateful, manually-managed resource instead of version-controlled, declarative infrastructure.

### Broader problem (continued)
Also encompasses the coordination problem for any shared resource:
- **No change visibility**: Schema changes aren't announced, reviewed, or tracked
- **No testing of migrations**: Migration runs for first time in production
- **Breaking changes**: Schema changes break backward compatibility without warning

### Connection to other problems
- **Integration Fragility**: Database is the ultimate shared resource. Uncoordinated changes to schema break everyone's code.
- **Lack of Tests**: Can't run tests locally against production-like schema if environments have drifted.
- **Quality Erosion**: Manual processes are error-prone. Forgetting to sync schema is easy when it's not automated.

---

## 4. Lack of Tests

### The risk
"High velocity has historically come at the cost of unit tests, making refactoring dangerous."

No automated verification that changes don't break existing functionality. Refactoring becomes risky. Fear of touching code. Manual testing doesn't scale with team size.

### Broader problem
Change confidence and risk aversion.

The broader issue is inability to verify system correctness at scale. This manifests as:
- **Refactoring paralysis**: Can't improve code structure because might break something
- **Regression bugs**: Changes break existing features, discovered by users in production
- **Manual testing burden**: Each change requires manually testing entire system
- **Verification bottleneck**: Only one person (usually original author) knows how to verify if code works
- **Deployment fear**: Shipping on Friday is terrifying because no safety net

The fundamental issue: no automated verification means humans must manually verify everything, which doesn't scale.

### Broader problem (continued)
Also encompasses documentation and behavior specification:
- **Unclear contracts**: No specification of what endpoints should return, what functions should do
- **Implicit requirements**: Expected behavior lives in someone's head, not codified
- **Onboarding difficulty**: New developers don't know what the system is supposed to do

### Connection to other problems
- **AI Black Box**: When code is unclear, tests become the only documentation of expected behavior and intent.
- **Integration Fragility**: Integration bugs from merges aren't caught. No way to verify that combined code works.
- **Database Drift**: Can't test migrations before production because no test environment.
- **Quality Erosion**: Without tests as safety net, refactoring is too risky, so code quality never improves.

---

## 5. Quality Erosion

### The risk
"AI often 'cheats' by using `any` or skipping error handling. This is fine in the short term but creates long-term chaos."

Also: console.logs left in code, debugger statements, swallowed errors, generic error messages, lack of input validation.

Each PR adds a little technical debt. Over time, codebase becomes unmaintainable mess.

### Broader problem
Sustainable velocity and preventing the degradation spiral.

The broader issue is that without standards and enforcement, quality naturally degrades over time. This manifests as:
- **Accumulating shortcuts**: Each developer takes the fastest path, leaving cleanup for "later" (which never comes)
- **Inconsistent patterns**: Everyone solves the same problem differently (5 ways to handle auth, 3 ways to call APIs)
- **Technical debt compounding**: Each shortcut makes the next change harder, which leads to more shortcuts
- **Velocity collapse**: Eventually, simple changes take days because must navigate accumulated cruft
- **Rewrite pressure**: Team concludes "we should just rewrite this" because maintaining is too hard

The fundamental issue: optimizing for "works now" instead of "maintainable later." Without guardrails, quality floor keeps dropping.

### Broader problem (continued)
Also encompasses the cultural and process issues:
- **No quality standards**: What is "good enough"? Everyone has different bar.
- **No enforcement**: Guidelines without automation get ignored under time pressure.
- **Review quality variation**: Some PRs get thorough review, others get rubber-stamped.
- **Normalization of deviance**: Bad practices become acceptable because "we've always done it this way."

### Connection to other problems
Quality erosion is the meta-problem that accelerates all others:
- **AI Black Box**: Poor quality code (vague types, unclear names, no structure) is harder to understand.
- **Integration Fragility**: Inconsistent patterns mean each developer does things differently, making integration harder.
- **Database Drift**: Poor quality processes (manual GUI changes) lead to drift.
- **Lack of Tests**: Quality erosion makes writing tests harder (can't test poorly structured code), creating vicious cycle.

Quality erosion is also accelerated by the other problems:
- Hard to enforce quality when you can't understand the code (AI Black Box)
- Hard to enforce quality under pressure to resolve merge conflicts (Integration Fragility)
- Hard to maintain quality when can't test changes safely (Lack of Tests)
