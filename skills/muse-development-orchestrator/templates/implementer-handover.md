# Implementer Handover

## 1. Context
- **Repository / Project**: `<project-name>`
- **Base Branch / Commit**: `<branch-name or commit-sha>`
- **Confirmed Project Rules**: `<Project type (company/academic), base & production branch, PR target, whether merge to production is allowed, review gate, who reviews, and who approves publication — all confirmed in the first-contact interview, never inferred>`
- **Repository Skills**: `<Detected skills, user decision (approved with scope or declined), and content/hook verification status, or "None">`. Do not use any repository skill that was not explicitly approved, even if the tool discovers it automatically in the workspace.
- **Mandate**: `<Implement scoped changes only; do not commit, push, merge, or deploy>`

## 2. Exact Directives
1. `<Directive 1: specific file, behavior, or change required>`
2. `<Directive 2>`
3. `<Directive 3>`

## 3. Acceptance Criteria
- [ ] `<Criterion 1: observable behavior or requirement>`
- [ ] `<Criterion 2>`
- [ ] `<Criterion 3>`

## 4. Tests and Verification to Run
- `<Unit / integration test command>`
- `<Build / typecheck / lint command>`
- `<End-to-end user journey check>`

## 5. Copy, Language, and Formatting Constraints
- **Language**: `<e.g., English, Portuguese (pt-BR), or match existing UI copy>`
- **Style**: `<e.g., plain language for non-technical users, no jargon, no em dashes>`
- **Front-end Design (when applicable)**: Use the Impeccable skill (`/impeccable`, or `$impeccable` in Codex); run `/impeccable init` if `PRODUCT.md` does not exist yet, and verify the result on web/desktop and mobile.

## 6. Do Not Touch
- `<Files, directories, or behaviors that must remain unchanged>`
- Do not commit, push, merge, deploy, or modify environment secrets.
- Do not add unrelated refactors or dependency upgrades.

## 7. Required Return Report Format
Return a concise, secret-free summary covering:
1. **Files changed** (path and one-line reason for each)
2. **Behavior implemented** (mapped to the acceptance criteria)
3. **Commands run and exact results** (tests, build, lint)
4. **Known gaps, assumptions, or blockers**
5. **Migrations, environment variables, and config files touched (if any)** (list any database migrations, env var changes, or config files added or modified, or write "None")
