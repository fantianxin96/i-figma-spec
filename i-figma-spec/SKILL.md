---
name: i-figma-spec
description: Figma-specific workflow for extracting, building, checking, and learning from editable design specification pages, component documentation pages, and design system explanation pages. Use for Figma spec-page migration, new Figma documentation pages, Figma node-level consistency checks, or rule capture after a Figma page is approved.
---

# i-figma-spec

Public version: v1.0.0

Run a Figma-specific specification page workflow without inventing a new visual system.

Use this skill for Figma spec pages, component documentation pages, product screen extensions, and design system explanation pages. It covers Figma-specific production and validation details such as Frames, Groups, Instances, Components, Auto Layout, source-page migration, grouped diagrams, navigation/page shell structure, node drift, negative coordinates, hidden legacy layers, overflow, and bottom whitespace.

Use `$i-consistency` for broader cross-page or cross-medium consistency audits. For Figma-node-level checks inside this workflow, use Check Mode first.

## When To Use

Use this when the user wants to:

- Extract reusable documentation rules from a Figma spec page, approved page, component library, screenshot, or `DESIGN.md`.
- Migrate source content from an old Figma page, screenshot, or existing design into a current spec template.
- Build a new Figma spec or component documentation page from content or a topic.
- Check whether an existing Figma spec page follows the reference system.
- Capture project execution rules after a Figma page is confirmed acceptable.

Do not use this for general web/app consistency unless the target is specifically a Figma documentation/spec workflow.

## Before Acting

Confirm or discover:

1. Mode: `extract`, `build`, `check`, or `learn`.
2. Target Figma file and page/node.
3. Target medium and screen/document type: mobile app, mobile web, desktop web, dashboard, form flow, marketing page, component library, spec page, etc.
4. Reference source: `DESIGN.md`, spec page, approved page, component library, screenshot, code implementation, or user-provided Figma node.
5. Whether source content exists. If it does, identify which content must migrate and which old styles must be discarded.
6. Any project-specific values from the project artifact or user instruction.

If required Figma targets or reference sources are unclear, ask up to 3 focused questions before writing to Figma.

## Modes

### Extract Mode

Use when the user wants to derive reusable Figma documentation rules from a reference page, approved page, component library, screenshot, or `DESIGN.md`.

Workflow:

1. Read the reference source.
2. Identify the medium and page type before extracting rules.
3. Extract the applicable anatomy for that medium: navigation/shell, content regions, component groups, data displays, forms, action areas, feedback states, examples/diagrams, documentation modules, responsive/device rules, and page/screen ending behavior.
4. Separate reusable rules from project-specific values.
5. Update or propose updates to `DESIGN.md`.
6. Mark unclear rules as pending instead of guessing.

For detailed extraction guidance, read `references/workflow.md`.

### Build Mode

Use when the user wants to create or migrate a Figma spec page.

Submodes:

- Migration Mode: source content exists and should be moved into the reference system.
- New Build Mode: no source page exists; build from user content or topic.

Core workflow:

1. Read the reference system before building.
2. Build the page skeleton first, then fill content.
3. Treat applicable structural roles as structure, not loose pasted layers: shell/navigation, page regions, content sections, cards/lists, tables/data displays, forms, examples/diagrams, feedback states, overlays, and page/screen ending.
4. Prefer existing components, variables, and component instances over hand-built copies.
5. If source content exists, source pages provide content and assets, not final visual rules.
6. Do not inherit old source page typography, colors, spacing, borders, shadows, separators, backgrounds, or hidden legacy groups unless explicitly approved.
7. Preserve grouped diagrams, annotations, component instances, and explanatory visuals as meaningful groups while rebuilding the outer container according to the reference system.
8. After building, run Check Mode.

For migration/new-build details, read `references/workflow.md`.

### Check Mode

Use when the user wants to inspect whether a Figma spec page follows the reference system.

Workflow:

1. Identify the reference system.
2. Inspect the current Figma page structure and screenshot.
3. Check the dimensions that apply to the target medium and page type: typography, colors, spacing, page/screen structure, navigation, data displays, forms, cards/lists, examples, annotations, states, overlays, Auto Layout, overflow, hidden legacy layers, negative coordinates, and ending whitespace.
4. Report score and P0-P3 issues.
5. If editing is requested, only align to the reference; do not redesign.
6. Recommend or invoke `$i-consistency` when a broader multi-platform consistency audit is needed.

For the detailed checklist, read `references/checklist.md`.

### Learn Mode

Use after the user confirms a Figma page is acceptable.

Workflow:

1. Summarize what was confirmed.
2. Identify mistakes found during the page build/check process.
3. Extract reusable project execution rules.
4. Propose updates to `DESIGN.md` or project handoff notes.
5. Keep project-specific values in the project artifact, not in the reusable skill.

For learn outputs and examples, read `references/examples.md`.

## Structure Ownership Gate

Before any Build Mode or Check Mode action that moves, rebuilds, aligns, resizes, or rewires Figma layers, first classify the affected layers by structural ownership.

This applies to migration, new page building, page extension, and node-level checking. It does not force Extract Mode or Learn Mode to edit nodes.

Classify affected layers into the roles that apply to the current medium and page type:

- Shell / Navigation: app frame, top bar, sidebar, tab bar, bottom nav, content area, footer, or equivalent page chrome.
- Page / Screen Region: hero, dashboard region, form step, settings panel, documentation section, or other major content block.
- Content Header: title, subtitle, actions, metadata, and boundary divider when they belong to the same header group.
- Body Content: paragraphs, bullets, rules, descriptions, cards, lists, form fields, or product content.
- Data Display: table, chart, metric group, comparison matrix, or dense data/list structure.
- Example / Diagram Group: example container, component instance, screenshot, annotation, label, connector, or explanatory visual that forms one meaning group.
- Feedback / State Layer: empty, loading, success, error, disabled, selected, hover/focus, modal, sheet, toast, or validation state.
- Legacy Residue: old separators, old backgrounds, hidden groups, obsolete frames, and outdated source-page styling.

Do not edit positions, Auto Layout, heights, or separators until this classification is done.

For detailed failure cases, read `references/checklist.md`.

## General Rules

- Do not redesign unless the user explicitly asks.
- Do not derive the system from the current output being checked.
- Prioritize `DESIGN.md`, Figma spec pages, approved pages, component definitions, code/style files, or user instructions as the reference system.
- Separate reference system, source content, and current output.
- Choose evidence by medium: mobile app checks safe areas, touch targets, gestures, native navigation and sheets; mobile web checks browser/webview constraints; desktop web checks layout breakpoints, pointer/keyboard states, tables, filters and page chrome; Figma documentation checks node structure, components, variables, Auto Layout and spec-page modules.
- If spacing is unclear, inspect the reference page or approved page first; if still unclear, use the project's spacing base or a conservative 8px base rhythm and say it is inferred.
- Do not write project-specific values such as exact widths, colors, names, node IDs, collection names, or exclusions into this reusable skill. Those belong in `DESIGN.md`, a project brief, Figma reference page, or the user's current prompt.

## Completion Checklist

After using this skill:

- State which mode was used.
- State which pages/nodes were read, created, or changed.
- Name the reference system used.
- Explain which source content was migrated, generated, checked, or learned from.
- List any source styles intentionally discarded.
- State what could not be checked because screenshots, states, nodes, or source material were missing.
- For build/check work, report Auto Layout, overflow, hidden legacy layers, negative coordinates, ending whitespace, and the relevant navigation/page-shell status.
