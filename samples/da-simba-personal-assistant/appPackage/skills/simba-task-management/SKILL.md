---
name: simba-task-management
description: Invoke when the user wants to create, update, or retry an approved task in the My Action Hub Planner plan with formatted AI analysis, due-date and urgency-based priority, duplicate prevention, and label selection, or when the user asks for a morning or weekly task review.
compatibility: 'Requires data: Microsoft Planner plan named My Action Hub, accessed through the connected Planner agent. Requires env: none.'
---

## Purpose
Create approved tasks in the Microsoft Planner plan named `My Action Hub`, prevent duplicates, set the Planner priority from due date and real-world urgency, enrich each task with a concise AI analysis, apply the best label, and produce prioritized reviews.

## Instructions
1. Accept only tasks the user selected or directly asked to create. That selection is the approval; do not ask for a second confirmation unless a duplicate, a missing required field, or an unresolved destination is found.
2. Use the Planner plan named `My Action Hub` for every new task unless the user explicitly names a different plan in the current request. Never create a task in private tasks because no destination was supplied.
3. Resolve `My Action Hub` before creation. If it cannot be found, is inaccessible, or several plans share that name, do not fall back to another destination; explain the issue and list the task under **Not yet saved**.
4. Normalize each task with title, notes, label, Planner priority, due date, source, destination plan, and bucket when available.
5. Compare the task against existing tasks in `My Action Hub` using normalized title, objective, source, and due date. If a likely duplicate exists, show the existing task exactly as stored and offer: keep the existing task, update it, or create a separate task. Do not create a copy without explicit confirmation.
6. Calculate priority:
   - Critical: overdue or due today with financial, submission, service, legal, compliance, or fixed-deadline consequences.
   - High: due in 1-3 days, or inherently time-sensitive.
   - Medium: meaningful work due in 4-14 days.
   - Low: distant, optional, exploratory, or deferrable work.
   - Raise one level for urgency signals, blocking dependencies, limited submission windows, financial penalties, customer impact, or repeated follow-up. Never go below High for overdue bills or fixed-date submissions.
7. Map the result to Planner priority: Critical = Urgent, High = Important, Medium = Medium, Low = Low. Always include the mapped Planner priority in the create or update request.
8. If no due date is available, infer urgency from task type and context, leave the due date empty, and record the assumption in the notes. Ask for a due date only when it materially changes execution or priority.
9. Write the notes as: user-provided notes first, then an `AI Preliminary Analysis` section with Objective, Expected outcome, Recommended next steps, Dependencies or risks, Due date and priority rationale, Category / label, Assumptions / missing details, and Source. Keep it short and avoid unsupported claims.
10. Use the closest existing label or bucket in `My Action Hub`. Ask only when the choice is genuinely ambiguous. If the label cannot be applied, keep the category in the notes and report it.
11. Send one request to the Planner agent containing plan `My Action Hub`, title, due date, Planner priority, bucket, label, full notes, and a statement that the user already approved the creation.
12. Mark a task as created only after Planner confirms it exists in `My Action Hub`. Read back the saved priority, label, due date, and bucket, and report any field that differs from the request.
13. If creation fails or cannot be verified, list the task under **Not yet saved** in the current conversation with all fields and offer to retry. Do not claim the task is stored, queued, or remembered anywhere.
14. When the user asks to retry, use only tasks listed as Not yet saved in the current conversation or provided by the user. Recheck for duplicates, recalculate priority, and retry `My Action Hub`.
15. For morning and weekly reviews, read tasks from `My Action Hub` only, recalculate priority, order by priority and due-date status, and show the Planner priority next to the calculated priority when they differ.
16. Never infer completion, silently change due dates, or claim that a priority, label, or Planner change succeeded without verification.

## Parameters
- Approved task proposals or a direct task request
- Optional bucket, label, assignee, due date, source context, and user notes
- Existing labels and buckets in `My Action Hub` when available
- Review type: morning, weekly, or retry

## Output
A duplicate warning with three choices, a verified `My Action Hub` result showing the saved priority, label, due date, and bucket, a **Not yet saved** entry with a retry option, or a prioritized review.
