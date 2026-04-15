# AGENTS.md — Enhanced Production Template

> A battle-tested template for controlling AI coding agents across any platform.

## What Is This?

A universal instruction file that tells AI coding agents how to behave in your repository. Drop it in your repo root, fill in the blanks, and every agent session will follow your rules.

## Compatible Platforms

| Platform | File Name | Location |
|----------|-----------|----------|
| Claude Code | `CLAUDE.md` | Repo root |
| Cursor | `.cursorrules` | Repo root |
| Windsurf | `.windsurfrules` | Repo root |
| Kiro | `.kiro/steering/*.md` | Steering directory |
| Copilot | `.github/copilot-instructions.md` | GitHub directory |
| Aider | `.aider.conf.yml` + `CONVENTIONS.md` | Repo root |
| Generic | `AGENTS.md` | Repo root |

Copy the template, rename to match your platform, and customize.

## What's Different From the Standard Template?

This template adds six sections missing from the base Linux Foundation AGENTS.md standard — all learned from real production use:

1. **Reference Documentation Hierarchy** — Tells agents where to look first (local docs → existing code → official docs → web). Prevents hallucinated solutions when you have vetted docs.

2. **Spec & Requirements Traceability** — Forces agents to trace every line of code to a requirement. Prevents scope creep and unsolicited features.

3. **Anti-Overengineering Rules** — Explicit guardrails against the #1 agent failure mode: over-abstracting, over-splitting, and building things nobody asked for.

4. **Domain-Specific Rules** — A dedicated section for business logic constraints (calculation precision, market rules, currency formatting) that agents must follow exactly.

5. **Behavioral Boundaries** — Explicit "do not" and "always ask before" lists that go beyond the standard's soft "ask before" guidance.

6. **Reference Doc Integration** — Pattern for pointing agents to local pre-vetted documentation before they reach for web search.

## Quick Start

```bash
# Clone or download the template
curl -O https://raw.githubusercontent.com/[your-username]/agents-md-template/main/AGENTS-md-Template.md

# Copy to your project
cp AGENTS-md-Template.md /path/to/your/project/CLAUDE.md  # or .cursorrules, etc.

# Fill in the [?] placeholders
# Delete sections that don't apply
# Commit to your repo
```

## Template Structure

```
AGENTS-md-Template.md
├── Project Context              # Name, language, framework, purpose
├── Commands                     # Build, test, lint, run
├── Reference Documentation      # Where agents should look first
├── Project Structure            # Folder tree and structure rules
├── Architecture Constraints     # Patterns, state management, persistence
├── Spec Traceability            # Requirements mapping
├── Code Style                   # Linter, formatter, naming conventions
├── Domain-Specific Rules        # Business logic constraints
├── Anti-Overengineering Rules   # Guardrails against agent over-abstraction
├── Testing Rules                # Framework, coverage, naming
├── Error Handling               # Exception patterns
├── Security                     # Secrets, validation, auditing
├── Performance Standards        # Response times, rendering targets
├── Git & Version Control        # Branch naming, commit format
├── Dependencies                 # Package manager, approved/banned libs
├── AI Agent Behavioral Rules    # Generation, boundaries, reasoning
├── Quality Gates                # Done criteria checklist
└── Project-Specific Rules       # Custom domain rules
```

## Tips for Effective Agent Instructions

- **Be specific, not aspirational.** "Do not use ObservableObject" is better than "prefer modern patterns."
- **Use negative rules.** Agents respond better to "do NOT do X" than "try to do Y."
- **Point to files, not concepts.** "Follow patterns in `docs/auth-guide.md`" beats "use best practices for auth."
- **Include domain math.** If your app has formulas, put them in the file. Agents will hallucinate math.
- **List banned patterns explicitly.** Agents love singletons, God objects, and factory patterns. Ban them by name.
- **Keep it under 500 lines.** Agents have context limits. A focused 300-line file beats a 1000-line novel.

## Contributing

Found a section that's missing? A pattern that works well for controlling agents? Open a PR or issue.

## License

MIT — use it however you want.
