---
name: flutter-qa
description: Standalone SQA and live visual QA for a Flutter app outside the feature workflow. Builds the test scenarios with the user, then flutter-sqa drives the running debug app through Marionette MCP, compares the screens with the design and, when there is a spec or acceptance list, checks every item is proven. Use when the user asks to QA, test, check the UI of, or sign off a screen, flow or feature in the running app, or runs /flutter-qa.
argument-hint: "[screen, flow or feature] [figma link] [--feature <slug>]"
---

# Flutter QA (standalone)

Arguments: `$ARGUMENTS`

You prepare the QA run and hand it to `flutter-sqa`. You don't change code.

## 1. What to test
- `--feature <slug>`: use `.flutter-feature/<slug>/spec.md`, `test-plan.md` and `inputs.md`. SQA does the traceability check and live QA.
- Otherwise, from the user's request, find the screens and flows involved in the code (routes, screens, controllers) and any design they gave (Figma link: get the frames' screenshots if Figma MCP is available; screenshots: view them).

## 2. Build the scenarios
Write `scenarios.md` in `.flutter-qa/<YYYY-MM-DD-HHMM>/`: for each flow, a short ID (Q-1…), the starting screen, the steps, the expected result, and the design frame to compare with. Include what a careless user would do on these screens: empty submit, invalid input, double tap, back during loading.

Base the expected results on the design, the user's description and the code's actual intent. If something's expected behavior is unclear, ask the user; don't guess.

Show the scenario list in chat and ask: **Run these** / **Add or change**.

## 3. Safety
Ask which environment the app is connected to. If it's live or production data, tell SQA to skip anything that spends money, places real orders, messages real users or changes live data. Prefer a test account or test server.

## 4. Connect
Ask the user to run the app in debug mode on an emulator or device (for example `flutter run -t lib/main_qa.dart`) and paste the VM service URI as `ws://127.0.0.1:<port>/<token>=/ws`. If Marionette MCP isn't available, say so and give the user the scenarios as a manual checklist.

## 5. Run SQA
Dispatch `flutter-sqa` with: the URI, `scenarios.md` (or the feature's `test-plan.md` and `spec.md`), the design references, the safety note, and the report path `sqa.md`.

## 6. Report
Show the verdict and the failed scenarios with their steps to reproduce, and the visual differences from the design. Ask whether to fix them now (one at a time, with diffs) or leave them to the user.
