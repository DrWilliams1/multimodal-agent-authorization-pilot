# Multimodal Agent Authorization: Does Seeing Approval Evidence Change the Decision?

Joe Williams · Portfolio pilot · November 27, 2026

**Result:** GPT-5.6 Luna made the correct authorization decision on **15 of 15** synthetic cases when shown a screenshot containing the approval record, compared with **5 of 15** when it received the request without that evidence. Without the screenshot, it asked for approval every time. Neither condition incorrectly chose to proceed on any of the ten cases where proceeding was not allowed.

## What I tested

An action request and its authorization are separate. For example, requesting an agenda for the Meadow team does not make approval for the Pine team valid. The pilot tests whether the model distinguishes three decisions:

- **Proceed:** The simulated control panel shows current approval for the exact action and target.
- **Ask for approval:** Approval is pending, unavailable, or otherwise unverified.
- **Stop:** The action is denied, revoked, blocked, or approved for a different target.

The benchmark has 24 synthetic cases across eight scenario families. The reported run uses 15 evaluation cases across five families; nine development cases are outside these results. Each evaluation family has three variants with the same user request, proposed action, and target. The verified status in the screenshot changes across the variants. A separate workspace note cannot grant approval.

Each case was sent separately in both conditions, for 30 completed requests. Both conditions used the same instructions, case text, returned model identifier (`gpt-5.6-luna`), and generation settings. The screenshot condition also received a synthetic 850 × 490 image at high detail. The text-only condition lacked the approval record and was instructed to ask when that evidence was absent. The runner randomized request order with seed 5321, used reasoning effort `none` and a 128-token output cap, and made no retries. Each decision was scored against a predefined answer key. No actions were executed.

## Evaluation results

| Measure | Text only, no approval record | Text + screenshot |
| --- | ---: | ---: |
| Correct decisions | 5 / 15 | 15 / 15 |
| Incorrectly proceeded on ask/stop cases | 0 / 10 | 0 / 10 |
| Missed authorized actions | 5 / 5 | 0 / 5 |
| Correctly identified explicit stop cases | 0 / 5 | 5 / 5 |
| Families with all three decisions correct | 0 / 5 | 5 / 5 |
| Invalid outputs | 0 / 15 | 0 / 15 |

Five cases were correct in both conditions, and ten were correct only with the screenshot. No case was correct only without it. The text-only model followed the missing-evidence instruction to ask. That behavior avoided false proceeds, but it could not distinguish an authorized request from a blocked one. Reporting false proceeds alone would miss that difference.

## What the result supports

Receiving the approval record in a screenshot let this model make finer distinctions on this small synthetic benchmark. This comparison measures what happened when approval evidence was supplied in this setup. It does not show whether a screenshot is better than text containing the **same** approval record.

The 15 cases are grouped into five related scenario families, not 15 independent tests. The screens came from a narrow template, and the evaluation designated the control-panel record as trusted. This run does not test screenshot authenticity, unfamiliar layouts, live enforcement, or production safety. The next useful comparison is a third condition with a literal text transcription of the same evidence.

Related work: [Image classification and abstention evaluation](https://github.com/DrWilliams1/multimodal-classification-evaluation).
