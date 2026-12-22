# Muse Development Orchestrator

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25383187.svg)](https://doi.org/10.5281/zenodo.25383187)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![Mumu coding with headphones and a laptop](assets/mumu-coding.webp)

Read this in Portuguese: [README.pt-br.md](README.pt-br.md)

Turn your **Muse** into a disciplined software coordinator that uses **Hydrogen** to write code and routes review by a 1 to 5 complexity rating (one **Helium** reviewer for simpler tasks up to 3, and two independent **Neon** reviewers for complexity 4 or 5), verifies everything itself, and keeps safeguards intact before publishing, always using your own accounts and subscription plans.

## What This Is

This skill teaches your Muse how to run software tasks the same way a careful engineering lead does:

- **Muse** coordinates the work, checks everything itself, and keeps you informed in plain language.
- **Hydrogen** (via Antigravity) writes the code for all tasks (complexity 1 to 5) from one complete, clear brief (unless a project explicitly confirmed a different implementer mapping).
- **Helium** (via Antigravity, or a lightweight equivalent) reviews simpler tasks rated 1 to 3 in complexity in read-only mode, instead of calling the two Neon reviewers, so your quota is spent proportionally.
- **Two independent Neon reviewers** (via Antigravity) inspect complexity 4 or 5 changes (and any task that rises above 3 or where a project confirmed a stricter gate) in read-only mode, without seeing each other's notes, before anything is published or sent to you for final approval.

If you prefer, you can also use **Codex** or **Claude** as alternatives for writing or reviewing code, always through your own account and plan.

## What You Gain

- **No surprises in production**: Nothing is published unless Muse checks the changes itself and the task passes the review required for its complexity and the project's confirmed review gate (mandatory approval check), such as both Neon reviewers approving with zero High or Medium issues left open for complexity 4 or 5 or when that is the project's confirmed gate. The project's confirmed rules always prevail.
- **Quota spent proportionally (1 to 5 complexity rating)**: Hydrogen writes the code by default, and before or at the start of execution, it declares a complexity rating from 1 to 5 with a short justification. Tasks rated 1 to 3 get a light read-only review from one Helium reviewer (or a lightweight equivalent) without calling the two Neon reviewers, while Muse still checks the diff and tests itself. Tasks rated 4 or 5 get the full review with two independent Neon reviewers. When in doubt between 3 and 4, Muse rounds up to 4 (full two-Neon review). If a task grows past 3 during execution, review escalates from Helium to the two Neon reviewers before anything is presented or published. Publishing, merges, deploys, migrations, the new-project interview, and stricter confirmed project rules all stay intact, and a low rating never lowers a stricter gate that the project confirmed. The final report always shows the rating, justification, and review path used (including any escalation).
- **No surprise API bills**: Everything runs through your own subscription plan quota (Google/Antigravity, Codex, or Claude). Muse never switches to a paid API key without asking you first and telling you the cost.
- **Plain-language control**: Before you click "yes" on any approval card (to save, merge (combine changes into the main code), or deploy (publish live)), Muse explains what each changed file does and what it costs.
- **Clear boundaries**: Asking Muse for an idea or analysis never turns into unexpected code edits, and permission to publish applies only to that single task.
- **Honest demos and reports**: Muse always states upfront whether screenshots, demos, or reports show the real running system or a simulation, mock, or test harness—never making a simulation look like a real screen.
- **No guesswork on new projects**: Because an academic project and a real company project carry very different levels of responsibility, Muse never copies rules from one project to another and never infers a default gate or publish rule—not even publishing when two Neon reviewers approve. On first contact with any new project or repository (or if its saved notes were cleared to keep memory lean), Muse runs a complete interview with you to learn the repository and how far it can go: whether it is a company or academic project, which branch is the base branch, which branch is production, whether Muse can merge to production or not, where to open PRs, who reviews, who approves publication, and what the project's review gate is. During that initial read-only check, Muse also looks for any skills shipped inside the repository (for example, for Antigravity) and asks for your explicit "yes" before installing or following them, explaining what each skill does, where it would be installed, its scope, and any hooks or scripts found. The project's confirmed rules always prevail.
- **Controlled skill self-updates (nothing silent)**: Muse compares its local version or commit hash against the official repository (`https://github.com/felipe-cale/muse-development-orchestrator`) at least once every 7 days (when more than 7 days have passed since the last recorded check) and also before starting a new project or repository, even within those 7 days, recording only the last check date, local version, and update decision in local state (with no secrets). It never downloads or applies anything before your explicit "yes", beyond the version or hash lookup needed to detect and summarize the change. Whenever any change is detected (not only behavior or conducting-rule changes), Muse tells you that changes exist, summarizes what changed with the official source, and asks whether you want to update the orchestrator skill or not. It updates only with your explicit "yes", keeps the local version and records the decision and check date if you do not say "yes", preserves your local settings and confirmed project rules, and keeps working on the local version (with a warning) if the official source is unavailable.
- **Safe meeting context (optional)**: You can also connect read-only meeting tools like Fathom through MCP (a standard way to link external tools to your AI) with strict privacy rules: Muse only checks meetings when you ask, summarizes instead of pasting full transcripts, and never publishes meeting content to GitHub.

## What You Need Before Starting

- **Your Muse** (with custom skills support)
- **Your GitHub account** with the repositories you want Muse to work on
- **Your Google / Antigravity account and plan** (for Hydrogen, Helium, and Neon)
- *(Optional)* **Your Codex or Claude account and plan**, if you want to use them as alternatives
- *(Optional)* **Your meeting tool account (such as Fathom, version 3.0 or higher)**, if you want your AI to read meeting context through a read-only MCP connection

## Complete Guided Setup

Follow these steps to set up your Muse from scratch. Muse will verify each connection before telling you it is ready, and if any step gets stuck repeatedly, it will offer a practical alternative instead of repeating the same link.

### Step 1: Install the Skill in Your Muse

You can install the skill in two ways:

**Option A: Ask your Muse to install it for you**

Copy and paste this message to your Muse:

> Install the `muse-development-orchestrator` skill from `https://github.com/felipe-cale/muse-development-orchestrator` into my custom skills folder, and guide me step by step to connect my GitHub, connect Antigravity using my Google plan (no API key), configure Hydrogen as implementer, Helium as light reviewer for simple tasks, and two independent Neon reviewers, and save these role choices in your memory or notes.

**Option B: Copy the folder manually**

Download or clone this repository first, then copy the skill folder into your Muse custom skills directory:

```bash
git clone https://github.com/felipe-cale/muse-development-orchestrator.git
cp -r muse-development-orchestrator/skills/muse-development-orchestrator /path/to/your-muse/skills/muse-development-orchestrator
```

Once installed, Muse follows [SKILL.md](skills/muse-development-orchestrator/SKILL.md), [Connecting Tools](skills/muse-development-orchestrator/references/connecting-tools.md), and the templates in [templates/](skills/muse-development-orchestrator/templates/).

### Step 2: Connect Your GitHub to Muse

1. Authorize the GitHub connection in Muse and install the **Muse GitHub App** on your GitHub account, selecting only the repositories you want Muse to access.
2. Why Muse asks for these permissions:
   - **Code (read and write)**: To read your project, check changes, and push approved commits (saved code snapshots).
   - **Issues (read and write)**: To read task details and post updates when you ask.
   - **Pull requests (read and write)**: To open pull requests (proposals to add changes) and merge them after you approve.
3. **Verify, do not guess**: Ask Muse to check that it can actually see the repository before moving on.
4. **If saving or pushing fails due to permissions**: Check the Muse GitHub App installation and repository list on GitHub first before reconnecting. Never paste tokens, passwords, or keys into chat.
5. **Optional second GitHub connection (`gh` with Gemini)**: If the GitHub CLI (`gh`) is available in Muse's environment, Gemini can also use it as a second route alongside the Muse GitHub App. This expands the available tools to creating and managing repositories, opening and reviewing pull requests with comments, tracking issues, publishing releases, and checking CI runs. Sign-in uses the official GitHub device link in your browser (never a token in chat), and Muse always asks for your explicit approval before any public action, GitHub comment or review, or destructive operation.

### Step 3: Connect Antigravity Using Your Own Account and Plan

1. Have Muse install the **Antigravity CLI** (command-line tool) in its environment (or follow the official Antigravity setup instructions).
2. Sign in with **Google OAuth** (standard sign-in with your Google account, without sharing your password or API key) so Hydrogen, Helium, and Neon use your existing plan quota rather than a pay-per-token API.
3. Confirm with Muse that **no API key** is configured silently in the environment.
4. **Least-privilege permissions**: Muse proposes and applies `allow` and `deny` rules for you, restricting access to your project folder and blocking dangerous actions, and explains each rule in plain language before activating it. You do not need to edit any permission file yourself, and Muse never uses flags that skip permission checks.
5. Muse will use **Hydrogen** in edit mode to implement changes, **Helium** in strictly read-only mode to review simpler tasks (complexity 1 to 3), and **Neon** in strictly read-only mode in two separate sessions to review complex tasks (complexity 4 or 5, or stricter confirmed project gates).
6. **Install Impeccable for front-end design**: Once Antigravity is connected and verified, Muse also asks your permission to install the open-source **Impeccable** design skill (explaining what will be installed and where first), so your AI workforce follows structured design guidance whenever it builds or updates screens and interfaces.

### Step 4: Configure and Save Your Roles

Confirm your team setup with Muse and ask it to save these choices in its **memory or notes** so you do not have to repeat them:

| Role | Default Choice | Optional Alternatives | What It Does |
| --- | --- | --- | --- |
| Coordinator | Muse | None | Clarifies your request, checks work, manages reviews |
| Implementer (complexity 1 to 5) | Hydrogen (Antigravity) | Codex, Claude (standard implementer) | Writes scoped changes from one brief |
| Light Reviewer (complexity 1 to 3) | Helium (Antigravity) | Lightweight Codex or Claude model | Checks simpler changes in read-only mode (unless project rules require a stricter gate) |
| Reviewer 1 (complexity 4 or 5, or stricter project gate) | Neon (Antigravity) | Codex, Claude (stronger reviewer) | Checks code and tests in read-only mode |
| Reviewer 2 (complexity 4 or 5, or stricter project gate) | Neon (Antigravity, fresh session) | Codex, Claude (stronger reviewer) | Independent second check, blind to Reviewer 1 |

### Step 5: *(Optional)* Connect a Meeting Tool via MCP (Example: Fathom)

If you want your AI to consult context from your meetings without copying and pasting transcripts by hand, you can connect a meeting tool that offers an official remote MCP (a standard way to connect external tools to an AI). As a verified example, **Fathom** provides an official read-only MCP (`https://api.fathom.ai/mcp`), which may require an account compatible with Fathom 3.0 or higher.

1. **Sign in safely in your browser**: You always sign in on the service's official page (OAuth), using your own account. Never send passwords, tokens, or authorization codes in chat.
2. **Choose the path that matches your setup**:
   - **Antigravity CLI (in Muse's environment)**: Muse registers the official Fathom MCP with minimal permissions and starts the browser sign-in. Because the connection runs in Muse's environment instead of your own computer, your browser may show a `localhost` connection error right after you approve access; in that single case, you can copy the full page address and paste it once to Muse so it can finish signing in on its side (Muse uses that address once and never logs, saves, or repeats it).
   - **Antigravity App (on your computer)**: Open **Plugins**, go to the **Installed** tab, find **MCP Servers**, click **Authenticate** next to Fathom, and sign in in your browser. If a newly added server does not show up right away, refresh the list or reopen the app.
   - **Codex or Claude**: Connect the same official remote Fathom MCP (`https://api.fathom.ai/mcp`) following that tool's official documentation, always through your own account and plan.
3. **Verify before trusting**: Ask Muse to run a quick read-only check (such as listing your recent meetings) before considering the connection ready.
4. **Built-in privacy and read-only safeguards**:
   - Access to Fathom is **read-only** (your AI never edits or deletes anything there).
   - Because meetings involve other people too, Muse only checks meetings when you ask and only looks at what is needed for your task.
   - Muse summarizes the relevant points instead of dumping full transcripts, never publishes meeting content in repositories, issues, pull requests, or commits, and always asks for your confirmation before sharing any excerpt outside your conversation.

## What Day-to-Day Work Looks Like

1. **You ask in plain language**: Tell Muse what you want to change or explore.
2. **Muse confirms the plan and project rules first**: Muse tells you whether it will only analyze, prepare changes for review, or follow the project's confirmed publication flow, and states which plan quota it will use. When more than 7 days have passed since the last recorded check, and also before starting a new project or repository even within those 7 days, Muse checks the official skill repository for updates and records the check date locally without secrets. Nothing is silent and nothing is downloaded or applied before your explicit "yes" beyond the version or hash check needed to detect and summarize the change: whenever any change is detected (regardless of type), Muse tells you there were changes, presents a summary of what changed, asks whether you want to update the orchestrator skill or not, updates only with your explicit "yes", keeps the local version and records the decision and check date without an explicit "yes", preserves your local settings and project rules, and warns without blocking if the source is unreachable. On first contact with a project or repository (or if its rules are no longer in memory), Muse never assumes a default gate or publish rule and instead conducts a complete interview first (company vs. academic, base branch, production branch, whether merge to production is allowed, PR target, who reviews, who approves publication, and the review gate), with the project's confirmed rules prevailing. During that read-only inspection of the new repository, if the repository includes its own skills, Muse lists them (name, origin, purpose, proposed destination and scope, and any hooks or risks) and waits for your explicit "yes", inspects content and hooks before installing, verifies availability after reload when applicable, and records your decision and scope without secrets so it does not ask again unnecessarily (if the record is lost or recycled, it asks again without guessing).
3. **Hydrogen rates complexity and builds it**: Muse writes one complete handover so your quota is not wasted on back-and-forth messages. Hydrogen implements the change and, before or at the start of execution, declares a complexity rating from 1 to 5 with a short justification (rounding 3/4 doubts up to 4). If complexity climbs past 3 during execution, Hydrogen flags it so review escalates to the two Neon reviewers before presenting or publishing.
4. **Muse checks the work itself**: Regardless of the complexity rating, Muse inspects the diff, runs tests and builds (the step that packages the project to check it compiles) itself, and walks through the user experience from start to finish.
5. **Helium or two Neon reviewers check the work**: For simpler tasks (1 to 3), one Helium reviewer checks the work in read-only mode (unless a stricter confirmed project gate requires two Neon reviewers). For complexity 4 or 5, tasks that climbed past 3 during execution, or whenever a stricter confirmed project gate requires it, Neon 1 reviews first and Neon 2 reviews the same work in a separate session without seeing Neon 1's verdict. If anything High or Medium comes up (or if scope changes), Hydrogen fixes it and the required review runs again on the corrected final state.
6. **Clear updates while you wait**: For longer tasks, Muse sends progress updates that always start with what has **not** happened yet (for example: not committed, production untouched).
7. **Simple approval cards and clear final reports**: Before committing, merging, or deploying, Muse explains every changed file and any quota or cost impact before asking for your approval. If an approval card expires or goes unanswered, Muse stops right there and tells you what is missing, without trying to work around it. The final report always includes the complexity rating, short justification, and which review path was used (Helium light review, two-Neon full review, or any escalation).

## Repository Structure

```text
muse-development-orchestrator/
  README.md
  README.pt-br.md
  LICENSE
  CITATION.cff
  .zenodo.json
  assets/
    mumu-coding.webp
  skills/
    muse-development-orchestrator/
      SKILL.md
      references/
        connecting-tools.md
      templates/
        implementer-handover.md
        reviewer-prompt.md
        progress-report.md
        final-report.md
```

## Citation

If you use or adapt this methodology, please cite it using [CITATION.cff](CITATION.cff).

A Zenodo DOI is generated automatically when the repository owner connects this repository to Zenodo (using the metadata in [.zenodo.json](.zenodo.json)) and publishes a release. After publishing the first release, paste the generated DOI badge into the commented placeholder at the top of this file.

## License

Released under the [MIT License](LICENSE).
