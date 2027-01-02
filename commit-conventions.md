# Commit conventions

Based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Format

```
<type>(<optional scope>): <description>

<optional body: why the change was made>

<optional footer: Refs #12, BREAKING CHANGE: ...>
```

## Types

The specification only defines `feat` and `fix`; the rest are common convention.

| Type | When to use it | Example |
|---|---|---|
| `feat` | Adds a new capability to the platform | `feat(gateway): add fallback model` |
| `fix` | Corrects something that worked incorrectly | `fix(cluster): correct service selector` |
| `docs` | Changes documentation only | `docs: add gateway ADR` |
| `ci` | Changes CI workflows or configuration | `ci: add YAML lint on pull requests` |
| `chore` | Maintenance that fits no other type | `chore: update .gitignore` |
| `refactor` | Restructures code without changing its behavior | `refactor(terraform): extract VPC module` |
| `test` | Adds or corrects tests | `test(agent): cover unknown job` |
| `build` | Changes dependencies, images or packaging | `build: pin Python base image` |
| `perf` | Improves performance | `perf(gateway): reuse connections` |
| `style` | Formatting only: whitespace, quotes, indentation | `style: fix YAML indentation` |
| `revert` | Undoes an earlier commit | `revert: add fallback model` |

## How to choose

Take the first question you answer "yes" to:

1. Does it undo an earlier commit? `revert`
2. Does it touch only documentation, CI, tests, dependencies or formatting? `docs`, `ci`, `test`, `build` or `style`
3. Does it correct a bug? `fix`
4. Does it add a new capability? `feat`
5. Does it change code without changing what it does? `perf` if it is for performance; otherwise `refactor`
6. None of the above? `chore`

Common mix-ups:

- **A new file does not mean `feat`.** The purpose matters: a new README is `docs`.
- **A workflow is `ci`**, both when you create it and when you fix it.
- **`style` is not visual design**; it means code formatting.

## Scope

Optional. Names the affected part, usually the folder: `cluster`, `gateway`, `observability`, `terraform`.

## Description

- In English and in the imperative: `add`, not `added` or `adds`.
- Starts in lowercase, with no final period.
- Short: about 72 characters at most for the whole first line.
- Specific: `fix: correct probe path`, not `fix: changes`.
- One commit, one purpose. If you need "and", it may be two commits.

## Breaking changes

If the change forces others to adapt, add `!` before the colon and explain it in the footer:

```
feat(gateway)!: rename model aliases

BREAKING CHANGE: clients must use default-fast instead of fast.
```
