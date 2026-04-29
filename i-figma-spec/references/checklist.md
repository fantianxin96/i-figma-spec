# Figma Spec Checklist

Use this checklist during Check Mode or after Build Mode.

## Reference And Evidence

- Reference system is identified before checking the target.
- The current output is treated as the target, not the source of truth.
- Reference system, source content, and current output are separated.
- Evidence source is named: `DESIGN.md`, Figma spec page, approved page, component library, screenshot, code/style file, or user instruction.
- Target medium and page type are named before judging structure: mobile app, mobile web, desktop web, dashboard, form flow, marketing/content page, component library, or spec/documentation page.
- Evidence is selected by medium instead of applying one checklist to every page type.
- Project-specific values stay in project artifacts, not in the reusable skill.

## Structure

- Page anatomy matches the reference pattern.
- Applicable shell/navigation, page regions, content modules, data displays, examples, states, overlays, and page ending are treated as structural parts.
- Section headers are not replaced with loose lines and text.
- Related content is grouped at the right structural level before spacing is judged.
- Content modules are not split into unrelated loose layers.
- Page has a deliberate ending and no accidental bottom void.
- Before Build/Check edits, affected layers are classified by structural ownership.
- Shell / Navigation layers contain the page or screen chrome that applies to the medium: top bar, sidebar, tabs, bottom nav, footer, app frame, or content shell.
- Page / Screen Region contains a major product or documentation block, not arbitrary nearby layers.
- Content Header contains title, subtitle, actions, metadata, and boundary divider when they belong to the same header group.
- Body Content contains paragraphs, bullets, rules, descriptions, cards, lists, form fields, or product content.
- Data Display contains tables, charts, metric groups, comparison matrices, dense lists, pagination, filters, or sorting controls.
- Example / Diagram Group contains example container, component instance, screenshot, annotations, labels, and connector/dashed lines as one meaningful group.
- Feedback / State Layer contains empty, loading, success, error, disabled, selected, hover/focus, modal, sheet, toast, or validation states.
- Legacy Residue such as old separators, old backgrounds, hidden groups, and obsolete frames is removed or isolated before final output.
- Body copy is not accidentally placed inside Section Header.
- Section divider is not treated as standalone content.
- Example annotations are not separated from component instances.
- Old source-page separators or backgrounds do not survive into the current output.

## Typography

- Font family follows the reference system.
- Size, weight, line height, and hierarchy match the reference role.
- Chinese text rhythm is readable.
- Long text wraps correctly.
- Labels, captions, helper text, and body copy are not using title styles.

## Color And Surface

- Backgrounds, surfaces, text, borders, dividers, shadows, and state colors use the right semantic role.
- Transparency and muted text are still legible.
- Old source-page colors are not carried over accidentally.
- New colors are not introduced unless the reference system or user explicitly allows them.

## Spacing And Layout

- Spacing source is named or marked as inferred.
- Page-level, region-level, section-level, title-group, component-internal, data-display, diagram, state-layer, and ending spacing are not mixed.
- Grid and alignment lines are consistent with the reference.
- Component padding and list density match the reference.
- Bottom spacing and page closeout follow the reference pattern.

## Components And Documentation Modules

- Buttons, cards, inputs, tables, examples, annotations, states, and navigation reuse reference components when possible.
- Tables use reference visuals even when content comes from source.
- Example containers follow the reference structure.
- Component instances are not replaced with hand-built lookalikes unless required.
- Sidebar current-page state is correct when Sidebar exists.
- Footer is reused or rebuilt from the reference system when Footer exists.

## Medium-Specific Checks

- Mobile app: safe area, touch target size, tab/bottom navigation, sheets, native navigation, gesture affordances, keyboard behavior, and app-state transitions are checked when relevant.
- Mobile web/webview: browser chrome constraints, viewport height changes, safe area, touch states, share/open-in-browser constraints, and responsive wrapping are checked when relevant.
- Desktop web: breakpoints, pointer hover/pressed/focus states, keyboard navigation, sidebar/header behavior, table density, filters, pagination, and scroll regions are checked when relevant.
- Dashboard/management UI: information density, scan paths, table/list hierarchy, empty/error/loading states, batch actions, filters, and sticky or persistent controls are checked when relevant.
- Marketing/content page: hero/content rhythm, media treatment, CTA hierarchy, section transitions, narrative flow, and responsive content order are checked when relevant.
- Component library/spec page: component anatomy, variants, examples, tables, annotations, usage rules, do/don't guidance, Sidebar/Footer, and documentation structure are checked when relevant.

## Diagrams And Grouped Content

- Component examples, annotations, dotted lines, screenshots, labels, and explanatory notes stay together when they form one meaning group.
- Meaningful relative positions inside diagrams are preserved during migration.
- Outer containers are rebuilt from the reference system.
- Diagrams are not broken into isolated decorative pieces.

## Auto Layout And Node Health

- Frames, Groups, Instances, and Components are used appropriately.
- Auto Layout carries real structure rather than existing only superficially.
- There are no unexpected negative coordinates.
- Children do not drift outside their parent.
- Content does not overflow or clip unexpectedly.
- Hidden legacy layers are removed or isolated.
- Resizing does not create abnormal blank space.
- Footer and page height update with content.

## States And Variants

- Hover, selected, focus, disabled, loading, empty, error, success, and active states are documented or marked missing when relevant.
- Variant naming follows the reference or component library.
- Missing states are reported instead of silently ignored.

## Output Quality

- Score is reported.
- Issues use P0-P3 priority.
- Each issue includes evidence and repair direction.
- Reasonable differences are listed separately.
- Unchecked items are listed separately.
- Repairs align to the reference system and do not introduce a new style.
