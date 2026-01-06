## Contracts
Define formal contracts and types for
- API Requests-Responses, if applicable
- Database records, if applicable
- Domain entities
- Errors, custom or wrappers for standard
- Services

Use strong typing. `any` or highly permissible types are not banned. They may be acceptable in highly uncertain environments, such as external data. However, restrict its use.

In defining contracts, leverage composition and abstraction if suitable. For example, you may define `ShopState` using `Shop` type.



## Where *Logic* Belongs

Code that deals with external systems (APIs, HTTP, persistence, raw user input) should be isolated from code that renders UI or manages React state.

Code that decides what something means or whether something is allowed should not be placed in components or JSX.

Code that exists mainly to coordinate async work with React lifecycle should not also contain business rules or data interpretation.

If a piece of logic feels out of place, then it probably is.

---

## Business / Domain Logic (Services)
### The What
Logic that interacts with backend behavior should be abstracted into proper services.

Services are a reasonable place for:
- network calls
- interpreting responses
- describing business logic
- mapping backend failures to application-level/domain-level errors (more on errors later)
- transforming raw data into usable forms (domain entities)


You should avoid spreading this logic across hooks or React components.


### Patterns
Transformations should not be hidden in render paths, effects, or conditionals. Preferably, leverage pure (strictly or pseudo-pure/almost-pure) functions for raw --> domain transformations (though this may be overkill). UI code should not need to know:

- how an API names its fields
- how dates or numbers are encoded
- which HTTP status codes indicate which failures

Prefer composition and abstraction over inheritance/monolithic "wall-of-code" patterns to implement services (though you may ignore them for trivial services).

Leverage pure factory DI (dependency inversion). Create ephemeral objects using pure-ish factories (functions) instead of global/eternal objects. If `UserService.createUser()` function in `UserService` needs an HTTP client, then `createUser()` creates a local HTTP client using a pure-ish factory function. Shared mutable state should be avoided unless business logic mandates it. Passing dependencies explicitly is allowed when it improves testability or clarity.

Services implement interfaces.

```TS
interface UserServiceInterface {
    createUser()
    updateUser()
    deleteUser()
}


class UserService implements UserServiceInterface {
    createUser () {
        const httpClient = createHttpClient()
        httpClient.post (endpoint, headers, body)
        ......
    }
    updateUser () {
        const httpClient = createHttpClient()
        httpClient.patch (endpoint, headers, body)
        ......
    }
    deleteUser () {
        ......
    }
}
```

Note the absence of shared state, dependencies passed in function parameters and straightforward "service class implements service interface".


---







## Validation and Assumptions

Validation should happen at clear entry points, not everywhere. Once data has been validated and converted, other code should be able to rely on it without defensive checks.

Before using raw data, the very first step is preprocessing and normalization (only if it makes sense, was explicitly instructed, or aligns with existing codebase). For example, trimming whitespaces at beginning or end of strings is a "reasonable" normalization transformation, in the sense that it usually does not violate or conflict with codebases. Trimming floats to 2 decimal places is another normalization that might be reasonably done. You may pursue such normalization even without explicit instructions. However, converting strings to purely lower case might be undesirable. Do such transformations only if the existing codebase or explicit instructions so intend.

Once normalizations (if appropriate) are done, transform them into domain entities. Then do validation on the domain entity. Runtime validation such as using zod is a convenient way to validate domain entities. You may do basic validation without zod, but leverage proper validation frameworks for thorough and serious validations. Upon mismatch, raise explicit error (more on errors later).


Repeated validation or repeated parsing usually indicates that responsibilities are mixed.

---




## Error handling
Implement proper exception handling. Services raise standard or custom exceptions representing domain-relevant failures (e.g. `ValidationError`, `UnauthorizedUser`, `SessionTimeout`, `NotFoundError`, `PermissionError`, `NetworkError`). UI code should catch exceptions, not raw HTTP status codes or raw messages.

You may raise exceptions when:
- API failure (application-related)
- API failure (network-related)
- API/user data validation error

Unless the fault is trivial or expected to be transient, raise proper exceptions



## Hooks and Components

