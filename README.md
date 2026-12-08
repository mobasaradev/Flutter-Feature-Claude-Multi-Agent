# **Flutter AI Agent Kit: Easy User Guide**

# **Overview**

This kit teaches Claude Code how to build Flutter features following your project's specific rules, review code using two independent AI agents, and run live quality assurance (QA) on your app. It is built around five core workflows plus custom project rules:

| Core Area | What is in the Kit | Why You Need It |
| :---- | :---- | :---- |
| **1\. Skill Creator** | `anthropic-skills:skill-creator` (built-in) | Creates new skills or updates old ones automatically without manual writing. |
| **2\. Two-Agent Code Review** | `/flutter-review` (`flutter-reviewer` \+ `flutter-pr-triage`) | One agent reviews the code, and a second agent verifies the findings in the actual codebase to remove false alarms and catch missed issues. |
| **3\. Feature Automation** | `/flutter-feature` | Takes a requirement from initial questions to specs, tests, planning, coding, review, and QA in one continuous workflow. |
| **4\. Layout Foundations** | `flutter-layout` | Enforces proper Flutter layouts (`Row`, `Column`, `Expanded`, `Wrap`) instead of rigid `Stack`, `Positioned`, or fixed widths, matching Figma auto-layout properly. |
| **5\. Visual & Live QA** | `/flutter-qa` (`flutter-sqa` \+ **Maestro MCP**) | Launches the app, taps buttons, types text, takes screenshots, and compares them against Figma designs. |
| **Project Rules** | `CLAUDE.md` \+ `.claude/rules/` | Ensures every piece of code follows your project's conventions, memory leak prevention, and layout standards. |

# **What is Included**

**The Golden Rule:** Keep your personal workflows global (`~/.claude/`), and keep project-specific rules inside your project folder (`<project>/.claude/`). Never duplicate the same file in both places, or you won't know which version is running.

## **Global Files (`~/.claude/` — Works across all projects)**

| File / Folder | Type | Purpose |
| :---- | :---- | :---- |
| `skills/flutter-feature/` | Skill (Manager) | Controls the entire feature workflow. Includes `references/` (`question-method.md`, `spec-template.md`, `test-guide.md`). |
| `skills/flutter-review/` | Skill | Runs a standalone two-agent code review. |
| `skills/flutter-qa/` | Skill | Runs standalone software and visual QA. |
| `skills/flutter-layout/` | Skill | Enforces UI layout widget rules; loads automatically when working on UI. |
| `agents/flutter-test-writer.md` | Subagent | Writes tests from specs *before* any feature code is written (only edits `test/`). |
| `agents/flutter-reviewer.md` | Subagent | Reviews code layer by layer (read-only). |
| `agents/flutter-pr-triage.md` | Subagent | Double-checks every review finding against the code and adds missed issues (read-only). |
| `agents/flutter-sqa.md` | Subagent | Verifies acceptance criteria and runs live tests via Maestro (does not edit app code). |
| **Maestro MCP Server** | MCP (User Scope) | Connects to your running app or emulator to tap, type, scroll, and take screenshots. |

## **Project Files (`<project>/` — Specific to each project)**

| File / Folder | Purpose |
| :---- | :---- |
| `CLAUDE.md` | Defines the project identity, tech stack, folder structure, and core rules. Always loaded. |
| `.claude/rules/general.md` | General DOs, DON'Ts, and security guidelines. Always loaded. |
| `.claude/rules/memory-leaks.md` | Enforces proper `dispose`, `onClose`, `mounted`, and listener cleanup on all `.dart` files. |
| `.claude/rules/ui-widgets.md`, `controllers.md`, `data-layer.md`, `localization.md` | Context-specific rules that load only when you open files in those respective folders. |
| `.claude/skills/` (14 official skills) | Official Flutter/Dart team skills for testing, layout fixes, responsiveness, and static analysis. |
| `.claude/settings.json` | Configures project permissions. |

*Note: While working, the kit creates three temporary folders: `.flutter-feature/<feature>/`, `.flutter-review/<time>/`, and `.flutter-qa/<time>/`. Add all three to your `.gitignore` if you don't want to share them with your team.*

