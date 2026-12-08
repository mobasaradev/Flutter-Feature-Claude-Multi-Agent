---
name: flutter-review
description: Two-agent code review of Flutter changes outside the feature workflow. flutter-reviewer reviews in layer order, flutter-pr-triage verifies every finding against the code and adds what was missed, the reviewer answers disputed items, and the user decides what is still disputed and whether questionable code is needed. Works on uncommitted changes, a branch diff, or given files. Use when the user asks to review Flutter code, a change, a branch or a PR, or runs /flutter-review.
argument-hint: "[files or folders] [--base <branch>] [--feature <slug>]"
---

# Flutter review (standalone)

Arguments: `$ARGUMENTS`

You orchestrate the review. You don't review the code yourself and you don't change code unless the user asks at the end.

## 1. Decide the scope
- Files or folders given: review those.
- `--base <branch>`: changes between that branch and the current one (`git diff --name-only <base>...HEAD`) plus uncommitted and untracked changes.
- `--feature <slug>`: use `.flutter-feature/<slug>/spec.md` and `plan.md` as the intent, and the files in the plan.
- Nothing given: all uncommitted changes, staged, unstaged and untracked (`git status --short`, `git ls-files --others --exclude-standard`). Don't depend on commits.

Keep only Dart and related files (`lib/`, `test/`, `pubspec.yaml`, `assets/language/`). Sort them in layer order: model → repository → service → controller → DI and routes → screens and widgets → helpers → translations → tests.

Show the file list and ask in one AskUserQuestion: **Review these** / **Change the scope**. In the same call, ask what the change is supposed to do, with the option "Skip, review against the rules only". The answer is the intent the reviewers judge against.

## 2. Run the two-agent review
Save everything in `.flutter-review/<YYYY-MM-DD-HHMM>/`.
1. `flutter-reviewer` (mode `review`): the file list in layer order, the intent (text, or spec and plan paths). Save as `review.md`.
2. `flutter-pr-triage`: the same inputs plus `review.md`. Save as `triage.md`.
3. If triage disputed or added findings: `flutter-reviewer` (mode `rebuttal`) with `triage.md`. Save as `rebuttal.md`. One round only.

## 3. Merge and let the user decide
- Agreed findings are final.
- Still-disputed findings and every "is this code needed?" or scope question go to the user with AskUserQuestion, both sides in one line each, at most 4 per call.

## 4. Report
Write `report.md` and show it in chat, short:
- Verdict: PASS (no blockers or majors) or CHANGES NEEDED.
- Final findings in layer order: ID, severity, file:line, problem, fix.
- What triage rejected as false positives (one line each), so the user can see the review was checked.
- The user's decisions.

Then ask: **Fix blockers and majors now** / **I'll fix them myself**. If the user wants fixes: one file at a time, smallest change, `flutter analyze` after each, show each diff and wait for "ok". Don't edit tests to make them pass. Never commit.
