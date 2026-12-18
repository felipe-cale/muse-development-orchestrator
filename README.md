# Muse Development Orchestrator for Muse

![Mumu coding with headphones and a laptop](assets/mumu-coding.webp)

Read this in Portuguese: [README.pt-br.md](README.pt-br.md)

<!-- Uncomment and add your Zenodo DOI badge after connecting this repository to Zenodo and publishing a release:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->

Turn your **Muse** into a disciplined software coordinator that delegates implementation to **Hydrogen**, verifies everything itself, and requires approval from two independent **Neon** reviewers before publishing, always using your own accounts and subscription plans.

## What This Is

This skill teaches your Muse how to run software tasks the same way a careful engineering lead does:

- **Muse** coordinates the work, checks everything itself, and keeps you informed in plain language.
- **Hydrogen** (via Antigravity) writes the code from one complete, clear brief.
- **Two independent Neon reviewers** (via Antigravity) inspect the finished work in read-only mode, without seeing each other's notes, before anything is published or sent to you for final approval.

If you prefer, you can also use **Codex** or **Claude** as alternatives for writing or reviewing code, always through your own account and plan.

## What You Gain

- **No surprises in production**: Nothing is published unless Muse checks the changes itself and both Neon reviewers approve with zero High or Medium issues left open.
- **No surprise API bills**: Everything runs through your own subscription plan quota (Google/Antigravity, Codex, or Claude). Muse never switches to a paid API key without asking you first and telling you the cost.
- **Plain-language control**: Before you click "yes" on any approval card (to save, merge (combine changes into the main code), or deploy (publish live)), Muse explains what each changed file does and what it costs.
- **Clear boundaries**: Asking Muse for an idea or analysis never turns into unexpected code edits, and permission to publish applies only to that single task.

## What You Need Before Starting

- **Your Muse** (with custom skills support)
- **Your GitHub account** with the repositories you want Muse to work on
- **Your Google / Antigravity account and plan** (for Hydrogen and Neon)
- *(Optional)* **Your Codex or Claude account and plan**, if you want to use them as alternatives

## Complete Guided Setup

Follow these steps to set up your Muse from scratch. Muse will verify each connection before telling you it is ready, and if any step gets stuck repeatedly, it will offer a practical alternative instead of repeating the same link.

### Step 1: Install the Skill in Your Muse

You can install the skill in two ways:

**Option A: Ask your Muse to install it for you**

Copy and paste this message to your Muse:

> Install the `muse-development-orchestrator` skill from `https://github.com/felipe-cale/muse-development-orchestrator` into my custom skills folder, and guide me step by step to connect my GitHub, connect Antigravity using my Google plan (no API key), configure Hydrogen as implementer and two independent Neon reviewers, and save these role choices in your memory or notes.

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
2. Sign in with **Google OAuth** (standard sign-in with your Google account, without sharing your password or API key) so Hydrogen and Neon use your existing plan quota rather than a pay-per-token API.
3. Confirm with Muse that **no API key** is configured silently in the environment.
4. **Least-privilege permissions**: Muse proposes and applies `allow` and `deny` rules for you, restricting access to your project folder and blocking dangerous actions, and explains each rule in plain language before activating it. You do not need to edit any permission file yourself, and Muse never uses flags that skip permission checks.
5. Muse will use **Hydrogen** in edit mode to implement changes, and **Neon** in strictly read-only mode in two separate sessions to review them.

### Step 4: Configure and Save Your Roles

Confirm your team setup with Muse and ask it to save these choices in its **memory or notes** so you do not have to repeat them:

| Role | Default Choice | Optional Alternatives | What It Does |
| --- | --- | --- | --- |
| Coordinator | Muse | None | Clarifies your request, checks work, manages reviews |
| Implementer | Hydrogen (Antigravity) | Codex, Claude | Writes the scoped changes from one brief |
| Reviewer 1 | Neon (Antigravity) | Codex, Claude | Checks code and tests in read-only mode |
| Reviewer 2 | Neon (Antigravity, fresh session) | Codex, Claude | Independent second check, blind to Reviewer 1 |

## What Day-to-Day Work Looks Like

1. **You ask in plain language**: Tell Muse what you want to change or explore.
2. **Muse confirms the plan first**: Muse tells you whether it will only analyze, prepare changes for review, or publish if both reviewers pass, and states which plan quota it will use.
3. **Hydrogen builds it**: Muse writes one complete handover and sends it to Hydrogen so your quota is not wasted on back-and-forth messages.
4. **Muse checks the work itself**: Before any review starts, Muse inspects the diff, runs tests and builds (the step that packages the project to check it compiles) itself, and walks through the user experience from start to finish.
5. **Two Neon reviewers check it independently**: Neon 1 reviews first. Then Neon 2 reviews the same work in a separate session without seeing Neon 1's verdict. If anything High or Medium comes up (or if scope changes), Hydrogen fixes it and review starts again.
6. **Clear updates while you wait**: For longer tasks, Muse sends progress updates that always start with what has **not** happened yet (for example: not committed, production untouched).
7. **Simple approval cards**: Before committing, merging, or deploying, Muse explains every changed file and any quota or cost impact before asking for your approval. If an approval card expires or goes unanswered, Muse stops right there and tells you what is missing, without trying to work around it.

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