# **How It Works**

Claude Code does not read everything at once—it loads context only when needed. This saves memory and keeps the AI focused on the exact rules relevant to the task at hand.

| Layer | When It Loads | What It Does |
| :---- | :---- | :---- |
| `CLAUDE.md` & `general.md` | At the start of every session | Sets the project stack and core guidelines. |
| Path-specific rules (`paths:`) | When opening matching files (e.g., opening a controller loads `controllers.md`) | Applies rules specific to that layer. |
| **Skills** | When you type `/name` or your request matches a skill's description | Provides step-by-step instructions on how to execute a workflow. |
| **Subagents** | When called by a skill or directly by you | Runs a specialized task in an isolated context and returns a report. |
| **Maestro MCP** | When SQA connects to an emulator/device | Automates tapping, typing, and inspecting the live UI. |

**Why you need both Skills and Subagents:** Subagents cannot stop mid-task to ask you questions, nor can one subagent call another. A **Skill** acts as the manager—it asks you questions, pauses at approval gates, and calls subagents in the right order. **Subagents** act as fresh pairs of eyes—an AI reviewing its own code misses mistakes, so separate agents handle testing, reviewing, and QA.

## **Subagent Permissions & Limits**

| Agent | Can Read | Can Write | Special Restrictions |
| :---- | :---- | :---- | :---- |
| `flutter-test-writer` | Yes | Only test/ and test plans | Cannot see new feature code or add packages. |
| `flutter-reviewer` | Yes | No | Can only use Bash for `git diff` and `flutter analyze`. |
| `flutter-pr-triage` | Yes | No | Never blindly trusts a review; requires code proof. |
| `flutter-sqa` | Yes | Only its own QA report | Automatically skips actions that spend real money or alter live data. |

# **Setup Guide**

## **Step A: One-Time Machine Setup**

