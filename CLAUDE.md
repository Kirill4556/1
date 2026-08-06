# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## Repository status: empty / greenfield

As of the latest analysis, this repository contains no application code. Its
entire tracked contents are:

- `README.md` — a placeholder with a single heading (`# 1`)
- `CLAUDE.md` — this file

There is **no** source code, build system, dependency manifest, test suite,
CI configuration, or linter setup yet. Do not assume any language, framework,
or tooling exists — none has been chosen. Treat this as a blank slate.

> **Keep this file honest.** The sections below are a framework to fill in as
> the project takes shape. When you add real code, tooling, or conventions,
> replace the corresponding placeholder guidance with the concrete facts
> (actual commands, real directory names, chosen language/framework). Delete
> this status section once the repository is no longer empty.

## Repository facts

- **Remote scope:** `kirill4556/1`
- **Default branch:** `main`
- **Development branch (current work):** `claude/claude-md-docs-4zjkfq`

## Git workflow

- Do all work on a feature branch, never directly on `main`. The active
  branch for the current task is `claude/claude-md-docs-4zjkfq`.
- Write clear, descriptive commit messages (imperative mood, e.g.
  "Add user authentication").
- Push with `git push -u origin <branch-name>`.
- Do **not** open a pull request unless the user explicitly asks for one.
- Keep the working tree clean; commit related changes together.

## Working conventions for AI assistants

- **Don't invent structure.** Because the repo is empty, do not scaffold a
  language/framework, add dependencies, or create directories unless the user
  asks for a specific stack. When they do, use it consistently.
- **Match what exists.** Once code lands, follow the established style,
  naming, and patterns of the surrounding files rather than importing outside
  conventions.
- **Update this file as you go.** Whenever you introduce build/test/lint
  commands, a project layout, or key conventions, record them in the matching
  section below so future sessions can rely on them.

## Build, test, and run — to be defined

No commands exist yet. Populate this section once tooling is chosen, for
example:

```
# Install dependencies
# <command>

# Run the app / dev server
# <command>

# Run tests
# <command>

# Lint / format
# <command>
```

## Project structure — to be defined

There is no meaningful directory layout yet. Document it here as it emerges,
describing what lives in each top-level directory and where the entry points
are.

## Architecture & key conventions — to be defined

Record the important design decisions, module boundaries, data flow, and any
non-obvious conventions here once the codebase has substance. This is the
section future assistants will lean on most, so keep it specific and current.
