# Strong Type (Primitive types like string, number, dictionary)

Missing in SC-Pro. Go has basic coverage here

Need: High  
Effort: Low

# Strong Type (Custom types, interfaces)

Missing in both.

Need: Medium (not important to code correctness, but important for long-term code quality and reliability)  
Effort: Medium (Need to craft custom types and interfaces but fairly straightforward given table schema)

# “SOLID” and other “production-grade code” Principles

Most important: Single responsibility principle, Dependency inversion, contracts/interfaces, self-documenting code

Need: Medium (not important to code correctness, but important for long-term code quality and reliability)  
Effort: High (basically full rewrite)

# “Problematic” Code

Kinds (based on my limited coverage):

* Reinventing wheel. More code but works fine (Eg., caching in go, tokens in pro)  
* Works fine, but is fragile and prone to race conditions and bugs (Eg., auth in Pro)  
* Separation of concerns (cleanly separating responsibilities in code). Best case, works fine, no harm. Worst case, create footguns as above  
* Project files organisation, naming conventions (casing). Its functional and usually fine, but can be improved and made more formal  
* Scattered state. No “single-source-of-truth”

# Tests

## Unit

Test small parts in isolation, with controlled inputs. Suitable for backend and related functionality

## What it looks like

Github actions+railway. Actions runs series of tests on PR, auto-merge if success, railway auto-deploy main

## E2E

End-to-end. Test website with “bots”. Open website → Login → Create course ………, all this is done automatically instead of manually

## What it looks like

Playwright. Browser automation