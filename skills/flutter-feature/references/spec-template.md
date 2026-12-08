# Spec: <Feature name>

Status: draft | approved (date)

## Goal
One or two sentences: what the user can do after this feature ships, and why.

## Users and entry points
- Role(s):
- Opens from:

## Screens
For each screen:
### <Screen name> (`<route name>`)
- Purpose:
- Layout summary (top to bottom), with the existing widget used for each part:
- States: loading / empty / error / success: what each shows.

## Behavior
Numbered, in the order the user experiences it. Include preconditions, what happens while processing, success and failure.

## Data and updates
- API calls (endpoint, method, when they are called).
- How and when the screen updates (response, re-fetch, socket, push, pull-to-refresh).
- Other screens or badges that must update.

## Acceptance criteria
Each one testable and specific.
- **AC-1:** Given <state>, when <action>, then <result>.
- **AC-2:** …

## Interface contract
Tests and code must use exactly these names.
- **Model:** `<ModelName>` with fields `<name>: <type>` (+ JSON key if different).
- **Repository:** `<Name>RepositoryInterface` → methods with signatures.
- **Service:** `<Name>ServiceInterface` → methods with signatures.
- **Controller:** `<Name>Controller` → public fields (state) and methods.
- **Routes:** `RouteHelper.<name>` + arguments.
- **Widget Keys:** `Key('<feature>_<element>')` for every element a test or QA must find.
- **Translation keys:** `<key>`: English text.

## Decisions
Answers from the clarifying questions and assumptions with their source.
- D-1: <question> → <answer> (source: user / Figma / API / existing code)

## Out of scope
-
