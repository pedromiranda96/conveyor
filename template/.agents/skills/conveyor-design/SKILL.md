---
name: conveyor-design
description: Optional. Document a Conveyor site's design system in Markdown, or explore visual directions before any code. Use only for sites with several pages, brands with a complex visual system, or when the user explicitly asks for a design system or directions. A one-page site does not need it; conveyor-build settles its visual direction.
---

# Conveyor Design

Write `.conveyor/generated/design.md`, a short guide that lets someone add a page that belongs with the existing ones. If this is a one-page site and the user did not ask for a design system, use `conveyor-build` instead.

Read `.conveyor/workflow.md`, `brief.md`, `build.md`, the brand files, and the references. Use the installed `frontend-design` skill for design judgment.

## Choose the starting point

- **From a finished page (usual):** read the code and look at the rendered page. Document what works and will be reused, including the user adjustments in `build.md`. Where the page is inconsistent, name the version to keep and list the other as a fix for `conveyor-build`.
- **Before any code:** settle the direction under the workflow's palette and reference rules. If the user wants to explore, offer two or three directions that differ in type, palette, and composition, and wait for a choice. Document only the chosen one.
- **Revising:** change what was asked, and keep the rest.

This skill does not change site code. `conveyor-build` applies the document.

## Write the document

- **Principles:** three to five, specific enough to settle an argument about this site.
- **Tokens:** the role of each and permitted combinations. Values stay in the project's CSS custom properties; point to that file. Before code exists, list proposed values, and replace them with the pointer once the tokens are built.
- **Components:** purpose, variants, states, and mobile behavior.
- **Composition:** how sections vary, how images are treated, spacing rhythm, and what changes on small screens.
- **Required or flexible:** mark each rule. Required rules protect what makes the design recognizable; everything else is open to judgment.

Use plain Markdown and keep it to a page or two. Describe patterns, not an inventory of every section. Check text and background combinations for contrast.

Finish by showing the user the principles, the decisions that need their opinion, and any inconsistencies you found.
