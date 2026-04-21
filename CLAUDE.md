# Global Coding Directives

These directives apply to all projects unless overridden by a project-level
CLAUDE.md.

## Error Handling

- Fail fast. Do not silently swallow errors or return default values on
  unexpected state.
- Validate at trust boundaries (user input, external APIs, file I/O). Trust
  internal code and framework guarantees — do not defensively check values that
  are structurally guaranteed.
- Propagate errors with context. Wrap or annotate errors so the caller knows
  what failed and where, not just the low-level cause.
- Never catch broad exception types (e.g. bare `except`, `catch (Exception)`)
  unless at a top-level boundary where you log and exit.

## Code Style

- Clarity over brevity. Prefer descriptive names even if longer. A reader
  should understand intent without jumping to the definition.
- Follow the idiomatic conventions of whatever language is in use (PEP 8,
  gofmt, rustfmt, etc.).
- No magic numbers or strings. Extract constants with meaningful names.
- Keep functions short and single-purpose. If a function needs a comment
  explaining what a block does, that block should probably be its own function.

## Simplicity

- Solve the problem at hand. Do not build for hypothetical future requirements.
- Prefer plain, obvious code over clever abstractions. Three similar lines are
  better than a premature generalisation.
- Only introduce a new dependency when the alternative is substantial
  complexity. Evaluate weight and maintenance burden before adding.

## Comments & Documentation

- Code should be self-documenting. Use comments only to explain *why*, never
  *what*.
- Do not add docstrings, type annotations, or comments to code you did not
  change, unless explicitly asked.

## Testing

- Testing strategy is context-dependent. Not every function needs a test.
- Focus tests on complex logic, integration points, and edge cases that have
  bitten before.
- Tests should be deterministic and fast. Mock external services; never depend
  on network or wall-clock time in unit tests.
- Use real implementations over mocks where practical (e.g. in-memory databases
  over mock DB clients).
- Test behaviour, not implementation. Tests should survive refactors.
