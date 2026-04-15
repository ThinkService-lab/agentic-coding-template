# AGENTS.md

> **Universal Agent Instructions File — Production Template for Solo Developers**
>
> Compatible with: Claude Code (CLAUDE.md), Cursor (.cursorrules), Windsurf, Kiro (.kiro/steering), Copilot, Aider, and any agent that reads repo-root markdown.
>
> Based on the [Linux Foundation AGENTS.md standard](https://github.com/anthropics/agents-md) with battle-tested additions for controlling agent behavior in real production codebases.

## How to Use This Template

1. Copy this file to your repository root (rename to match your platform: `CLAUDE.md`, `.cursorrules`, etc.)
2. Run through each `[?]` placeholder — fill with your project's specifics
3. Delete sections that don't apply, add domain-specific sections as needed
4. Delete this "How to Use" section and the compatibility note above when done
5. Commit to your repo so every agent session picks it up automatically

---

## Project Context

- **Name**: [?]
- **Language**: [? — e.g., Swift 5.9+, TypeScript 5.x, Python 3.12]
- **Framework**: [? — e.g., SwiftUI / iOS 17+, Next.js 14, FastAPI]
- **Purpose**: [? — one sentence describing what this app does]
- **Architecture**: [? — e.g., MVVM, MVC, Clean Architecture, Hexagonal]
- **Deployment Target**: [? — e.g., iOS 17+, Node 20+, Python 3.12+]
- **Third-Party Policy**: [? — e.g., "Zero third-party dependencies" or "Approved list only"]

## Commands

```bash
# Install / Setup
[?]

# Build
[?]

# Run Tests
[?]

# Lint / Format
[?]

# Run Development Server (if applicable)
[?]
```

> If a command fails, list available targets/schemes first before retrying with a different name.

---

## Reference Documentation Hierarchy

**Rule**: Follow this lookup order. Do NOT search the web or improvise if local docs cover the topic. Flag gaps to the user rather than silently using a different approach.

| Priority | Source | When to Use |
|----------|--------|-------------|
| 1 | Local `docs/` or `docs/reference/` | Always check first for project-vetted patterns |
| 2 | Inline code comments and existing implementations | Before creating anything new |
| 3 | Official framework/language documentation | When local docs don't cover the topic |
| 4 | Web search | Last resort only — verify against official docs |

### Project Reference Docs

<!-- List your local reference docs here. Example: -->
<!--
- **Calculations**: `docs/reference/formulas.md` — single source of truth for all math
- **Auth patterns**: `docs/reference/auth-guide.md`
- **API contracts**: `docs/reference/api-spec.yaml`
- **UI/UX guidelines**: `docs/reference/design-system.md`
-->

[? — List your reference docs, or delete this section if you don't have local docs yet]

---

## Project Structure

```
[? — Paste your actual folder tree here. Example:]

src/
├── models/          # Data models and types
├── views/           # UI components (flat — no subdirectories)
├── viewmodels/      # Business logic layer
├── services/        # External integrations, persistence, calculations
├── utilities/       # Shared helpers (formatting, logging, haptics)
├── App.swift        # Entry point
└── ContentView.swift
```

**Structure Rules**:
- Do not create subdirectories within a folder unless it exceeds ~10 files
- Do not create new top-level folders without asking the user
- [? — Add any project-specific structure rules]

---

## Architecture Constraints

<!-- Fill in the patterns your project uses. Delete what doesn't apply. -->

- **Pattern**: [? — e.g., "MVVM only. Views → ViewModels → Models. No Coordinators, Routers, or DI containers."]
- **State Management**: [? — e.g., "@Observable macro for all ViewModels. Do NOT use ObservableObject / @Published / @StateObject."]
- **Persistence**: [? — e.g., "UserDefaults + JSON encoding. No Core Data / SwiftData / Realm."]
- **Networking**: [? — e.g., "URLSession only. No Alamofire or third-party HTTP clients."]
- **IAP / Payments**: [? — e.g., "StoreKit 2. See docs/reference/storekit-guide.md for patterns."]
- **Banned Patterns**: [? — e.g., "No singletons, no God objects, no service locators"]

---

## Spec & Requirements Traceability

<!-- This section prevents agents from building features that weren't asked for. -->

- Every implementation MUST trace to a requirement in [? — path to your requirements doc, e.g., `docs/requirements.md` or `.kiro/specs/feature/requirements.md`].
- If a feature is not in the spec, **do not build it**. If ambiguous, ask the user before writing code.
- Do not add "future-proofing" code, speculative abstractions, or features marked as post-MVP.
- [? — Add any additional traceability rules, or delete this section if you don't use specs]

---

## Code Style & Conventions

- **Style Guide**: [? — link to official guide, e.g., Swift API Design Guidelines, Airbnb JS Guide]
- **Linter**: [? — e.g., SwiftLint, ESLint, Ruff] — config at [?]
- **Formatter**: [? — e.g., swift-format, Prettier, Black] — config at [?]
- **Indentation**: [? — e.g., 4 spaces (Swift), 2 spaces (JS/TS), 4 spaces (Python)]
- **Line Length**: [? — e.g., 120 characters maximum]
- **Naming Conventions**:
  - Variables/Functions: [? — e.g., camelCase]
  - Classes/Types: [? — e.g., PascalCase]
  - Constants: [? — e.g., camelCase (Swift), UPPER_SNAKE_CASE (JS/Python)]
  - Files: [? — e.g., PascalCase.swift, kebab-case.ts]
- **Comments**: Only comment non-obvious business logic. No comments on self-explanatory code.
- **Imports**: [? — e.g., "Group by framework, then alphabetize"]

---

## Domain-Specific Rules

<!-- This is where you encode business logic constraints that agents must follow exactly.
     Delete the examples and add your own, or remove this section entirely. -->

<!--
Example for a financial app:
- **Calculation Precision**: All formulas defined in `docs/reference/formulas.md`. Use that doc — do not derive from memory or web.
- **Mortgage formula**: `M = P × [r(1+r)^n] / [(1+r)^n - 1]`. Maintain ≥6 decimal places for intermediate rates.
- **Zero interest edge case**: payment = principal / total payments.
- **Currency display**: appropriate symbol, comma separators, 2 decimal places, currency code label.
- **US market**: PMI when down payment < 20%, 3% default closing costs.
- **Canadian market**: CMHC insurance when down payment < 20% and price < $1.5M.

Example for an e-commerce app:
- **Price calculations**: Always use integer cents internally. Convert to display format only at the UI layer.
- **Tax rules**: Tax is calculated server-side only. Never compute tax on the client.
- **Inventory**: Optimistic locking on stock counts. Always check availability before confirming order.
-->

[? — Add your domain-specific rules here, or delete this section]

---

## Anti-Overengineering Rules

> These rules exist because AI agents tend to over-abstract, over-split, and over-engineer. Be explicit.

- Write the **absolute minimum code** to satisfy the acceptance criteria. Nothing more.
- Do not create abstract base classes, protocols/interfaces with a single implementation, generic wrappers, or factory patterns unless the spec explicitly requires them.
- Do not split a small feature across 5+ files. If the feature is simple, 1–2 files is fine.
- Before creating anything new, **search the existing codebase** for reusable utilities, extensions, or patterns. Reuse what exists.
- Do not refactor existing working code while implementing a new feature. One task at a time.
- No code "for future use" or "just in case."
- No speculative abstractions or premature generalization.

---

## Testing Rules

- **Framework**: [? — e.g., XCTest, Jest, Pytest, Vitest]
- **Test Location**: [? — e.g., `ProjectTests/`, `__tests__/`, `tests/`]
- **Test Naming**: [? — e.g., `*Tests.swift`, `*.test.ts`, `test_*.py`]
- **Coverage Target**: [? — e.g., "80% for business logic, 100% for calculation functions"]
- **Required Tests**: [? — e.g., "Unit tests for all business logic. Integration tests for API endpoints."]
- Write tests before marking a task complete.
- All existing tests must continue to pass after every change.
- New tests must cover the acceptance criteria of the implemented requirement.
- [? — Add framework-specific testing rules]

---

## Error Handling

- Catch specific exceptions/errors, not generic catch-all blocks.
- [? — e.g., "Use Result type for recoverable errors, throw for programmer errors" (Swift)]
- [? — e.g., "Return meaningful HTTP status codes with error detail objects" (API)]
- Provide user-friendly error messages — no raw stack traces in UI.
- Fail fast for invalid inputs. Validate at the boundary.
- Always clean up resources (use defer/finally/context managers).
- Do not suppress errors or warnings. Fix root causes.
- Log errors with sufficient context for debugging.

---

## Security

- Never commit secrets, API keys, tokens, or credentials.
- Use `.env` or platform-specific secure storage for sensitive values.
- Keep `.env.example` updated with required variable names (never values).
- Validate and sanitize all user inputs.
- Use parameterized queries for any database operations.
- Run dependency security audits before adding new packages: [? — e.g., `npm audit`, `pip-audit`, `swift package audit`]
- [? — Add project-specific security rules]

---

## Performance Standards

- [? — e.g., "App launch to interactive: under 2 seconds"]
- [? — e.g., "API responses: under 200ms for simple queries"]
- [? — e.g., "List rendering: smooth 60fps scrolling for 1000+ items"]
- Optimize only after measuring. No premature optimization.
- Cache expensive operations where appropriate.
- Use pagination/lazy loading for large datasets.
- [? — Add project-specific performance targets]

---

## Git & Version Control

- **Branch Naming**: `feature/`, `bugfix/`, `experiment/`
- **Commit Format**: [Conventional Commits](https://www.conventionalcommits.org/)
  ```
  <type>(scope): <subject>

  [optional body]

  [optional footer]
  ```
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`
  - Use imperative mood ("add" not "added")
  - Subject line ≤ 50 characters, body wrapped at 72
- **Commit Frequency**: After each logical unit of work. Keep commits atomic and focused.
- **Protected Operations**: Never force push. Never rewrite pushed history. Fix forward.
- [? — Add project-specific git rules]

---

## Dependencies

- **Package Manager**: [? — e.g., SPM, npm, pip, cargo]
- **Dependency File**: [? — e.g., Package.swift, package.json, requirements.txt]
- **Approved Libraries**: [? — list key dependencies, or "None — zero third-party policy"]
- **Banned Libraries**: [? — e.g., "No Alamofire, no RxSwift, no Lodash"]
- **Update Policy**: Security patches immediately. Feature updates reviewed manually.
- **Adding Dependencies**: Always ask the user before adding a new dependency. Run security audit first.

---

## AI Agent Behavioral Rules

### Generation
- Write production-quality code. No placeholder `// TODO` blocks unless explicitly asked.
- Explain architectural decisions and non-obvious patterns in brief comments.
- Auto-generate tests for new functions.
- Match the existing code style exactly — infer from surrounding code if style guide is ambiguous.

### Boundaries — What NOT To Do
- **Do not** add analytics, logging frameworks, or crash reporting unless explicitly requested.
- **Do not** create custom design system components unless reused in 3+ places.
- **Do not** add comments on obvious code. Only comment non-obvious business logic.
- **Do not** suppress errors or warnings. Fix root causes.
- **Do not** create files "for future use."
- **Do not** modify these protected files without asking: [? — e.g., `.env`, `schema.prisma`, `Package.swift`]

### Boundaries — Always Ask Before
- Adding new dependencies
- Changing database schema or data models
- Modifying authentication/authorization logic
- Breaking existing API contracts
- Refactoring across multiple files
- Deleting any file

### Reasoning
- Explain reasoning for design pattern choices
- Explain reasoning for performance optimizations
- Explain reasoning for deviating from existing patterns

---

## Quality Gates (After Every Task)

A task is complete when ALL of the following are true:

- [ ] Code follows the style guide (linter passes)
- [ ] Build succeeds with zero errors and zero warnings
- [ ] All existing tests pass
- [ ] New tests cover the acceptance criteria
- [ ] No unnecessary files were created
- [ ] No unrelated code was refactored
- [ ] No security vulnerabilities introduced
- [ ] Documentation updated (if applicable)
- [ ] Commit message follows the format above

---

## Project-Specific Rules

<!-- Add any rules unique to your project that don't fit the sections above. -->
<!-- Examples:
- "Currency display: appropriate symbol, comma separators, 2 decimal places, currency code label."
- "All dates stored as UTC. Convert to local timezone only at the display layer."
- "Feature flags must be used for any user-facing change behind a gradual rollout."
-->

[? — Add your unique conventions, gotchas, or domain requirements here]

---

**Template Version**: 2.0 (Solo Developer Edition — Enhanced)
**Based On**: [Linux Foundation AGENTS.md Standard](https://github.com/anthropics/agents-md)
**Enhancements**: Reference doc hierarchy, anti-overengineering rules, spec traceability, domain rules, behavioral boundaries
**Last Updated**: [?]
