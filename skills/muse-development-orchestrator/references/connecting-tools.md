# Connecting Muse, GitHub, Antigravity, and MCP Tools via the User's Plan

This guide explains how Muse helps the user connect GitHub, Antigravity CLI, optional alternative tools, and read-only meeting tool MCPs (such as Fathom) using the user's own account and subscription plan. Always verify exact flags and installation steps against each tool's current official documentation, as CLI options and MCP settings change over time.

## General Verification and Safety Rules

- **Verify before claiming connected**: Never promise a connection is active if it has not been verified in the current environment. Where a step depends on the user's account or environment, check the actual status first before stating it is connected.
- **Offer viable alternatives on repeated failure**: If a connection or authentication flow fails repeatedly, do not keep resending the same link. Diagnose the likely cause and offer a viable alternative path.
- **Use the user's own account or plan**: Always authenticate through the user's own account or subscription plan (OAuth or interactive login) so usage draws from their existing plan quota.
- **Never configure or fall back to an API key silently**: Confirm that no pay-per-token API key is active unless the user explicitly authorizes it and confirms the cost beforehand.
- **Never handle secrets in chat**: Never ask the user to paste passwords, API tokens, private keys, authorization codes, or database URLs into chat. The only narrow exception is a `localhost` OAuth callback URL pasted once when an MCP client runs in Muse's environment (see Section 6), which must be treated as sensitive, used a single time, and never logged, saved, or repeated back.
- **Local execution fallback**: If Muse's environment cannot access the project's local files, credentials, or the user's authenticated session (including an OAuth login that cannot complete in Muse's environment), prepare a complete, self-contained prompt for the user to run on their own machine, with explicit stop conditions (for example, stop before committing or pushing) and a secret-free return report format.

## 1. Connecting GitHub to Muse

1. **Authorize and Install the Muse GitHub App**: Guide the user to authorize the GitHub connection and install the Muse GitHub App on their GitHub account, granting access only to the specific repositories they want Muse to work on.
2. **Explain Permissions Plainly**: Explain in plain language why each permission is needed:
   - **Code (read and write)**: So Muse can read the project, inspect changes, and push approved commits or branches.
   - **Issues (read and write)**: So Muse can read tasks, context, and bug reports, and post updates when asked.
   - **Pull requests (read and write)**: So Muse can open pull requests, summarize review results, and merge after explicit approval.
3. **Verify the Connection**: Check repository access before claiming GitHub is connected.
4. **If a Write Fails Due to Permissions**: Do not immediately ask the user to reconnect from scratch or ask for a token in chat. First check whether the Muse GitHub App is installed on the target account and whether the specific repository is included in the app's repository selection, then guide the user to update the repository access if needed.
### GitHub CLI (`gh`) with Gemini as a Second GitHub Route

Alongside the Muse GitHub App, Muse's environment may have the GitHub CLI (`gh`) installed as a second, complementary GitHub connection executed via Gemini (`Hydrogen` for authorized writes; `Helium` for complexity 1 to 3 read-only inspection, and `Neon` for complexity 4 or 5 or stricter confirmed gates read-only inspection).

1. **Device-Flow Authentication and Pre-Write Account Check**:
   - Installed does not mean authenticated. Before any write command, confirm the active session and required scopes (such as `repo`, `read:org`, and `gist`, without hardcoding a specific username) with `gh auth status`, and confirm the active account with `gh api user --jq .login`.
   - When `gh` is installed but not authenticated, Muse starts the official device flow itself with `gh auth login --hostname github.com --git-protocol https --web` running in the background, reads the one-time code from its output, and gives the user `https://github.com/login/device` plus the one-time code so the user authorizes on their own account in their browser.
   - Muse waits for the login process to finish, then reconfirms with `gh auth status` and `gh api user --jq .login` before any write action. If the one-time code expires or the background session drops, generate a fresh code and send the new link and code; if the user is unavailable, stop the pending session instead of leaving a code hanging, and resume when they return.
   - Never ask for or accept a token, password, or key in chat; the one-time code is entered only on GitHub's own device page by the user.
   - If `gh` is authenticated as a different account, lacks required scopes, or device login cannot complete, stop and report the exact blocker with the literal status output. Fallback: the user creates an empty repository themselves and Muse publishes into it through the connector.