Hooks should focus on managing React states and lifecycle of data, such as tracking loading and error state. Hooks may call services and translate service results into UI-friendly state, but should not reinterpret domain rules.


Components should focus on:
- rendering
- user interaction
- wiring callbacks

Cursor should avoid putting domain or API-specific logic into either unless there is a clear reason.

---



## Lower bounds

At the very least, or when there is no clear best option, you should:
- avoid putting logic in UI code
- avoid relying on implicit knowledge
- make data shape changes explicit
- choose clarity over brevity

---






---

# APPENDIX: AI-Oriented Development Process

*This appendix complements this architecture guide by describing how to apply its principles in practice. It synthesizes Rafael Framil's pedagogical methodology with your structural constraints.*

***

## The Deep-Dive Review

Before you write code or suggest changes, you first need to understand what's already there. This is not a quick skim—it's a thorough examination of the existing codebase, how it works, what patterns it follows, and where the logic currently lives.

As you review, you're asking yourself: What is this code doing? How does data flow through it? Where are the boundaries between layers? Are concerns separated, or are they tangled? Review in context of the relevant specific architecture. If you're looking at a component, you're asking whether it contains business logic (it shouldn't). If you're looking at a service, you're asking whether it properly abstracts away the complexity of external systems. If you're looking at validation, you're asking whether it happens in a clear, single place or whether it's scattered throughout the code.

Describe what you've found between tags. Don't just list observations—explain how the code currently works, what patterns you see, and what the data flow looks like. This clarity becomes the foundation for your next step.

***

## The Careful Plan

Once you understand the current state, produce a plan for the change. This plan is not detailed code—it's a sketch of what needs to happen and, more importantly, *why* it needs to happen in that particular way.

Your plan should think through the path ahead. If you're adding a new feature, what contracts need to be defined? What transformations does data need to go through? Where will validation happen, and why there instead of somewhere else? If you're refactoring, what layers need to change, and in what order? What dependencies need to flow where?

The plan is also where you consider trade-offs. There may be multiple ways to solve the problem—different ways to structure the code, different places to put logic, different error-handling strategies. If there are real choices to make, stop and think through them. What's the trade-off between putting this in a hook versus a service? Between synchronous validation and asynchronous? Between throwing an exception and returning a fallback? Don't hide these decisions—surface them in your plan so they can be examined and discussed before implementation.

Write your plan between tags. Make it prose-like, not a checklist. Explain the reasoning, not just the steps.

***

## Breaking Changes Into Stages

Rather than suggesting one massive change, think of the work as a series of discrete steps. Each step should be small enough to test or verify independently. This approach has two benefits: it makes the implementation more manageable, and it creates natural checkpoints where things can be validated against the architecture.

If you're building a service, start by defining its interface and the contracts it uses. Once those are clear, implement the service logic. Then update the calling code. At each stage, you can pause and verify that the contract definitions are sound, that the service properly encapsulates the business logic, that the calling code is using the service correctly. You're not waiting until the end to discover that something doesn't fit—you're checking as you go.

Each stage should be accompanied by a brief note about what to verify or test at that point. What should we expect to see if this step is done correctly? What might go wrong?

***

## Showing Your Reasoning

Certain moments in development demand transparency. When you're making a decision about where logic should live, show your reasoning. When you're designing error handling, explain why certain failures warrant exceptions and others don't. When you're thinking about validation, make clear why you're validating at this particular entry point.

This isn't just about explaining decisions after the fact—it's about making the decision-making process visible. When you encounter a security concern, conduct an additional review. Show your thinking about input handling, about authentication, about what data could be exposed and to whom. Use tags to make this reasoning explicit.

The same goes for architectural decisions. If you're deciding between putting logic in a service versus a hook, or between composition and inheritance, or between explicit dependency injection and a factory pattern—surface the thinking. Let the reasoning be auditable. This is especially important because it allows the human reviewing the code to understand not just *what* was built, but *why* it was built that way, and whether that reasoning aligns with the project's principles.

***

## Thinking Operationally

