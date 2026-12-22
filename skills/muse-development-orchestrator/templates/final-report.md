# Final Report

> **Reality check (real system vs. simulation)**: `<State explicitly right at the start whether any screenshots, demos, or checks reported here come from the real running system or from a simulation, mock, test harness, or mocked data. Never present a simulation as a real live screen.>`

## 1. Complexity Rating and Conduction Path
- **Complexity Rating (1 to 5)**: `<e.g., 2 / 5>`
- **Short Justification**: `<One or two sentences explaining why this rating applies>`
- **Conduction Used**: `<Light (Helium or configured lightweight equivalent, without the two Neon reviewers) / Full (Hydrogen and two independent blind Neon reviewers) / Escalated from light to full because complexity crossed above 3 during execution>`
- **Project Gate Override (if any)**: `<e.g., None, or "Two-Neon gate applied because the project's confirmed rules require it even at complexity 1 to 3">`

## 2. What Changed
- `<Concise summary of the problem or request and how the change resolves it>`
- **Files modified**:
  - `<path/to/file>`: `<one-line reason>`

## 3. Verification and Tests Run
- `<Test command>`: `<exact result, e.g., 24 passed, 0 failed>`
- `<Build / lint command>`: `<exact result>`
- **End-to-end journey check**: `<What was tested from a non-technical user's perspective>`

## 4. Review Rounds
- **Status**: `<Required for complexity 4 or 5, escalated above 3, or stricter confirmed project gate / Skipped: complexity 1 to 3, verified independently by Muse>`
- **Round 1** *(if required)*:
  - Reviewer 1 (`<model>`): `<Verdict and summary of findings>`
  - Reviewer 2 (`<model>`): `<Verdict and summary of findings>`
- **Round 2** *(if applicable)*:
  - Reviewer 1 (`<model>`): `<Verdict>`
  - Reviewer 2 (`<model>`): `<Verdict>`

## 5. Account, Plan, and Quota Used
- **Account and Plan Used**: `<e.g., User's Google / Antigravity plan (or Codex / Claude plan)>`
- **Quota / Billing Confirmation**: `<Confirmed: ran on plan quota only; no unauthorized API billing>`

## 6. Commit, PR, and Deployment State
- **Branch / Commit**: `<branch-name / commit-sha or "Not committed">`
- **Pull Request**: `<PR link or "Not opened">`
- **Deployment**: `<Deployed environment and timestamp, or "Production untouched">`

## 7. Live Confirmation
- `<Checks performed against the live environment after deploy, or "N/A (not deployed)">`

## 8. Pending Items and User Checks
- `<Anything still pending>`
- **Checks only the user can perform**: `<e.g., signed-in visual check in production, external account verification>`
