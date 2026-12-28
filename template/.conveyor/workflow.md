# Conveyor workflow

Conveyor builds institutional websites for small businesses, most of them a single page. This file holds the rules every skill shares. Talk to the user in their language.

The `conveyor` CLI overwrites this file, `delivery.md`, the `.conveyor/` READMEs, and the skills on `sync`. Project-specific instructions belong in the project's `AGENTS.md`, which skills follow.

## Stages

| Skill | Produces |
| --- | --- |
| `conveyor-brief` | `.conveyor/generated/brief.md`: facts, page plan, final copy |
| `conveyor-build` | The site, and `.conveyor/generated/build.md`: its current state |
| `conveyor-review` | `.conveyor/generated/reviews/R001.md`: independent findings |
| `conveyor-design` (optional) | `.conveyor/generated/design.md`: a design system, for larger sites |

Paths are relative to the project root. Commit generated documents with the site: git holds their history, so each describes only the present.

A stage does not start the next one unless the user's request covers both. No stage publishes the site unless asked.

## Modes

- **`pitch`**: a demo to win a client. Short brief, build, no formal review unless the user asks. Labeled placeholders are fine.
- **`delivery`**: a sold project. Approved copy, confirmed facts, real or licensed assets, and a review against [delivery.md](delivery.md).

The mode is recorded in `brief.md`. When the request does not say, infer it; if it is still unclear, use `pitch` and say so.

To move from pitch to delivery, revise the brief with `conveyor-brief` (confirm facts, replace placeholders, get the copy approved), then continue from the existing site with `conveyor-build`.

## Decisions

**User instructions.** What the user explicitly asks for beats every document and stays in force until they change it.

**Facts.** Never invent business facts, testimonials, credentials, prices, hours, or contact details. Research the business only when asked, and record sources and access dates. A name or social handle alone is not a request for research.

**Brand.** `.conveyor/brand/` holds the business's originals: read them, never modify them. Check the folder itself, since files may have arrived after the brief. Colors inferred from a logo are proposals, not official values.

**Palette.** Use an established palette: user instruction, brand guide, or existing site. A logo alone does not establish one. Otherwise ask whether the user will give colors or wants them derived from the references. Map colors to roles (background, text, action, accent, border) so the reference's contrast between surfaces survives a recolor. When references compete, offer the options instead of averaging them. Ignore colors inside photos.

**References.** Images in `.conveyor/references/` guide the design. Look at the images themselves: the whole composition first, then details at original resolution. Name the relationships that make the design distinctive (scale, density, layering, image treatment, rhythm) and carry them over. Several views of one design are one source. Ask when sources conflict.

Borrow the design, never another business's logo, copy, or photos. When a photo or collage has no equivalent here, find another image treatment with the same visual role; a generic text panel loses what made the reference worth choosing.

**No usable references.** Say so and, in the same message, offer two or three concrete directions (type, palette, composition), with adding references as the alternative. Wait for a choice, which also settles the palette.

**Missing imagery.** Ask once whether to use placeholders, stock, or generated images, and record the answer in `brief.md`. Never present stock or generated images as photos of the business. New media goes in `.conveyor/generated/media/`; copy or import it from there to wherever the stack expects.

## Stack and styling

Conveyor works in an already scaffolded project. Take the framework, package manager, and conventions from it. Choose the styling approach in this order:

1. Tailwind CSS, when the project already has it.
2. The styling system the project already establishes. Do not add a parallel one.
3. Tailwind, added through the framework's official integration.
4. Plain CSS, only when Tailwind has no official integration for the stack or the user declines it.

If an installation fails, report it and ask instead of switching approaches.

In every approach, design tokens are CSS custom properties and the only source of shared colors, type, and spacing. Recurring values become tokens, and repeated UI becomes a component. Each text size carries its line height; override it only on purpose.

- **Tailwind:** style with utilities and theme tokens (`@theme` in v4). No handwritten component classes or `@apply`. Arbitrary values are for one-off layout measurements only.
- **Established system:** follow its conventions and map the tokens into it.
- **Plain CSS:** one global stylesheet for tokens, resets, base elements, and font loading. Component styles sit beside their component, scoped by whatever mechanism the stack offers.

## Older projects

Projects from earlier versions may have `implementation.md`, `design/design-system.html`, or a brief without a page plan. Read them as inputs. Carry user adjustments still in force into `build.md` when you first write it, and add the page plan when the brief is next revised. Never delete the old files or restyle the site because of the migration.
