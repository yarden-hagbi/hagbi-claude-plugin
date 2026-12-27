---
name: unslop-ui
description: 20 rules that keep a user interface from looking AI-generated, covering copy, decoration, layout and interaction. Use when building, restyling or reviewing any UI, such as a page, component, form, table or dashboard, or when the user asks to "unslop" a screen or says it looks like AI made it.
argument-hint: "[screen, file or URL]"
---

# Unslop UI

Rules against the defaults AI falls back on when nobody is checking. They come from gokhan (@gkurttech)'s "How to unslop your UI", [part 1](https://x.com/gkurttech/status/2136014514784989589) and [part 2](https://x.com/gkurttech/status/2136422260567314558).

## How to use it

- **Building or changing UI:** follow the rules as you write, then do the final pass below.
- **Cleaning up an existing screen:** look at it rendered if you can, not only at its code. List each violation with its place, then fix them. If the user asked only for a review, stop at the list.
- **Don't follow a rule blindly.** Each of these patterns is fine when someone chose it for a reason. The problem is the pattern that landed there by default. The project's own design system and the user's explicit choices win.

## Copy

- **Delete extra text.** Remove intros, sublabels and notes that repeat what the label, field or button already says.
- **Write plain copy.** Name things by what they are: "Storage", not "Room to breathe". No slogans or jokes in product UI.
- **Buttons name the action.** "Send invite", not "Submit", "OK" or "Confirm".
- **No eyebrow labels.** Drop the small tag or pill above a heading ("POTTERY, REIMAGINED"). The heading stands alone.
- **Avoid unusual characters.** No decorative symbols such as `§`, `¶` or `→` in headings, lists or labels.
- **Don't invent numbers.** No made-up customer counts, uptime or "10x faster". Use real data, or remove the block. If a number is needed and missing, ask for it.

## Decoration

- **No glows or gradients.** Above all the purple one. Use flat surfaces.
- **No colored left borders** on cards or rows as an accent.
- **Emoji are not icons.** Use the project's icon set.
- **No fake live dots.** Show a status dot only on something that is live right now, driven by real state.
- **Badges are for exceptions.** Mark the one delayed shipment, not every shipment that is on time.
- **Use fewer font sizes.** As few as the screen needs. Merge sizes that are nearly the same, such as 12, 13 and 14px, and build the rest of the hierarchy with weight and color.

## Layout and interaction

- **Never nest modals.** Do the second step inside the first one, for example with an inline picker, or give it a page.
- **No layout shift.** Reserve space for images and anything else that loads late, so nothing moves under the user's cursor.
- **Use one skeleton.** One loading state, shaped like the content that replaces it. No chain of different placeholders.
- **Make the full row clickable** when a row opens something, instead of a small "View" link. Give it a hover state and a visible cue such as a chevron, and keep it reachable by keyboard.
- **Fix the scrollbar.** Style it to fit the UI, but keep it visible wherever content continues, so the user knows there is more.

## Process

- **Study real apps.** Before designing a common screen, such as a checkout or settings, look at how several established products lay it out, and start from what they share.
- **Reuse components.** Use the project's existing component before writing a new one. The same control looks and behaves the same on every page.
- **Critique it, then delete more.** The final pass: look at the finished screen, ask what each element helps the user do, and remove what has no answer. Stat tiles, filters nobody needs and secondary metadata usually go first. Then do it once more.

When you finish, say briefly what you removed or changed, and name any rule you broke on purpose and why.
