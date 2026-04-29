# Figma Spec Workflow

Use this reference when `i-figma-spec` needs detailed mode behavior.

## Extract Mode

Purpose: derive reusable documentation rules from the current project's Figma sources.

Inputs may include:

- `DESIGN.md`
- Figma spec page
- approved page or satisfied reference
- component library
- screenshot
- code implementation or style files
- user instructions

Before extracting, identify the target medium and artifact type:

- mobile app screen
- mobile web / webview screen
- desktop web page
- dashboard or management system
- form or task flow
- marketing / content page
- component library
- design spec / documentation page

Extract the structures that actually apply to that medium:

- page/screen anatomy and major regions
- page width, content width, device constraints, and responsive assumptions only when provided by the project
- navigation and shell patterns: top bar, sidebar, tabs, bottom nav, footer, app chrome, or page chrome
- content-region patterns: hero, section, panel, card/list, feed, settings group, form step, documentation section
- data-display patterns: table, chart, metric group, comparison matrix, dense list, pagination, filters, sort controls
- form and input patterns: field grouping, validation, helper text, submit/cancel areas, keyboard or focus behavior when relevant
- component examples and documentation modules when the page is a spec or component library
- typography hierarchy and text rhythm
- color roles and state colors
- spacing levels and where each level is used
- diagram, annotation, screenshot, and component-instance grouping rules
- interaction and feedback states
- page/screen ending behavior and bottom spacing
- Auto Layout patterns
- boundaries that must not change

Rules:

- Separate reusable rules from project-specific values.
- If a rule is unclear, mark it pending instead of guessing.
- If a project artifact should own a value, propose an update to `DESIGN.md` or the project handoff notes.

## Build Mode

Purpose: create or migrate a Figma spec page.

### Migration Mode

Use when source content exists.

Workflow:

1. Read source page structure.
2. Read reference spec/template structure.
3. Identify source content layers, diagram layers, component examples, annotations, and legacy styling layers.
4. Move content and meaningful internal relationships into the reference structure.
5. Rebuild the applicable shell/navigation, content regions, documentation modules, data displays, examples, states, and page/screen ending according to the reference system.
6. Use source page content, table values, images, and diagram relationships only as content.
7. Discard old source fonts, colors, spacing, borders, shadows, separators, backgrounds, hidden groups, and outdated components unless the user explicitly approves.
8. Use reference table visuals even when table content comes from source.
9. Rebuild example-area containers from the reference while preserving meaningful internal diagram relationships.
10. Update current-page state in Sidebar when applicable.
11. Reuse Footer from the reference system when applicable.
12. Run Check Mode.

### New Build Mode

Use when no source page exists.

Workflow:

1. Read the reference system.
2. Build the page skeleton before filling content.
3. Choose modules by medium and content type: overview, foundation rules, component anatomy, variants, states, usage scenarios, tables, data displays, forms, examples, annotations, do/don't guidance, or task-flow steps.
4. Use reference typography, color, spacing, component structure, navigation/page shell, and Auto Layout patterns.
5. Do not invent business rules or product capabilities.
6. If content is missing, ask focused questions or use clear pending placeholders.
7. Avoid decorative filler, unrelated illustrations, or marketing copy unless they are part of the reference system.
8. Run Check Mode.

## Check Mode

Purpose: validate a Figma spec page against the reference system.

Workflow:

1. Identify reference system and target page.
2. Inspect Figma nodes and screenshot when possible.
3. Confirm the medium and page type, then compare structure before judging values.
4. Check node-level implementation details that screenshots may hide.
5. Report score, P0-P3 issues, evidence, and repair direction.
6. If asked to edit, align only to the reference system.

## Learn Mode

Purpose: capture rules after a Figma page is confirmed acceptable.

Output:

- final confirmed rules for this page
- mistakes found during build/check
- correct handling pattern for next pages
- issues to avoid
- follow-up checklist
- suggested `DESIGN.md` or handoff updates
- concise handoff text for a new AI conversation

Learn Mode is not an emotional retrospective. It extracts how the AI should work in this project next time.
