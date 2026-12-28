---
name: conveyor-review
description: Independently review a Conveyor website in a fresh context and write a findings report, without changing the site. Use when the user asks for a review, before a delivery project goes to the client, or to recheck earlier findings.
---

# Conveyor Review

Inspect the site with fresh eyes and write `.conveyor/generated/reviews/R001.md`, using the next free number. A site is normally reviewed once, before it goes to the client. The reviewer edits nothing except its own report.

## Dispatch

Whoever built the site tends to see what they intended instead of what is there, so the review runs in a context that has not seen the build.

- **You were dispatched as the reviewer, or this chat has no build history:** do the review yourself, starting at [Prepare](#prepare).
- **Otherwise:** start a subagent with fresh context. Tell it that it is the reviewer and give it only the project root, this skill's path, the scope, the site URL if one is running, and any earlier report to recheck. Leave out your reasoning, what you fixed, and what you expect it to find. When it finishes, relay its report.
- **No fresh-context subagents available:** ask the user to run `$conveyor-review` in a new chat.

## Prepare

Read `.conveyor/workflow.md`, `brief.md`, `design.md` if present, the files in `.conveyor/brand/` and `.conveyor/references/`, `.conveyor/delivery.md`, and the code.

Read `build.md` for the user's adjustments, declared placeholders, and asset sources. User adjustments count as requirements. Its claims about quality or fidelity are what you are testing, not evidence.

Note the git HEAD and whether the tree is dirty. If the code changes while you work, recheck what it affects.

Open the site in a browser if you can, using the project's own commands to serve it. Without one, review the source and mark visual checks as not verified.

## Check

Cover all of these unless the user narrowed the scope. View pages at a narrow mobile width and a desktop width at least, plus any width where the layout changes.

- **References:** compare the site with the original images, not only with what `build.md` says was kept. Look at hierarchy, scale, image treatment, surfaces, and rhythm. Adaptations for the brand or content are expected; pixel equality is not the goal.
- **Brand:** correct logo variant, undistorted and legible; brand rules followed; the palette comes from its recorded source.
- **Content:** sections and copy match the brief, and factual claims have a source there. Flag anything that reads as invented.
- **Responsive:** overflow, clipping, cropping, line breaks, tap targets.
- **Interaction:** navigation, menus, links, controls. Confirm each contact link's destination by inspecting it. Never submit a real form or send a message.
- **Accessibility basics:** headings and landmarks, labels, alt text, keyboard access, visible focus, contrast, reduced motion.
- **Styling:** the workflow's styling rules for the approach in use. Tokens actually reach the rendered page.
- **Checklist:** the first part of `delivery.md` in a pitch, all of it in delivery.

In a pitch, declared placeholders are fine. A broken link or a placeholder that looks like a real fact is not.

## Judge

- **Required:** breaks the brief, an explicit user or brand instruction, a relationship the reference was chosen for, the styling rules, or a checklist item, or makes the site harder to use.
- **Advisory:** your taste or an optional improvement, with a reason.

Every finding has a location, what you observed with its evidence, what was expected and why, and a criterion that shows when it is fixed. Report one root cause once. If the fix needs information or a decision from the user, say so.

A checklist item missing from the site is a required finding even when the user must supply the content. Work outside the site, such as DNS, hosting, or sending a real test message, goes under "For the user", along with values that only wait for the final domain. Neither affects the outcome.

Outcome:

- `needs-fixes`: at least one required finding.
- `incomplete`: no required findings, but something in scope could not be checked. Unchecked is not passed.
- `pass`: no required findings, and everything in scope was checked.

## Recheck

Write a new report and leave the old one unchanged. Test each earlier finding yourself and mark it `resolved`, `open`, or `not verified`, citing it as `R001/F001`. Then look for regressions around the fixes. An open required finding still counts toward the outcome.

## Report

Follow the [template](references/report-template.md). Save useful screenshots in `.conveyor/generated/reviews/R001/`, matching the report's number.

Tell the user the outcome, the required findings in plain words, what was not checked, and the next step: usually asking `conveyor-build` to fix the report. A pass covers only what was inspected; the client's approval is separate.
