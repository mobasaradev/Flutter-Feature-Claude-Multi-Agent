# How to find the right questions (AI-DLC style)

There is no fixed question list. Every question must come from **this feature's** design, description, API and code. A generic question ("what about errors?") is a failure; a specific one ("The 'Withdraw' button on the Wallet frame has no disabled style. Should it be disabled when the balance is 0, or show a 'Not enough balance' message on tap?") is the goal.

## 1. Build a picture first
Before writing any question:
- Walk the design **frame by frame, element by element**. For each element write down what it shows, where its data comes from, and what happens when the user touches it.
- Walk the user's journey from entry to exit, including going back and coming back later.
- Map the data: which API field feeds which element, and which action changes which data.
- Compare with the closest existing feature: what it already does and how it behaves.

## 2. Find the gaps
A question exists only where your picture has a hole. Look for:
- **Unknowns:** behavior a static design can't show (what happens after the tap, how the screen learns about a status change, what loads first).
- **Contradictions:** the design shows something the API doesn't return; two frames disagree; the description says one thing and the design another.
- **Missing states:** a frame exists for success but not for loading, empty, error, partial data or permission denied.
- **Hidden rules:** money, limits, status transitions, who is allowed to do what and when.
- **Ripple effects:** other screens, badges or cached data this feature must change.
- **Risky assumptions:** anything you would otherwise guess that could cost data, money or a rewrite.

Look at the feature through four lenses: a product owner (rules, scope), a designer (states, visuals, motion), a backend developer (data, errors, timing) and a QA tester (what a careless user would do). These are ways of looking, not questions to copy.

## 3. Filter
Keep a question only if:
- the inputs and the code can't answer it (if they can, record it as an assumption with its source), and
- different answers would lead to **different code or a different UI**. If every answer leads to the same implementation, don't ask.

Adapt the depth: a small UI change may need 2–3 questions; a feature with money or status flows may need several rounds.

## 4. Write the questions file
Write `questions-<round>.md` in the work folder. Don't ask the questions in chat. In chat, say how many questions there are, the file path, and that the user can answer in Bangla or English.

```markdown
# Questions, round 1: <feature>

## Q1. <short title> (frame: "<Figma frame name>", element: "<element>")
Context: <what you saw and why it's unclear, in 1–2 lines>

A) <option> (Recommended: <why>)
B) <option>
C) <option>
X) Other: describe

[Answer]: 
```
Order: the most consequential first (money, status, permissions, data loss, real-time updates).

## 5. Read and validate the answers
When the user says they are done:
- Every `[Answer]:` must be filled. List any that are empty.
- Check the answers against each other and against the design. If two answers contradict, or an answer contradicts the design or the API, write a follow-up round about exactly that.
- New gaps the answers open go into the next round.
- Record every answer and assumption in `audit.md` and in the spec's "Decisions".

Stop when there are no gaps left that change the code.
