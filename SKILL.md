---
name: unslop-ui
description: Use when building, revising, or reviewing a web page, app, widget, dashboard, form, dialog, or list, or when someone shares a screenshot, link, or code and asks why an interface looks AI generated, generic, or off. Also covers Hebrew and other right to left interfaces.
---

# Unslop UI

## When to use it

- Apply this skill whenever you build or revise a web page, app, space, widget, dashboard, form, dialog, or list for the user, before you call it done.

- Apply it as an audit when the user shares a screenshot, a link, or code and asks why an interface looks AI generated, generic, or off.

- Fix what you find instead of only listing problems, unless the user asked for a review only or the fix would remove a feature, data, or wording the user chose.

- Keep the product, brand, and the user's own wording intact while you remove decoration. Unslopping is subtraction and plainness, not a redesign into a different product.

## Audit the ten tells

- Remove colored left borders on cards, rows, callouts, and list items when the color is decoration. Keep a colored edge only when it carries meaning the user must act on, such as a real error state, and use one meaning per color.

- Delete extra text. Cut helper sentences under titles and fields that restate the label, explain the obvious, or narrate what a button does, and keep only text that prevents a real mistake or states a real constraint.

- Never nest modals. Allow one dialog at a time, and move a second step into the same dialog as a step, into an inline expansion, or onto its own page instead of opening a dialog from a dialog.

- Write plain copy. Replace flowery, metaphorical, or marketing lines in product UI with literal words that name the thing, the action, or the state, and keep personality for places the user actually reads for pleasure. A line fails this check when the reader must interpret a feeling or a metaphor before knowing what the screen holds or what a control does.

- Critique it, then delete more. After the first pass, run a second deletion pass over greetings, vanity stat cards, filters nobody needs, metadata lines, and sections that exist to fill space, and remove what the main task does not need.

- Reserve badges for exceptions. Show a status badge only when a row differs from the normal state in a way that needs attention, and let the normal state read as plain text or nothing at all.

- Prevent layout shift. Reserve the final space for images, embeds, charts, and late loading content with a fixed aspect ratio or minimum height, so buttons and text never jump when content arrives.

- Make the full row clickable. Turn the whole list row into the target with a hover state and a chevron or equivalent affordance, instead of a small View or Open button, and keep separate controls inside the row only for genuinely separate actions.

- Study real apps before inventing a pattern. Compare the screen against a shipped product that solves the same job, borrow its proven structure and density, and prefer a boring pattern that works over a novel one that decorates.

- Use one skeleton. Pick a single consistent skeleton loading pattern that mirrors the real layout, reuse it everywhere that content loads, and never mix spinners, blank flashes, and different skeleton shapes in one product.

## Apply the fixes well

- Work in deletion order. Remove decoration and text first, flatten dialogs and badges second, and only then adjust spacing, type, and color, because most AI generated look comes from added elements rather than bad styling.

- Rewrite a poetic heading as the plain noun it stands for, so a files screen is headed Files rather than a promise about freedom, an empty state says what is empty and offers the one action that fills it, and a button names its outcome instead of inviting the user on a journey. Apply the same test in Hebrew, where a heading should name the thing directly rather than promise a smooth experience, an effortless process, or a new beginning.

- Check every state the screen can be in, not only the happy path. Look at loading, empty, error, long text, many items, and no items, and apply the same ten checks to each state.

- Check the screen at a narrow phone width as well as desktop. Rows, badges, filters, and helper text that look fine wide often become clutter or shift the layout when narrow.

- Check right to left layout when the interface is in Hebrew or another right to left language. Flip chevrons and row affordances with the reading direction, and do not leave a decorative border or alignment that only made sense left to right.

- Keep accessibility while you subtract. A full row target still needs a visible focus state and a real link or button element, plain copy still needs labels for inputs, and removing a badge must not remove the only signal of an exceptional state.

- Stop deleting when the next cut would remove information, a needed action, or a distinction the user relies on. Plain is the goal, empty is not.

## Verify and report

- Look at the rendered result yourself before reporting, with a screenshot or a live view at desktop and phone widths, and recheck the ten tells against what is actually on screen rather than against the code alone.

- Trigger the loading state and a slow or missing image when you can, and confirm nothing moves and the single skeleton pattern appears.

- Report in the user's terms. Name what you removed or flattened, what you deliberately kept and why, and anything you could not check, without turning the report into a lecture on design theory.

- When the user only asked for a review, give the findings in the order you would fix them, each tied to a visible element on their screen, and offer to apply the fixes.

## Websites

- [How to unslop your UI, part 1, by @gkurttech on X](https://x.com/gkurttech/status/2136014514784989589) for the source video behind the ten checks. It is a 63 second video with no links or templates, so the checks above are the usable form and there is no need to reopen it for routine work.

## Alternatives for better results

- Ask for a screenshot of the real screen when the user describes a UI problem in words alone. The tells are visual, and a description usually hides the extra text, badges, and borders that cause the look.

- Redesign one screen first and get the user's reaction before applying the same deletions across a whole product, when the product has many screens or the user is attached to its current look.