2. **Verified `gh` Commands by Workflow**:
   - **Repositories (`gh repo`)**: `list`, `view`, `clone` (inspection and local copy); `create`, `fork`, `sync` (creation and sync, for example `gh repo create <owner>/<name> --public --source=. --remote=origin --push`); `edit`, `rename`, `archive`, `delete` (administration and destructive actions).
   - **Pull Requests and Review (`gh pr`)**: `list`, `status`, `view`, `diff`, `checks` (inspection); `create`, `edit`, `ready`, `update-branch` (opening and maintenance); `comment`, `review` with `comment`, `approve`, and `request-changes` (evaluation and comments); `merge`, `close`, `reopen`, `revert` (integration and lifecycle).
   - **Issues (`gh issue`)**: `list`, `view` (inspection); `create`, `comment`, `edit`, `close`, `reopen` (tracking and updates).
   - **Releases (`gh release`)**: `list`, `view` (inspection); `create`, `upload`, `edit` (publishing and updates).
   - **CI / GitHub Actions Runs (`gh run`)**: `list`, `view`, `watch` (monitoring); `rerun`, `cancel` (intervention).

3. **Role Split**:
   - **Muse (Orchestrator and Verifier)**: Defines the task mandate and closed handover, checks (or requires checking) `gh auth status` and `gh api user --jq .login`, verifies the live GitHub result directly (URL, visibility, comments, PR status, checks, release, or run), and preserves the required review gate (`Helium` for complexity 1 to 3, or the blind two-Neon reviewer gate for complexity 4 or 5 or stricter confirmed gates).
   - **Gemini via Antigravity CLI (Executor)**: Runs `gh` strictly within the handover limits. In read-only mode (`Helium` for complexity 1 to 3, `Neon` for complexity 4 or 5 or stricter gates), uses inspection commands such as `gh repo view`, `gh pr view`, `gh pr diff`, `gh pr checks`, `gh issue view`, `gh release view`, and `gh run view`. In execution mode (`Hydrogen`), runs only the write commands explicitly authorized in the handover.
   - **User (Approver)**: Completes the browser device login on GitHub and gives explicit approval before any public, external, irreversible, or destructive action.

4. **Mandatory Safeguards**:
   - **Explicit approval for public or destructive actions**: Explain the target, action, and visibility in plain language and get explicit approval before running `gh repo create`, `gh repo edit`, `gh repo rename`, `gh repo archive`, `gh repo delete`, `gh pr merge`, `gh pr close`, `gh pr revert`, `gh release create`, `gh release upload`, `gh release edit`, or `gh run cancel`.
   - **Mandate required for comments and reviews**: Run `gh pr comment`, `gh pr review` (`comment`, `approve`, `request-changes`), or `gh issue comment` only when the user explicitly mandates publishing to GitHub. Without a publish mandate, deliver the analysis only in chat.
   - **No self-approval as independent review**: Never run `gh pr review --approve` on your own PR or delivery to simulate an independent review, and never replace the `Helium` review gate (complexity 1 to 3) or the blind two-Neon reviewer gate (complexity 4 or 5 or stricter confirmed gates) with a `gh` approval.
   - **No admin bypass of checks**: Never use branch-protection bypass flags (such as `--admin` on `gh pr merge`) or work around pending or failing required checks.
   - **No secrets in chat and post-action verification**: Keep all credentials out of chat, and have Muse verify and record the resulting URLs, PR or issue numbers, check statuses, and final resource state after execution.

## 2. Connecting Antigravity CLI (Account and Plan Quota)

1. **Install in Muse's Environment**: Install the Antigravity CLI in Muse's environment following the current official documentation.
2. **Sign In with Google OAuth**: Guide the user to sign in using their own Google account via OAuth so every Hydrogen, Helium, and Neon run draws from their plan quota rather than a pay-per-token API. If OAuth login cannot complete in Muse's environment, use the **local execution fallback** in the general rules above so the user can run the self-contained prompt on their own authenticated machine.
3. **Confirm No API Key Override**: Verify that no paid API key environment variable or configuration is active silently. If only API billing is available in the environment, stop, report the pricing impact, and wait for explicit authorization.
4. **Least-Privilege Permissions**: Configure explicit `allow` and `deny` rules for the workspace. Never pass a flag that skips permission checks.
5. **Check Status Before Use**: Confirm the CLI is installed and authenticated before starting delegated work.
6. **Role Invocation**:
   - **Hydrogen (Implementer)**: Invoke in an edit-enabled mode with one complete, self-contained handover file so it applies scoped changes without unnecessary back-and-forth (default implementer for all complexity ratings 1 to 5 unless a project explicitly confirmed a different implementer mapping).
   - **Helium (Light Reviewer for complexity 1 to 3)**: Invoke in a strictly read-only mode for complexity 1 to 3 tasks (unless a stricter confirmed project gate requires two `Neon` reviewers).
   - **Neon (Reviewer 1 and Reviewer 2 for complexity 4 or 5, escalated tasks, or stricter gates)**: Invoke in a strictly read-only mode in two separate, independent sessions so neither reviewer modifies files and Reviewer 2 never sees Reviewer 1's verdict or findings.

## 3. Installing Impeccable for Front-End Design

