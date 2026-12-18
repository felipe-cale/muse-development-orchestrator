# Connecting Muse, GitHub, and Antigravity via the User's Plan

This guide explains how Muse helps the user connect GitHub, Antigravity CLI, and optional alternative tools using the user's own account and subscription plan. Always verify exact flags and installation steps against each tool's current official documentation, as CLI options change over time.

## General Verification and Safety Rules

- **Verify before claiming connected**: Never promise a connection is active if it has not been verified in the current environment. Where a step depends on the user's account or environment, check the actual status first before stating it is connected.
- **Offer viable alternatives on repeated failure**: If a connection or authentication flow fails repeatedly, do not keep resending the same link. Diagnose the likely cause and offer a viable alternative path.
- **Use the user's own account or plan**: Always authenticate through the user's own account or subscription plan (OAuth or interactive login) so usage draws from their existing plan quota.
- **Never configure or fall back to an API key silently**: Confirm that no pay-per-token API key is active unless the user explicitly authorizes it and confirms the cost beforehand.
- **Never handle secrets in chat**: Never ask the user to paste tokens, passwords, private keys, or database URLs into chat.
- **Local execution fallback**: If Muse's environment cannot access the project's local files, credentials, or the user's authenticated session (including an OAuth login that cannot complete in Muse's environment), prepare a complete, self-contained prompt for the user to run on their own machine, with explicit stop conditions (for example, stop before committing or pushing) and a secret-free return report format.

## 1. Connecting GitHub to Muse

1. **Authorize and Install the Muse GitHub App**: Guide the user to authorize the GitHub connection and install the Muse GitHub App on their GitHub account, granting access only to the specific repositories they want Muse to work on.
2. **Explain Permissions Plainly**: Explain in plain language why each permission is needed:
   - **Code (read and write)**: So Muse can read the project, inspect changes, and push approved commits or branches.
   - **Issues (read and write)**: So Muse can read tasks, context, and bug reports, and post updates when asked.
   - **Pull requests (read and write)**: So Muse can open pull requests, summarize review results, and merge after explicit approval.
3. **Verify the Connection**: Check repository access before claiming GitHub is connected.
4. **If a Write Fails Due to Permissions**: Do not immediately ask the user to reconnect from scratch or ask for a token in chat. First check whether the Muse GitHub App is installed on the target account and whether the specific repository is included in the app's repository selection, then guide the user to update the repository access if needed.
5. **GitHub CLI (`gh`) as a Repository Creation Route**: Muse's environment may have the GitHub CLI (`gh`) installed. When it is authenticated as the user's account, Muse can delegate repository creation and publishing to the implementer (for example `Hydrogen`) using `gh`, which can create a brand-new repository even when the connector integration cannot. Always verify authentication first with `gh auth status` and confirm the account with `gh api user --jq .login`. When `gh` is installed but not authenticated, Muse starts the official device flow itself with `gh auth login --hostname github.com --git-protocol https --web` running in the background, reads the one-time code from its output, and gives the user `https://github.com/login/device` plus the one-time code so the user authorizes on their own account in their browser. Muse waits for the login process to finish, then confirms with `gh auth status` and `gh api user --jq .login` that the authenticated account is the right one before creating any repository or pushing. Because the one-time code expires and the background session can drop before authorization, generate a fresh code and send the new link and code if that happens; if the user is unavailable, stop the pending session instead of leaving a code hanging, and resume when they return. Creating a public repository still needs the user's explicit approval before creating it, and the user's explicit approval for its visibility. Publish from the prepared local repository with `gh repo create <owner>/<name> --public --source=. --remote=origin --push`, then verify visibility, URL, and published files. If `gh` is authenticated as a different account or device login cannot complete, stop and report the exact blocker with the literal status output. Never ask for or accept a token, password, or key in chat; the one-time code is entered only on GitHub's own device page by the user. Fallback: the user creates an empty repository themselves and Muse publishes into it through the connector.

## 2. Connecting Antigravity CLI (Account and Plan Quota)

1. **Install in Muse's Environment**: Install the Antigravity CLI in Muse's environment following the current official documentation.
2. **Sign In with Google OAuth**: Guide the user to sign in using their own Google account via OAuth so every Hydrogen and Neon run draws from their plan quota rather than a pay-per-token API. If OAuth login cannot complete in Muse's environment, use the **local execution fallback** in the general rules above so the user can run the self-contained prompt on their own authenticated machine.
3. **Confirm No API Key Override**: Verify that no paid API key environment variable or configuration is active silently. If only API billing is available in the environment, stop, report the pricing impact, and wait for explicit authorization.
4. **Least-Privilege Permissions**: Configure explicit `allow` and `deny` rules for the workspace. Never pass a flag that skips permission checks.
5. **Check Status Before Use**: Confirm the CLI is installed and authenticated before starting delegated work.
6. **Role Invocation**:
   - **Hydrogen (Implementer)**: Invoke in an edit-enabled mode with one complete, self-contained handover file so it applies scoped changes without unnecessary back-and-forth.
   - **Neon (Reviewer 1 and Reviewer 2)**: Invoke in a strictly read-only mode in two separate, independent sessions so neither reviewer modifies files and Reviewer 2 never sees Reviewer 1's verdict or findings.

## 3. Recording Role Choices in Muse's Memory or Notes

Once the user confirms their setup, record the agreed configuration in Muse's memory or notes so future tasks start consistently:
- **Orchestrator**: Muse
- **Implementer**: Antigravity CLI (`Hydrogen`)
- **Reviewers**: Two independent Antigravity CLI (`Neon`) sessions in read-only mode
- **Optional alternatives**: Codex CLI or Claude Code (only through the user's own account and plan)

## 4. Optional Alternatives: Codex and Claude

1. **Authenticate with Plan**: When the user prefers or needs Codex CLI or Claude Code, sign in using the user's own account or subscription plan according to the current official documentation. Never fall back to a paid API key without explicit authorization and prior cost confirmation.
2. **Local Execution Fallback**: When Muse's environment does not have direct access to local files, credentials, or the user's authenticated Codex or Claude session, apply the **local execution fallback** from the general rules above.