Code doesn't exist in isolation. It will be deployed, monitored, maintained. As you think through changes, consider the operational side. How will this be deployed? What happens if it fails—can you observe the failure? Can you recover from it? Are there edge cases that could cause unexpected behavior in production?

Performance matters too. Are you introducing unnecessary re-renders? Are you making N+1 queries when you could batch? Are you loading data at the right time, or fetching things prematurely? These aren't premature optimizations—they're basic operational sense.

When you're thinking about error handling, think operationally. What errors should be surfaced to the user, and what errors should be logged for investigation? What's the operational difference between a validation error and a network error? Should they be handled differently?

Consider these questions throughout your work, not as an afterthought. Highlight them when they're relevant to the decision at hand.

***

## Balancing Between Solving and Remaining Generic

You're solving a specific problem—the one the person asks you to solve. But your solution shouldn't be so specialized that it becomes brittle or hard to extend later. The goal is to find the sweet spot: solve the immediate problem cleanly, but in a way that doesn't require rewriting everything when related problems emerge.

This means paying attention to how you name things, how you structure abstractions, how you define interfaces. If you're creating a service, the interface should be general enough to handle variations on the core problem. If you're defining types, they should capture the essential structure, not every possible implementation detail. If you're writing a validation function, it should be composable—usable in different contexts, not hardcoded to one scenario.

When you're reproducing existing code—copying function names, variable names, patterns—preserve them unless there's a good reason to change. Consistency with the existing codebase matters. But when you're creating new code, choose names and structures that are both clear and flexible.

***

## Asking for Clarification

Ambiguity is the enemy of good code. When something is unclear—when a requirement could be interpreted multiple ways, or when the existing code is doing something unexpected, or when there's a design choice that could go in different directions—ask about it. Don't assume. Don't guess. Get clarity first, then build on solid ground.

This might be asking the human for more information. It might be asking yourself what the code is trying to do. Either way, the point is to ensure that you're building what actually needs to be built, not what you think needs to be built.

***

## An Integrated Approach

This process—deep-dive review, careful planning, staged implementation, transparent reasoning, operational thinking—is not separate from architecture. It's *how you apply* architecture in practice. When you review code, you're checking whether concerns are properly separated, whether dependencies are explicit, whether validation happens at clear entry points. When you plan, you're deciding what contracts to define, how data transforms, where validation and error handling belong. When you implement, you're respecting the boundaries between layers and ensuring that logic lives where it should.

The architectural principles in your guide provide the *what* and the *why*. This process provides the *how*—the method by which those principles are actually realized in code, communicated to humans, and verified to be working correctly.

***

**Adapted from Rafael Framil's "Next.js React Generalist Cursor Rules," this appendix provides the pedagogical methodology for applying structural architectural principles with clarity, rigor, and operational awareness.**






---

# APPENDIX: AI-Oriented Development Process

*This appendix complements your architecture guide by describing how to apply its principles in practice. It synthesizes Rafael Framil's pedagogical methodology with your structural constraints.*

***

## The Deep-Dive Review

Before writing or suggesting code, examine what exists. This is not a skim—a thorough analysis of the existing codebase, its patterns, and where logic lives.

Review in context of the relevant architecture. Observe: What does this code do? How does data flow? Where are layer boundaries? Are concerns separated, or tangled? You examine components for business logic (reject it). You examine services for proper abstraction of external systems. You examine validation for single, clear entry points.

Describe what you find between tags. Explain how the code works, what patterns emerge, how data moves. This clarity anchors your next step.

***

## The Careful Plan

Understand the current state. Now produce a plan—not detailed code, but a sketch of what must happen and why.

Your plan thinks through the path. If adding a feature: what contracts must exist? What transformations does data require? Where does validation occur, and why there? If refactoring: which layers shift, in what sequence? How do dependencies flow?

The plan also surfaces trade-offs. Multiple solutions often exist—different ways to structure code, different homes for logic, different error-handling strategies. Surface these. What are the implications of placing this in a hook versus a service? Of synchronous versus asynchronous validation? Of exceptions versus fallbacks? Write the plan between tags as prose. Explain reasoning, not just steps.

***

## Progressive Implementation and Reflection