Right after Antigravity CLI is installed and validated (OAuth login, plan quota, and `allow`/`deny` permissions), install **Impeccable** (an open-source design skill for coding agents by Paul Bakaus, repository `pbakaus/impeccable`, docs at `https://impeccable.style`, Apache-2.0 license) so all front-end work uses consistent design guidance.

1. **Third-Party Skill and Hook Security Safeguards**:
   - Installing a third-party skill executes code and can install hooks and a binary.
   - Before installing, explain plainly to the user what will be installed and where (project or global scope, plus any optional design hook), and get their explicit approval.
   - Never pass any flag that skips permission checks.
   - Review any installed hooks after setup.
   - Record only that Impeccable is installed and its scope (`project` or `global`) in memory or notes, with no secrets.
2. **Check Current Official Documentation First**:
   - Before running the installer, verify current flags and provider names at `https://impeccable.style` or `pbakaus/impeccable`, as CLI options and provider lists change over time. Do not hardcode a `--providers=...` flag for Antigravity without confirming it against current docs.
3. **Install from the Project Root**:
   - Run `npx impeccable install` from the project root. The interactive installer detects installed coding tools, asks whether to install at `project` or `global` scope, and offers a design hook where supported.
   - For scripted installs, `--providers=...` and `--scope=project|global` are supported. Future updates use `npx impeccable update`.
   - Documented support includes Google Antigravity, Claude Code, Codex CLI, Cursor, GitHub Copilot, and others. For Codex or Claude, follow each tool's current official documentation.
4. **Verify Availability After Reload**:
   - Reload the coding tool after installation and verify that Impeccable is actually available before claiming it is ready.
   - Run `/impeccable init` once per project (generates `PRODUCT.md`) when no project design context exists yet.
   - Invoke commands via `/impeccable <command> <target>` (or `$impeccable` in Codex).
   - A deterministic detector can also run without an LLM and without an API key via `npx impeccable detect src/`.
5. **Mandatory Front-End Usage**:
   - Every front-end task (UI, layout, CSS, components, or pages) implemented by the workforce must use Impeccable and verify the result on both web/desktop and mobile.
   - If Impeccable is not available when front-end work is requested, install it first (following the approval and security steps above) or report the exact blocker; never proceed with front-end work without it silently.

## 4. Recording Role Choices in Muse's Memory or Notes

