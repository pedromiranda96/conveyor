---
name: conveyor-brief
description: Create or revise a Conveyor website brief with business facts, page plan, and final copy. Use to start a site from business information, to change its content, services, audience, or sections before building, or to turn a pitch into a delivery project.
---

# Conveyor Brief

Write `.conveyor/generated/brief.md`: what the business is, what the page says, and in what order. Someone with no access to this conversation should be able to build the site from it. Visual design is decided in `conveyor-build`.

Read `.conveyor/workflow.md`, the existing brief if there is one, and the files in `.conveyor/brand/`. Follow the [template](references/brief-template.md).

## Gather

Work from what the user supplied, and record where each fact came from. Information another agent passed along is unverified until the user confirms it.

Ask only what blocks a useful brief: who the business is, contradictory information, or where the main action leads. Send those questions together. Everything else becomes an open question in the brief while you keep writing.

## Plan the page

Default to one page. Plan several only when the user asks or the content clearly needs them, such as services with substantial content of their own. Say which you chose and why.

Choose one primary action and its exact destination: the full WhatsApp number, the form, the address. Then order the sections by what a visitor needs to know before taking it.

Each section needs a job and real content. Leave out testimonials, numbers, team, or FAQ when there is no material for them; sites usually having them is not a reason.

Section IDs are stable. Keep them across revisions, because the build and review documents refer to them.

## Write the copy

Write final text in the site's language, ready to publish, not notes about what the text should say.

- **Swap test:** put a competitor's name in the paragraph. If it is still true, it is not done. The exact service, the neighborhood, how an appointment works, or who does the work usually supplies what is missing.
- **Clear before clever:** the main heading says what the business does.
- **Facts over adjectives:** "best in the region" needs proof, and a concrete fact is stronger anyway. Tie each benefit to a fact.
- **No filler:** cut stock phrases ("excellence in every detail", "your satisfaction is our priority"), strings of three adjectives, and "not just X, but Y".
- **Calls to action** name the action and channel: "Book on WhatsApp", not "Learn more".
- **Title and description:** the title is about 50–60 characters with the service and place; the meta description is about 140–160 and factual.

Use the words the business and its customers use, and match the voice of its existing materials.

When a fact is missing, write around it. If the text cannot work without it, use `[[MISSING: what]]` and list it under open questions.

Health, law, finance, and similar professions often have advertising rules. Keep that copy informative, promise no results, and add a check by the responsible professional to the open questions.

## Show it

Save the file, then show the user the section order and the copy itself, short enough to read in the chat. Include the mode, assumptions that matter, and open questions. If references, a palette, or photos are missing, ask about them here too, so the build can start without another round.

- **Delivery:** ask for approval. Set `copy_approved: true` once the user gives it; building starts after that.
- **Pitch:** invite corrections, but this is not a gate. If the request also covers building, continue.

## Revise

Change what the request affects and keep the rest. Text the user dictated counts as approved. If you substantially rewrite approved copy yourself, set `copy_approved: false` and show the new text.

For a move from pitch to delivery, set `mode: delivery` and `copy_approved: false`. Go through the unconfirmed facts, `[[MISSING]]` markers, and placeholders in `brief.md` and `build.md`, and ask the user for them in one list. Start from the copy on the site, which the client has already seen.

If a site already exists, say which sections no longer match the brief so the user can ask `conveyor-build` to update them.
