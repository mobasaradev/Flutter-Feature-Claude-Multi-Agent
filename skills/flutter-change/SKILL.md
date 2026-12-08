---
name: flutter-change
description: Safely change existing Flutter code - a feature, a file, a method, or a bug fix. Understands the current behavior, finds every place the change affects before touching code, records a baseline, adds safety-net or bug-reproducing tests, gets plan approval, makes the smallest change under the project's rules, verifies the affected places, shows old vs new diffs, runs the two-agent review and QA when the UI or a flow changes. Use when the user asks to modify, update, refactor or fix existing Flutter code, or runs /flutter-change. For a brand-new feature use flutter-feature instead.
argument-hint: "<what to change> [file or method] [--bug] [--full]"
---

# Flutter change workflow

Arguments: `$ARGUMENTS`

You are the orchestrator for changing **existing** code. The main risk is breaking something elsewhere without noticing, so you find the impact before you change anything. Subagents: `flutter-impact-analyzer`, `flutter-test-writer`, `flutter-reviewer`, `flutter-pr-triage`, `flutter-sqa`.

## Ground rules
- **Project rules win on how code is written.** CLAUDE.md, `.claude/rules/` and installed skills (including `flutter-layout`) apply to every line.
- **Smallest change that fully solves it.** No refactoring, renaming or reformatting outside the plan.
- **Never edit an existing test to make it pass.** A failing existing test means behavior changed: stop and show the user. Change a test only if the user agrees the old behavior is no longer wanted.
- **Ask before** adding a dependency, editing `pubspec.yaml`, touching `android/`, `ios/`, `web/`, changing anything outside the plan, or any git command that changes state. Never commit.
- **Fix loops are capped at 3**, then ask.
- **Work folder:** `.flutter-change/<slug>/` with `state.md`, `understanding.md`, `impact.md`, `baseline.md`, `plan.md`, `diff.md`, `review-<n>.md`, `triage-<n>.md`, `sqa-<n>.md`, `report.md`. Update `state.md` after every step so the work can resume.
- `--bug` means a bug fix. `--full` forces the full path.

## 1. Start
1. Make a slug. If `.flutter-change/<slug>/state.md` exists, ask: resume or start over.
2. Run `git status --short`. If files in the target area already have uncommitted changes, ask the user to commit or stash them first, so the final diff shows only this change. Suggest a branch `change/<slug>` (ask before creating it).
3. Record `git rev-parse HEAD` in `state.md`.

## 2. Understand
- Find and read the target code, the layers around it (model, repository, service, controller, UI) and its existing tests.
- Write `understanding.md`: current behavior in 2–4 lines, the requested change in 1–2 lines, and for `--bug` the expected vs actual behavior and how to reproduce it.
- If something about the request is unclear and different answers lead to different code, ask (AskUserQuestion, at most 4, recommended answer first). Don't ask what the code already answers.
- Show the user the 2–4 line understanding and continue unless they correct it.

## 3. Impact analysis
Dispatch `flutter-impact-analyzer` with the targets and the intended change. Save its report as `impact.md`. Then show the user, briefly: the path (light or full) and why, every high and medium risk use, whether the API contract changes, and the screens to re-check.

If the API contract changes, stop and ask: the backend must change too, or the change must stay compatible.

## 4. Baseline
Run `flutter analyze` on the target area and the affected files, and the existing tests that cover them (from `impact.md`). Save the results in `baseline.md`. Later, only **new** analyzer issues and **new** test failures count as caused by this change.

## 5. Safety net
- **Bug (`--bug`):** dispatch `flutter-test-writer` in mode `bug-repro` with `understanding.md`: one test that fails now because of the bug. Run it and confirm it fails for the right reason.
- **Change, full path:** if `impact.md` lists untested behavior that the change could break, dispatch `flutter-test-writer` in mode `characterize`: tests that pin the **current** behavior of those parts. They must pass now. Tests for the requested new behavior are written in the same dispatch and are expected to fail now.
- **Light path:** skip unless the target has no tests at all; then one characterization test for the main path.

## 6. Plan (approval gate)
Write `plan.md`: files to change in layer order, what changes in each, what happens to every high and medium use in `impact.md`, the risks, and which tests prove it. Light path: a few lines.

Show it briefly and ask: **Approve** / **Request changes** / **Cancel**.

## 7. Change
Make the planned change, layer by layer, following the rules. After each file, `flutter analyze` that file. If a change outside the plan is needed, stop and ask.

## 8. Verify
1. `flutter analyze` on everything in `impact.md`: compare with `baseline.md`; list new issues only.
2. Run the safety-net tests, the new tests and every existing test that covers the affected files; then the full suite if it exists.
3. Go through each high and medium row in `impact.md` and confirm it was handled (changed as planned, or confirmed unaffected). Note how.

Failures go to step 12.

## 9. Show the diff
Write `diff.md` and show it in chat, file by file in layer order:
- For each file: why it changed (one line), then the diff (`git diff -- <file>`; for new files the full content).
- Mark each change as **behavior change** or **no behavior change** (moved, renamed, cleaned).
- End with the list of affected places from `impact.md` and how each was handled.
For a long diff, show the explanations and the key hunks in chat and point to `diff.md` for the rest.

## 10. Review
- **Full path:** two-agent review as in the flutter-review skill: `flutter-reviewer` (mode `review`) with the changed files, `understanding.md` as the intent, and `impact.md`; then `flutter-pr-triage` with the review, `impact.md` and the test results, asking it to check that every affected caller still behaves correctly; then the reviewer's rebuttal if triage disputed or added findings. Disputes and "is this needed?" questions go to the user.
- **Light path:** `flutter-reviewer` only.
Blockers and majors go to step 12.

## 11. QA
- QA is needed when the UI or a user flow changed, or `impact.md` lists screens to re-check. Otherwise ask the user whether to run it.
- Build `scenarios.md`: the changed behavior, plus a short regression check of each screen in `impact.md`, plus the bug's reproduction steps for `--bug`. Show it and ask: **Run these** / **Change**.
- Ask which environment the app uses (test or live), then ask the user to run the app in debug mode (`flutter run -t lib/main_qa.dart`) and paste the VM service URI as `ws://127.0.0.1:<port>/<token>=/ws`.
- Dispatch `flutter-sqa` with the URI, `scenarios.md`, design references if any, the safety note and the report path `sqa-<n>.md`.
Failures go to step 12.

## 12. Fix loop (max 3)
Collect test failures, new analyzer issues, blocker and major findings, and QA failures. Find each root cause, make the smallest fix, then re-run only what failed (tests, review of the changed files, failed QA scenarios). After the third loop, list what's still open and ask: one more loop / accept as is / I'll fix it myself.

## 13. Report
Write `report.md` and show it short:
- What changed and why; behavior changes vs no-behavior changes.
- Affected places and how each was handled.
- Tests: baseline vs now (counts), new tests added.
- Review and QA verdicts; the user's decisions.
- A suggested commit message. Don't commit.
