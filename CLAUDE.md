@AGENTS.md

# Claude Code

- Before writing, modifying, or refactoring `.go` files, use the `use-modern-go` skill (`.claude/skills/use-modern-go/`) to check for idiomatic patterns for this repo's Go version (from `go.mod`). Call its wrapper's `list` subcommand for the file being edited, and `explain <id>` before skipping a guideline it flags as applicable.
- When `test-driven-development` and `test-design` disagree, `test-design` wins on test doubles and on tests written after the code. `.claude/skills/test-design` is a copy of `skills/test-design` from https://github.com/kgrigorev/skills at the commit that `.claude/skills/VENDORED-test-design.md` gives.