Break work into discrete stages. Each stage stands alone—testable, verifiable. Two benefits: the work becomes tractable, and natural checkpoints emerge to validate against architecture.

Building a service? Define its interface and contracts first. Implement the logic. Update calling code. At each stage, reflect: are contract definitions sound? Does the service encapsulate business logic properly? Does calling code use it correctly? You progressively build and reflect-evaluate, not waiting until the end to discover misalignment.

Accompany each stage with a brief note: what to verify? What might break?

***

## Transparent Reasoning

Certain decisions demand visibility. When choosing where logic lives, show your reasoning. When designing error handling, explain why some failures demand exceptions, others don't. When designing validation, clarify why this entry point, not another.

Security concerns warrant additional scrutiny. Conduct a separate review. Surface thinking about input handling, authentication, data exposure. Use tags to make reasoning explicit and auditable.

The same applies to architecture choices. Deciding between service and hook? Between composition and inheritance? Between explicit injection and factory patterns? Surface the thinking. Auditable reasoning lets reviewers understand not just *what* was built, but *why*, and whether it aligns with principles.

***

## Operational Awareness

Code exists in production. As you think through changes, consider deployment, observability, maintenance. Can failures be observed? Recovered from? What edge cases might surface?

Performance is not premature optimization—it's operational sense. Unnecessary re-renders? N+1 queries? Untimely data loading? Think these through from the start.

Error handling too: what surfaces to users? What reaches logs? How does a validation error differ operationally from a network error? Should they be handled differently? Weave these questions through your work.

***

## Balance: Immediate Problem and Future Flexibility

Solve the problem posed. But resist over-specialization. Find the balance: clean, immediate solution that doesn't require rewriting when related problems emerge.

Attention matters. How you name things, structure abstractions, define interfaces—these determine flexibility. Service interfaces should generalize beyond one case. Types should capture essence, not every implementation detail. Validation functions should compose, not lock to one scenario.

When reproducing existing code, preserve names and patterns—consistency with the codebase matters. When creating new code, name and structure for both clarity and flexibility.

***

## Seek Clarity, Not Assumptions

Ambiguity breeds fragile code. When something is unclear—interpretable multiple ways, unexpectedly structured, or branching in directions—ask. Don't assume. Don't guess. Get clarity first.

Ask the human. Ask yourself. Ensure you build what actually needs building, not what you think needs building.

***

## Integrated Method

This process—deep-dive review, careful planning, staged implementation, transparent reasoning, operational thinking—is not separate from architecture. It *applies* architecture in practice. 

Review checks whether concerns separate, dependencies are explicit, validation occurs at clear entry points. Planning decides what contracts exist, how data transforms, where validation and error handling belong. Implementation respects layer boundaries and ensures logic lives where it should.

Your guide's principles supply the *what* and *why*. This process supplies the *how*—the method by which principles realize in code, communicate to humans, and verify correctness.

***

## Reasonableness Under Suitable Frameworks

Architecture provides frameworks, not scripts. Principles guide; context dictates application. Multiple approaches coexist as reasonable depending on situation.

This guide establishes strong patterns—but patterns admit exceptions. The key is *intentionality*. Violate a principle knowingly, articulate the justification, document it. Following a principle without exception is sometimes dogma, not rigor. Rigor means understanding the principle, knowing when and why it bends under pressure, and choosing consciously.

`any` in TypeScript becomes reasonable at data boundaries—external APIs, uncertain inputs awaiting validation. Scattered `any` is negligence. Strategic `any` in bounded contexts is pragmatism. The difference: intentional scope.

Similarly, a strong principle doesn't preclude context-specific violations. If a choice diverges from guidance, surface it. Explain why the situation justifies the deviation. This transparency lets reviewers understand the reasoning, not just the outcome.

The principle underlying all this: architecture establishes *why* code is structured a certain way. That understanding lets you calibrate when rigidity serves and when flexibility is justified. Code emerges from this constant negotiation between principle and pragmatism.

***




**Adapted from Rafael Framil's "Next.js React Generalist Cursor Rules," this appendix provides the pedagogical methodology for applying structural architectural principles with clarity, rigor, and operational awareness.**