* **Install the kit:** `unzip -o flutter-feature-kit.zip -d ~/.claude`  
* **Install Maestro & Maestro MCP:** Install the Maestro CLI and ensure `maestro` is available in your system `PATH`.  
* **Add Maestro MCP to Claude Code:** `claude mcp add -s user --transport stdio maestro -- maestro mcp` *(Maestro's built-in command exposes device controls and UI inspection directly to AI agents via MCP).*  
* **Verify:** Restart Claude Code and check `/agents` (4 agents), `/skills` (4 flutter skills), and `/mcp` (`maestro` connected).

## **Step B: Per-Project Setup (Run once in every Flutter project)**

Run all commands in your project's root folder (where `pubspec.yaml` is located).

### **1\. Create a Separate Branch**

Keep your `main` branch clean while setting up configuration files:

* `git status` (Commit or stash any pending changes first)  
* `git checkout -b local/ai-setup`  
* *Verify:* Running `git branch` should show `* local/ai-setup`.

### **2\. Install Official Flutter & Dart Skills**

Copy pre-configured skills from an existing project (like `6amMart-User-App`):

* `mkdir -p .claude`  
* `cp -R ~/path/to/6amMart-User-App/.claude/skills .claude/`  
* *Or download fresh versions:*  
  * `npx skills add flutter/agent-plugins --skill '*' --agent universal`  
  * `npx skills add dart-lang/skills --skill '*' --agent universal`  
  * `mkdir -p .claude/skills && mv .agents/skills/* .claude/skills/ && rm -rf .agents`  
* *(Delete extra skills not needed by your project—especially `flutter-apply-architecture-best-practices`, `flutter-setup-declarative-routing`, `flutter-setup-localization`, and `flutter-use-http-package`, as they may conflict with your existing architecture or HTTP client.)*  
* *Verify:* `ls .claude/skills` should show 14 skill folders.

### **3\. Generate `CLAUDE.md` and Project Rules**

Every project uses different names for classes, folders, and helpers. Open Claude Code in your project root and run the **Rule Generation Prompt** (found in the "Prompts" section below). It will:

* Read your project without making changes.  
* Show you a table mapping concepts to your project's exact names (API client, route helpers, dimensions, etc.) for your approval.  
* Generate `CLAUDE.md` and the `.claude/rules/` files.

### **4\. Prepare Your App for Live QA with Maestro**

Unlike tools that require modifying your app code or adding debug packages, **Maestro tests your app from the outside** using the standard accessibility/UI layer.

* **No code changes needed:** You do **not** need to add any packages to `pubspec.yaml` or create a separate `main_qa.dart` file.  
* **Verify:** Launch your app on an Android emulator, physical Android device, or iOS simulator (`flutter run`), or have your `.apk` / `.app` build ready. Ensure `maestro test` or `maestro studio` can see the running device.

### **5\. Exclude Working Folders from Git**

Add these lines to the bottom of your `.gitignore`:

* `.flutter-feature/`  
* `.flutter-review/`  
* `.flutter-qa/`

### **6\. Verify the Setup**

Start a new Claude Code session in your project folder and run:

| Command | Expected Output |
| :---- | :---- |
| `/memory` | `CLAUDE.md` and `general.md` are loaded |
| `/skills` | 14 official skills \+ `flutter-feature`, `flutter-review`, `flutter-qa`, `flutter-layout` |
| `/agents` | `flutter-test-writer`, `flutter-reviewer`, `flutter-pr-triage`, `flutter-sqa` |
| `/mcp` | `maestro` connected |

*What to commit:* You can commit `CLAUDE.md` and `.claude/` if your team wants to share the setup.

# **Full Feature Workflow: /flutter-feature**

This workflow pauses at 3 approval gates (Spec, Test, Plan) so you stay in control, while automating everything else. Start with:  
`/flutter-feature Add "Add Fund" feature to Wallet. Figma: <link>. API: POST /api/v1/wallet/add-fund, response JSON below: ...`

All generated files are saved inside `.flutter-feature/<feature-name>/`.

* **Step 0 — Start:** Creates a feature folder, checks for unfinished work, and asks permission to create a `feature/<name>` git branch. *(Creates `state.md`, `audit.md`)*  
* **Step 1 — Gather Inputs:** Reads your prompt, fetches Figma frames via Figma MCP, inspects screenshots, and checks API specs. *(Creates `inputs.md`)*  
* **Step 2 — Analysis (No Coding):** Finds the closest existing feature in your codebase, maps Figma elements to existing vs. new widgets, and spots mismatches between the design and API.  
* **Step 3 — Clarifying Questions:** Asks targeted questions *only* where behavior is ambiguous (e.g., missing error states or tap actions), offering 2–4 options with recommendations. You answer in `questions-1.md` and type `"done"`.  
* **Step 4 — Specification (Gate 1):** Writes `spec.md` with clear Acceptance Criteria (AC) and interface contracts (class names, methods, routes, widget keys/accessibility labels). **Review and approve before continuing.**  
* **Step 5 — Write Tests (Gate 2):** `flutter-test-writer` writes unit and widget tests based on the spec *before* feature code exists, and flags scenarios for live QA. **Review `test-plan.md` and approve.**  
* **Step 6 — Implementation Plan (Gate 3):** Creates `plan.md` detailing which files to create/edit in layer order (`model → repository → service → controller → DI → route → screen/widget → translation`). **Final approval before coding starts.**  
* **Step 7 — Write Code:** Implements the feature layer-by-layer following `CLAUDE.md` and `.claude/rules/`, running `flutter analyze` after each layer.  
* **Step 8 — Run Tests:** Runs the new feature tests and the existing test suite to ensure nothing broke. Never alters tests just to make them pass.  
* **Step 9 — Two-Agent Code Review:**  
  * `flutter-reviewer` scans the code layer-by-layer and lists issues (`blocker`, `major`, `minor`).  
  * `flutter-pr-triage` verifies every issue in the code (marking them `confirmed`, `false positive`, or `needs human`) and adds anything missed.  
  * You resolve any remaining disagreements. Blockers and majors go to Step 11\. *(Creates `review-1.md`, `triage-1.md`)*  
* **Step 10 — Software & Live QA (`flutter-sqa`):**  
  * **Part 1 (Traceability):** Checks that every Acceptance Criterion has a passing test covering both happy paths and error cases.  
  * **Part 2 (Live QA via Maestro):** Connects to your running emulator/device via Maestro MCP, runs YAML test flows or live UI actions, taps and types using visible text or semantic identifiers, captures screenshots at key states (initial, loading, success, error), checks for red error screens or yellow/black overflow banners, and compares visuals against Figma. Skips actions involving real money or live orders.  
  * **Sign-off:** Issues `SIGNED OFF` if there are no gaps, test failures, or major UI mismatches; otherwise sends issues to Step 11\. *(Creates `sqa-1.md`)*  
* **Step 11 — Fix Loop (Max 3 Tries):** Diagnoses root causes for any failed tests, review blockers, or QA issues, applies minimal fixes, and re-runs only the affected checks.  
* **Step 12 — Final Report:** Summarizes AC status, changed files, test counts, QA results, and a suggested commit message in `report.md`. **You review `git diff` and commit manually.**

# **Standalone Commands & Subagents**

You don't have to build a full feature to use these tools. You can run reviews, QA, and tests independently:

| When You Need To... | Use This |
| :---- | :---- |
| Build a complete feature from start to finish | `/flutter-feature` |
| Review uncommitted code, a PR, or a specific folder | `/flutter-review` |
| Quickly review a small piece of code mid-task | `flutter-reviewer` agent |
| Verify if someone's PR review comments are valid | `flutter-pr-triage` agent |
| Run full screen/flow visual QA against Figma before release | `/flutter-qa` |
| Quickly test a single screen on a running emulator/device | `flutter-sqa` agent |
| Add unit/widget tests to existing legacy code | `flutter-test-writer` agent |

## **Running `/flutter-review`**

* `/flutter-review` — Reviews all uncommitted changes.  
* `/flutter-review lib/features/wallet` — Reviews a specific folder or file.  
* `/flutter-review --base develop` — Compares your current branch against `develop`.  
* `/flutter-review --feature add-fund` — Reviews a feature against its `spec.md`.

## **Running `/flutter-qa`**

* `/flutter-qa wallet screen <figma link>` — Finds the screen in code, generates test scenarios, asks if you are on a test or live server, runs Maestro on your active device/emulator, and reports visual or functional bugs.  
* `/flutter-qa --feature add-fund` — Runs QA against a specific feature's spec.

## **Calling Subagents Directly**

Because subagents cannot ask follow-up questions, include all necessary context in your prompt:

* **Review a folder:** `Use the flutter-reviewer agent to review lib/features/order/. The change should: <1-line summary>`  
* **Verify PR comments:** `Use the flutter-pr-triage agent to verify these review comments on lib/features/order/: 1. <comment> 2. <comment>`  
* **Run Live QA via Maestro:** `Use the flutter-sqa agent. Device: Android emulator (emulator-5554). Check: wallet screen, add fund with empty amount, invalid amount, double tap. Design: <screenshot path>. Environment: test server, safe to submit.`  
* **Write tests for existing code:** `Use the flutter-test-writer agent to write tests for lib/features/wallet/controllers/wallet_controller.dart. Expected behavior: <summary>`

# **Modifying Existing Code & Bug Fixes: `/flutter-change`**

Use `/flutter-change` when updating an existing feature or fixing a bug. Before touching code, it runs an **impact analysis** to see what other screens, controllers, or widgets depend on the code you are changing.

* `/flutter-change Only show the cancel button on Order details when status is "pending"`  
* `/flutter-change --bug Cart does not remove item when quantity reaches 0`

## **Pipeline Paths**

* **Fast Path vs. Full Path:** If a change touches 2 or fewer files, has no external callers, and doesn't modify UI, models, APIs, shared widgets, or payment/status logic, it uses a lightweight review. Otherwise, it runs the full 13-step safety pipeline (baseline checks, safety-net tests, impact analysis, two-agent review, and Maestro QA).  
* **Check Impact Anytime:** `Use the flutter-impact-analyzer agent: what would changing <method/class> to <new behavior> affect?`

# **Live QA with Maestro**

**Maestro** is an open-source UI testing framework for Android, iOS, and Web that interacts with your app just like a real user. Because it operates externally through the device's accessibility and view hierarchy, it works seamlessly on standard debug or release builds without adding extra packages or custom entry files to your Flutter codebase