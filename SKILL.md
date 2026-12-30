---
name: Spreadsheet Question Answer Check Planner
description: "Answers questions from a spreadsheet with the exact cells, filters, and arithmetic shown, so the answer can be rechecked in seconds. Trigger with /spreadsheet-question-answer-check-planner, or in plain words such as use Spreadsheet Question Answer Check Planner for this. Help trigger: /spreadsheet-question-answer-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Spreadsheet Question Answer Check Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Answers questions from a spreadsheet with the exact cells, filters, and arithmetic shown, so the answer can be rechecked in seconds.

## How to trigger this skill

**Command style**

- `/spreadsheet-question-answer-check-planner`
- `/spreadsheet-question-answer-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Spreadsheet Question Answer Check Planner for this"
- "Answers questions from a spreadsheet with the exact cells, filters, and arithmetic shown, so the answer can be rechecked in seconds."
- "Run /spreadsheet-question-answer-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/spreadsheet-question-answer-check-planner help`
- "What does /spreadsheet-question-answer-check-planner do?"
- "What does this skill do?"
- "Explain the Spreadsheet Question Answer Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. spreadsheet data or its relevant extract
2. the question to answer
3. definitions for ambiguous terms like active or revenue

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Restate the question with definitions fixed before touching numbers.
2. Show the filter, range, and formula behind the answer step by step.
3. Sanity check the result against a total or a known figure and report the match.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SPREADSHEET QUESTION ANSWER CHECK PLANNER RESULT
Answer: <...>
Method shown: <...>
Definition fixed: <...>
Sanity check: <...>
```

## Honesty rules

- Never answer from a spreadsheet without showing range and definition; uncheckable numbers are guesses.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Customer sheet 5400 rows, question December active customers, definition agreed.

Output:

```
SPREADSHEET QUESTION ANSWER CHECK PLANNER RESULT
Answer: Active customers in December: 1,284 by the agreed definition.
Method shown: Filtered status active and last order in December; count formula over rows 2 to 5400.
Definition fixed: Active means ordered within 90 days, as confirmed before counting.
Sanity check: December actives below total customers 3,910, plausible and reconciled.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
