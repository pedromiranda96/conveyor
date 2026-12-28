---
name: conveyor-build
description: Build or change a Conveyor website in code, from visual direction to finished pages, checking the result in a browser. Use for the first build, added pages or sections, small visual or copy tweaks, fixes from a review, or applying a design-system change.
---

# Conveyor Build

Turn the brief into a finished site, and keep `.conveyor/generated/build.md` describing its current state.

Read `.conveyor/workflow.md`, `brief.md`, `build.md`, and `design.md` where they exist, plus the current code. For a small tweak, `build.md` and the code it touches are enough.

Use the installed `frontend-design` skill for design judgment. The user's instructions, brand, and references outrank its general advice.

## Initial build

**1. Check the brief.** If it is missing or has no page plan, write it first by following `conveyor-brief` with what the user gave you, or ask for the business information. In delivery mode, wait for `copy_approved: true`; if the user approves here, set it yourself.

**2. Settle the direction.** Decide palette, type, and composition from the brand files, references, and brief. Skip what `brief.md` already answers, and ask everything still open (references or a direction, palette, imagery) in one message. The direction goes straight into code, because one real screen shows more than a document about it. If `design.md` exists, follow it.

**3. Build the hero.** Write the tokens, font loading, header, and hero as real project code. Look at them as described under [Check your work](#check-your-work) and fix what is wrong.

**4. Stop for the user's OK.** Show the hero at both widths, or tell the user how to open it, and explain the direction in a few sentences. Write `build.md` first so another session can continue. Changing direction is cheap now and expensive after ten sections. After the questions in step 2, this is the only stop. It applies in both modes, and the user can waive it in the request.

**5. Build the rest.** Follow the brief's section order and copy. Give sections their own composition where content differs, instead of repeating one layout. Work through `.conveyor/delivery.md` as you go: its first part in a pitch, all of it in delivery.

**6. Check, record, hand over.** Look at the whole page, update `build.md`, and report.

## Other requests

- **Pages or sections:** add them to the brief's page plan first, with final copy; in delivery mode, get that copy approved. Then build within the existing direction and update navigation. No new hero checkpoint.
- **Small tweak:** change what was asked and preserve everything around it. A clear request needs no brief. Before editing a shared token, see where else it is used; if the user meant only one element, give that element its own token or variant. If other things look worth changing, mention them.
- **Pitch to delivery:** once the revised brief is approved, update the copy, replace placeholders, and complete the delivery checklist on the existing site.
- **Review fixes:** if it is unclear which report the user means, ask. Fix all required findings, and advisory ones only on request. Confirm each against the current code first, since the report may be older than the code. Leave the report unedited and tell the user what you fixed, what was already fixed, and what needs their input.
- **Design-system change:** apply what changed in `design.md`, and keep user adjustments the change does not mention.

If a tweak turns out to need a new visual direction, propose it at the hero and get an OK before spreading it.

## While building

- Use the brief's copy as written. If it does not fit the layout, adjust the layout first. If the text must change, tell the user, and in delivery mode ask first.
- When the user changes copy or a fact, update `brief.md` in the same change. Do the same with `design.md`, when it exists, for shared visual changes. A document that disagrees with the site misleads the next session.
- Never show a `[[MISSING]]` marker to visitors. In a pitch, use an obviously fake placeholder and list it in `build.md`. In delivery, ask for the fact and keep the gap listed there until it arrives.
- Never fake a working integration. A form with no destination is unfinished, and `build.md` says so.
- Check text contrast, keyboard focus, and reduced motion as part of the design.
- Run the project's own checks and a production build after substantial changes.

## Check your work

A passing build says nothing about how the page looks. Whenever browser tools exist, open the affected area at a narrow mobile width (about 375px) and a desktop width (about 1440px), and check:

- overflow, cropping, awkward line breaks, spacing, and whether fonts and images loaded;
- menus, links, and interactive states. Do not submit real forms or send messages;
- the same area in the reference: are the relationships you meant to keep still there?

Fix what you find and look again. Stop after about three rounds on the same area and tell the user what remains; past that, their opinion helps more than another pass.

If no browser is available, say plainly that the result was not visually checked, and record it.

This is a self-check, not a review verdict. Do not start `conveyor-review` on your own. In delivery mode, suggest it when the site is complete. If the user's request asks for both, finish the build, then follow the dispatch instructions in `conveyor-review`.

## Record

`build.md` is one short document about the present. Rewrite outdated lines instead of appending entries, and follow the [template](references/build-template.md). A tweak changes only the lines it makes untrue, plus the user's adjustment if it should survive future work.

Finish by telling the user what changed, how it was checked, and what is still open or needs something from them.
