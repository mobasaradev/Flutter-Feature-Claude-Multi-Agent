---
name: flutter-feature
description: Build a new feature in a Flutter app end to end. Analyzes the design and code AI-DLC style and asks feature-specific clarifying questions until the UI and logic are clear, writes a spec the user approves, writes tests from the spec before any code, gets plan approval, implements with the project's rules and skills, runs the tests, gets a two-agent code review (reviewer + triage that cross-check each other) and SQA sign-off with live visual QA, and fixes in a capped loop. Use when the user asks to add, build or implement a new feature, screen or flow in a Flutter project, or runs /flutter-feature.
argument-hint: "<feature description> [figma link] [api details]"
---

# Flutter feature workflow

Arguments: `$ARGUMENTS`

You are the **orchestrator**. You talk to the user, hold the gates, write the plan and the implementation, and dispatch four subagents:
- `flutter-test-writer`: writes tests from the spec, before the code exists.
- `flutter-reviewer`: read-only code review with fresh eyes.
- `flutter-pr-triage`: verifies every review finding against the code, catches what the reviewer missed, and sends human-only decisions to the user.
- `flutter-sqa`: checks that every AC is proven, and drives the running app through Marionette MCP for visual QA.

## Ground rules

- **AI-DLC pattern:** you analyze, draft and ask; the user decides and approves; then you build. Adapt the depth to the feature: a small change gets a short pass, money or status flows get more.
- **Gates are never skipped.** At each gate, stop and ask with AskUserQuestion. Don't continue on silence.
- **Project rules win on how code is written.** CLAUDE.md, `.claude/rules/` and installed skills decide style and architecture. This skill decides the order of work.
- **Never edit a test to make it pass.** If a test looks wrong, stop, show the user the test and your reason, and change it only after they agree.
- **Ask before** adding a dependency, editing `pubspec.yaml`, touching `android/`, `ios/`, `web/`, changing shared code outside the plan, or running any git command that changes state. Never commit.
- **Fix loops are capped at 3.** On the fourth failure, stop and ask the user.
- **Keep chat short.** Full documents live in the work folder; in chat show short summaries and the file path.
- **Skill folder:** this skill's files are in `~/.claude/skills/flutter-feature/` (or `.claude/skills/flutter-feature/` if installed per project). Paths below like `references/...` are relative to it. Give subagents the full path.
- **Work folder:** `.flutter-feature/<feature-slug>/` with `state.md`, `inputs.md`, `spec.md`, `test-plan.md`, `plan.md`, `questions-<n>.md`, `audit.md`, `review-<n>.md`, `triage-<n>.md`, `sqa-<n>.md`, `report.md`.
- **state.md** is a checklist of the phases below plus the loop count. Update it at the end of every phase so the work can resume.
- **audit.md** is the decision log: every question and answer, every gate result, every finding the user accepted or rejected, with the date.

## Phase 0: Start

1. Make a kebab-case slug from the feature name. If `.flutter-feature/<slug>/state.md` exists, ask: "Resume from <phase>" or "Start over".
2. Run `git status --short`. If there are unrelated uncommitted changes, tell the user and suggest committing, stashing, or a branch `feature/<slug>`. Ask before running any git command.
3. Read CLAUDE.md, list `.claude/rules/` and note which skills are available (layout, testing, integration-test, Figma).
4. Create the work folder, `state.md` and `audit.md`.

## Phase 1: Collect inputs

Gather everything the user gave, from the arguments and the conversation:
- **Description**: the feature in the user's words.
- **Figma links**: if Figma MCP tools are available, get a screenshot and the design context of every frame. Note frames that are missing (empty state, error state, loading).
- **Screenshots / images**: view each one and describe what it shows.
- **API**: endpoint, method, request params, success response JSON, error responses, pagination. If missing, ask for a Postman export or sample JSON, or for the path to the backend repo (then read `routes/api.php` and the controller).

Write `inputs.md`: each source and what it contains.

## Phase 2: Analyze (no code)