Once the user confirms their setup, record the agreed configuration in Muse's memory or notes so future tasks start consistently:
- **Orchestrator**: Muse
- **Implementer**: Antigravity CLI (`Hydrogen`) by default across complexity 1 to 5 (unless a project explicitly confirmed a different implementer mapping)
- **Reviewers**: Antigravity CLI (`Helium`) in read-only mode for complexity 1 to 3; two independent Antigravity CLI (`Neon`) sessions in read-only mode for complexity 4 or 5, escalated tasks, or stricter confirmed project gates
- **Optional alternatives**: Codex CLI or Claude Code (only through the user's own account and plan, preserving the same roles: standard implementer always codes, lightweight model reviews 1 to 3, stronger reviewers review 4 or 5)
- **Impeccable design skill**: Record only that Impeccable is installed and its scope (`project` or `global`), with no secrets
- **Repository-specific skills (first contact)**: When inspecting a new repository in read-only mode, check whether it includes its own skills (for example, targeting Antigravity). Never install, activate, or follow them without explicit user approval; first list each skill's name, path or source, apparent purpose, proposed destination and scope, and any hooks or risks. With explicit approval, inspect content and hooks (scripts, commands, permissions, network access, secrets, and mandate expansion), install only approved skills via the tool's official mechanism or documented path, verify availability after reload when applicable, and record the decision, installed skills, and scope with no secrets (or record a refusal and proceed without them). If that record is lost or recycled, treat the repository as first contact again and re-ask without inferring.
- **Skill self-update state**: Record the installed version or commit hash of `muse-development-orchestrator`, the date of the last check against `https://github.com/felipe-cale/muse-development-orchestrator`, and any update decision, with no secrets. Check at least once every 7 days (when more than 7 days have passed since the last recorded check) and also before starting a new project or repository, even within those 7 days. If the source is unavailable, warn the user and continue with the local version without blocking work unless asked otherwise. Never download or apply anything before an explicit "yes" from the user, beyond the version, hash, or metadata lookup needed to detect and summarize the change. Whenever any change is detected in the official source (not only behavior or conducting-rule changes), tell the user that changes were found, show the official source and a summary of what changed, and ask whether they want to update the orchestrator skill or not. Update only with an explicit "yes" (never perform silent updates); without an explicit "yes", keep the local version and record the decision and check date. Always preserve local configurations and confirmed project rules during any approved update.
- **Connected read-only MCPs (optional)**: Record only the server name, client environment, and read-only scope (for example, Fathom at `https://api.fathom.ai/mcp` on Antigravity CLI or Antigravity App). Never store tokens, callback URLs, or meeting content in memory or notes.

## 5. Optional Alternatives: Codex and Claude

1. **Authenticate with Plan**: When the user prefers or needs Codex CLI or Claude Code, sign in using the user's own account or subscription plan according to the current official documentation. Never fall back to a paid API key without explicit authorization and prior cost confirmation.
2. **Local Execution Fallback**: When Muse's environment does not have direct access to local files, credentials, or the user's authenticated Codex or Claude session, apply the **local execution fallback** from the general rules above.

## 6. Connecting Meeting Tool MCPs (Example: Fathom)

Meeting tools that expose an official remote MCP server can be connected directly to the user's workforce AI (Antigravity, Codex, or Claude) using OAuth through the user's own account. As a verified example, **Fathom** provides an official remote MCP server at `https://api.fathom.ai/mcp` with OAuth authentication and **read-only** access to the meetings the user's account can access. Note that Fathom may require an account compatible with Fathom 3.0 or higher.

Always verify the live state with a real minimal read test (for example, listing recent meetings) before claiming the MCP is connected, and never promise write actions on a read-only server.

### 1. Antigravity CLI (`agy`) in Muse's Environment (Verified Path)

1. **Register the Remote MCP via `mcp-remote` Bridge**: Register Fathom as a stdio server backed by `mcp-remote` via `npx`:
   ```bash
   agy mcp add fathom npx -y mcp-remote@latest https://api.fathom.ai/mcp
   ```
2. **Grant Minimal `mcp` Permission for Headless Use**: Enable the `mcp` permission in Antigravity settings with a minimal rule scoped to this server so headless runs can call it without using any flag that skips permission checks.
3. **Complete Browser OAuth (and `localhost` Callback Handoff if Needed)**:
   - OAuth opens in the user's browser on Fathom's official login page so the user authorizes access on their own account.
   - The OAuth redirect points to `localhost` on the machine where the MCP client runs. When that machine is Muse's environment instead of the user's own computer, the user's browser will show a `localhost` connection error after they approve access.
   - In that specific case, the user can copy and paste the full `localhost` callback URL back to Muse so Muse can finish the OAuth handshake on its side.
   - **Sensitive handling rule**: Treat that callback URL as sensitive. Use it a single time to complete authentication, never write it to logs, files, or notes, and never repeat the URL or its authorization code or query parameters in chat or reports. The resulting token is saved locally by the MCP client, never in chat.
4. **Verify with a Real Minimal Read Test**: Run a minimal read-only query (such as listing recent meetings) and confirm real output before stating Fathom is connected.

### 2. Antigravity App on the User's Computer (Verified Native Path)

1. Open **Plugins**, switch to the **Installed** tab, locate the **MCP Servers** section, click **Authenticate** next to the server, and complete login in the browser.
2. If a newly added server does not appear right away, refresh the list or reopen the Antigravity App.
3. Global configuration in `mcp_config.json` with `url` set to `https://api.fathom.ai/mcp` is also supported as a verified path.
4. Confirm the connection with a minimal read-only query (such as listing recent meetings) before relying on it.

### 3. Other Workforce AIs (Codex and Claude)

1. Codex and Claude can connect to the same official remote MCP endpoint (`https://api.fathom.ai/mcp`) or another meeting tool's official remote MCP by following each tool's current official MCP documentation.
2. Always authenticate through the user's own account and subscription plan via official browser OAuth, never by pasting tokens in chat or falling back to a paid API key without prior authorization.
3. If Muse's environment cannot access the user's authenticated session, use the **local execution fallback** from the general rules above.

### 4. Mandatory Privacy and Read-Only Safeguards

- **Third-party data sensitivity**: Meetings, notes, and transcripts contain sensitive information that also involves other participants.
- **Explicit mandate and minimum scope**: Query a meeting MCP only when the user explicitly asks for it, and retrieve only the minimum data needed for the task.
- **Summarize instead of dumping transcripts**: Present concise summaries of the relevant points instead of pasting full transcripts into chat.
- **Never publish meeting content**: Never include meeting summaries, quotes, or transcript excerpts in a repository, commit, issue, pull request, or public artifact.
- **Confirm before external sharing**: Ask for explicit user confirmation before sharing any excerpt outside the current conversation.
- **Read-only boundary**: Do not promise or attempt write actions (creating, editing, or deleting records) in Fathom.
- **No secrets in chat**: Never ask for passwords, tokens, or manual authorization codes in chat; only the single-use `localhost` callback URL handoff described in subsection 1 is permitted when the MCP client runs in Muse's environment.