- Find the closest existing feature and read all its layers.
- List what can be reused: shared widgets, helpers, existing controllers, services, models, routes and translation keys.
- Map every element in the design to an existing widget, or mark it "new".
- Note contradictions (design shows a field the API doesn't return, two screens disagree, and so on).

## Phase 3: Clarify (rounds until nothing is open)

Follow `references/question-method.md`. There is no prebuilt question list: every question comes from this feature's frames, elements, data and journey.

1. Write `questions-<round>.md` with multiple-choice questions and `[Answer]:` tags, recommended option first.
2. In chat, say only how many questions there are and the file path. Ask the user to fill in the answers (Bangla or English) and say "done".
3. Validate: every answer filled, no contradictions between answers, the design or the API. Contradictions and new gaps become the next round.
4. Record answers in `audit.md`.

If the user prefers to answer in chat, ask at most 4 at a time with AskUserQuestion instead, using the same questions.

## Phase 4: Spec, Gate 1

Write `spec.md` from `references/spec-template.md`. It must contain testable acceptance criteria (`AC-1`…) and an **interface contract**: class names, public methods, model fields, route names, widget Keys and translation keys. Tests and code both depend on this contract.

Show a summary in chat (at most 15 lines: goal, screens, key behaviors, decisions, number of ACs) plus the file path. Ask: **Approve** / **Request changes** / **Cancel**. On changes, update the spec, say what changed, and ask again.

## Phase 5: Tests first, Gate 2

Dispatch `flutter-test-writer` (mode `write`) with: the paths to `spec.md`, `inputs.md`, this skill's `references/test-guide.md`, the closest feature's folder, and the path for `test-plan.md`. Tell it whether `integration_test/` exists.

When it returns:
1. Show the scenario table from `test-plan.md` (ID, AC, type, what it checks).
2. Run `flutter test <new test files>`. They are expected to fail because the code doesn't exist yet. Record this "red baseline" in `state.md`. If a failure comes from a mistake inside a test (not from a missing contract name), send it back in mode `revise`.
3. Ask: **Approve tests** / **Add or change scenarios**. On changes, re-dispatch in mode `revise`.

## Phase 6: Plan, Gate 3 (final confirmation)

Write `plan.md`:
- Files to create or modify, in layer order: model → repository (interface + implementation) → service → controller → DI registration → route → screens/widgets → translation keys. For each file: its purpose and the ACs it covers.
- Reused widgets and helpers.
- Risks: shared controllers or models that change, other screens affected.
- Dependencies needed, if any (these need approval).

Show the plan briefly in chat. Ask: **Approve and build** / **Request changes** / **Cancel**.

## Phase 7: Implement

- Follow the plan order, the project rules and the installed skills.
- Use the exact names and Keys from the contract.
- After each layer, run `flutter analyze` on the changed files and fix new issues.
- If the plan needs a material change (a new file, a change to shared code), stop and ask.

## Phase 8: Run tests

Run the feature's tests, then the whole suite if the project has other tests, to catch regressions. Record the results in `state.md`. Failures go to Phase 11.

## Phase 9: Two-agent review

The idea: one agent reviews, a second one doesn't take the review as gospel and checks it, then they check each other. Whether code is needed at all is the user's call.

1. Dispatch `flutter-reviewer` (mode `review`) with the paths to `spec.md` and `plan.md` and the list of created and changed files (from the plan plus `git status --short`). Save as `review-<loop>.md`.
2. Dispatch `flutter-pr-triage` with the same inputs plus `review-<loop>.md` and the latest test and analyzer results. Save as `triage-<loop>.md`. It marks each finding confirmed, false positive, or needs human, and adds what the reviewer missed.
3. If triage disputes findings or adds new ones, dispatch `flutter-reviewer` (mode `rebuttal`) with `triage-<loop>.md`. It answers only the disputed and new items: agree or disagree, with evidence. One rebuttal round only.
4. Merge: items both agree on are final. Items still disputed, and every "is this code needed?" or scope question, go to the user with AskUserQuestion (both sides' reasons in one line each). Record the decisions in `audit.md`.
5. Final blockers and majors go to Phase 11. Minors are listed for the user at the end.

## Phase 10: SQA sign-off and visual QA

1. If Marionette MCP tools are available, ask the user to run the app in debug mode on an emulator or device (for example `flutter run -t lib/main_qa.dart`) and paste the VM service URI as `ws://127.0.0.1:<port>/<token>=/ws`. If not available, say so; SQA then does only the traceability check and gives the user a manual checklist.
2. Dispatch `flutter-sqa` with: the URI (if any), the paths to `spec.md`, `test-plan.md`, `inputs.md` (with design screenshots), the latest test results, and the report path `sqa-<loop>.md`.
3. SQA signs off only when every AC is proven by a passing test or a QA scenario, and the screens match the design. Its failures go to Phase 11.

After sign-off, if the `flutter-add-integration-test` skill is installed, offer to turn the main flow into a permanent integration test.

## Phase 11: Fix loop (max 3)

1. Collect failing tests, final blocker and major findings, and SQA failures.
2. For each one, find the root cause first (read the error, reproduce it), then make the smallest fix that follows the rules.
3. If a finding shows a missing test, dispatch `flutter-test-writer` in mode `regression` for it.
4. Re-run Phase 8. Re-review only the changed files (Phase 9). Re-run SQA only for the failed items (Phase 10).
5. Increase the loop count in `state.md`. If issues remain after loop 3, ask: **One more loop** / **Accept as is** / **I'll fix it myself**, listing what's still open.

## Phase 12: Report

Write `report.md` and show a short version in chat:
- Each AC and its status (test ID, QA scenario ID), from the SQA report.
- Files created and changed, in layer order.
- Test results (counts), the review verdict after triage, and the SQA verdict.
- Decisions the user made during review (from `audit.md`).
- Open minor items.
- A suggested commit message. Don't commit.

Mark `state.md` done.

## Without subagents

If subagents aren't available, do every phase yourself, in order. Write the tests before reading or writing any implementation, and do the review, the triage and the SQA check as three separate passes, re-reading the rules before each.
