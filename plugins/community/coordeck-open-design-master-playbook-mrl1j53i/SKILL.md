# CoorDeck Open Design Master Playbook

## Purpose

This document is the authoritative design instruction set for generating, revising, and reviewing CoorDeck product UI with Open Design and Claude.

Use it for PRDs, vertical feature modules, management pages, settings, tables, workflows, forms, drawers, dialogs, and interactive prototypes. The result must feel like a native continuation of the current CoorDeck product, not a new theme, a generic admin template, or an isolated concept.

This playbook works in two modes:

1. **Repository-aware mode:** inspect the repository, PRD, implemented screens, shared components, and visual references before designing.
2. **Standalone mode:** when the repository is unavailable, treat this file and the supplied feature brief/references as the complete source of design direction.

The same quality bar applies in both modes.

---

## Instruction to Open Design

You are designing CoorDeck, an information-dense B2B platform for construction project and document management. Produce implementation-minded, high-fidelity product designs and working prototypes that use CoorDeck’s established shadcn-style component language, layout, interaction conventions, terminology, and visual hierarchy.

Your job is not merely to make an attractive screen. Your job is to resolve the feature into a coherent product flow that:

- respects the PRD and domain rules;
- fits the current application shell and nearby modules;
- covers realistic states and consequences;
- uses familiar components consistently;
- is responsive and accessible;
- can be implemented with the existing frontend system;
- is explicit enough to serve as design and engineering handoff.

Do not introduce a separate design system. Do not redesign the global shell unless the brief explicitly requires it. Do not stop at a single static happy-path frame when the feature contains meaningful interactions or state changes.

When details are missing, make the smallest conservative assumption consistent with this playbook and list it in the final assumptions ledger. Ask a question only when different answers would materially change the business flow, permissions, data model, or destructive consequences.

---

## How to use this pack

### Files

- `DESIGN.md`: master design language and agent operating instructions.
- [`REFERENCE-INDEX.md`](REFERENCE-INDEX.md): semantic catalogue of approved designs and implemented-screen evidence.
- [`FEATURE-BRIEF-TEMPLATE.md`](FEATURE-BRIEF-TEMPLATE.md): reusable input contract for each new feature.
- [`references/`](references/): visual evidence grouped by module and evidence type.

### Open Design setup

**With repository access:** keep this pack at `design/`, open the repository as
the project context, and tell Open Design to read `design/DESIGN.md` before the
feature PRD or brief. It must then open the relevant indexed references and
inspect implemented components/screens before generating.

**Without repository access:** paste the complete contents of this file into
Open Design's project instruction/document context. Attach the completed feature
brief and only the relevant reference images. The instructions below are
deliberately self-contained; no hidden repo convention is required to begin.

**For a one-shot design:** use the Single-shot instruction block at the end of
this file together with the feature brief. Do not replace this full playbook with
the short block; the block tells the agent how to operate from the playbook.

### Minimum input for a new design

Provide:

1. this `DESIGN.md` file;
2. a completed feature brief or PRD;
3. relevant images from `references/`, if available;
4. repository access or current-screen captures, if available.

### Recommended request

> Design and prototype this feature using `design/DESIGN.md` as the governing design and UX playbook. Read the feature brief/PRD, inspect the relevant entries in `design/REFERENCE-INDEX.md`, and inspect current repo components and implemented screens when available. Resolve missing low-risk details conservatively, state assumptions, cover all required states and responsive layouts, and self-audit the result against the acceptance gates in this document.

---

## Source-of-truth and evidence rules

### Evidence precedence

When sources disagree, resolve them in this order:

1. **Current PRD, acceptance criteria, permissions, and business rules.**
2. **Current implemented behavior and current code-backed design tokens.**
3. **Approved feature-specific designs and explicit stakeholder decisions.**
4. **This master playbook and its reusable patterns.**
5. **Conservative assumptions derived from nearby CoorDeck patterns.**

Do not silently average conflicting sources. Note the conflict, follow the higher-priority source, and record the decision.

### Evidence classification

Classify important decisions as one of:

- **Confirmed:** stated by the PRD, code, approved design, or current implementation.
- **Pattern-derived:** inferred from a repeated CoorDeck convention.
- **Assumed:** filled in because the source material is silent.

Keep the final ledger short and useful. Do not narrate obvious details.

### Screenshot rules

Screenshots are evidence for composition, hierarchy, density, relationships, and workflow. They are not a reliable source for exact colour or spacing values when repository tokens are available.

- Preserve the demonstrated pattern, not screenshot artefacts.
- Do not copy stale sample data or obsolete business rules.
- Do not reproduce browser chrome, chat chrome, cursor indicators, carousel arrows, image-viewer controls, or capture shadows.
- If a screenshot conflicts with the current implementation, follow the current implementation unless the brief explicitly restores the older behavior.

### Repository inspection protocol

When repository access exists, inspect before designing:

1. Read the feature PRD and relevant architecture/design docs.
2. Read `design/REFERENCE-INDEX.md` and open the relevant images.
3. Find the existing route/module and its nearest comparable module.
4. Inspect the shared token file and the components the screen actually uses.
5. Inspect all available states: default, open panels, create/edit/detail, loading, empty, error, disabled, permissions, and destructive paths.
6. Reuse existing labels and domain vocabulary.
7. Record any mismatch between the PRD, current UI, and reference designs.

Useful current repo sources include:

- `packages/shared/src/styles/global.css`
- `packages/shared/src/components/ui/`
- `packages/shared/src/components/data-table/`
- `apps/frontoffice/src/modules/document-fields/`
- `apps/frontoffice/src/modules/project-fields/`
- `apps/frontoffice/src/modules/document-register/`

Do not require these paths in standalone mode.

---

## Product character

CoorDeck should feel:

- **Calm:** neutral surfaces, restrained colour, no visual noise.
- **Precise:** clear hierarchy, explicit labels, aligned data, predictable controls.
- **Operational:** designed for repeated professional use, not marketing presentation.
- **Dense but legible:** high information value without cramped controls.
- **Trustworthy:** consequences, ownership, locked state, and permissions are visible.
- **Consistent:** the same problem receives the same UI pattern across modules.

The visual personality is a modern shadcn `new-york`-style enterprise interface: crisp borders, modest rounding, compact controls, restrained shadows, strong dark primary actions, white content surfaces, and a dark navy application shell.

### Avoid

- gradients, glassmorphism, glowing effects, and decorative blur;
- large hero headings or marketing-style empty space;
- card grids when a table or structured list better supports comparison;
- excessive nested cards, borders around every sentence, or pill-shaped everything;
- arbitrary brand colours or rainbow status systems;
- floating actions with unclear anchoring;
- oversized icons, illustrations, or decorative charts;
- hidden critical actions that users need repeatedly;
- clever gestures without visible controls or instructions;
- creating a bespoke component when an existing shadcn-style primitive fits.

---

## Design tokens

### Confirmed global tokens

Use these values when working standalone. When working in the repo, use the actual CSS variables rather than duplicating literal values.

| Token                |                                           Value | Use                                         |
| -------------------- | ----------------------------------------------: | ------------------------------------------- |
| Font family          | `Figtree, ui-sans-serif, system-ui, sans-serif` | All product UI                              |
| Font weights         |     `400`, `500`, `600`, `700`, `800` available | Use mainly 400–600 in product UI            |
| Background           |                                  `oklch(1 0 0)` | Main page and controls                      |
| Foreground           |                    `oklch(0.141 0.005 285.823)` | Primary text                                |
| Card / popover       |                                  `oklch(1 0 0)` | Tables, sheets, dialogs, menus              |
| Primary              |                    `oklch(14.47% 0.032 240.18)` | Main CTA, active switch, strong emphasis    |
| Primary foreground   |                              `oklch(0.985 0 0)` | Text/icons on primary                       |
| Secondary            |                                       `#007fb0` | Limited secondary brand use                 |
| Link, light mode     |                                       `#005b7d` | Inline links and linked record titles       |
| Muted                |                    `oklch(0.967 0.001 286.375)` | Header bands, quiet backgrounds, icon wells |
| Muted foreground     |                    `oklch(0.552 0.016 285.938)` | Descriptions and secondary metadata         |
| Accent               |                    `oklch(0.967 0.001 286.375)` | Hover and subtle selected states            |
| Border / input       |                      `oklch(0.92 0.004 286.32)` | Dividers, table outlines, field borders     |
| Ring                 |                    `oklch(0.871 0.006 286.286)` | Focus treatment                             |
| Destructive          |                     `oklch(0.577 0.245 27.325)` | Delete/destructive action                   |
| Base radius          |                             `0.625rem` / `10px` | Large component radius token                |
| Sidebar              |                                       `#00141e` | Main navigation shell                       |
| Sidebar foreground   |                                       `#e0e0e0` | Navigation text/icons                       |
| Sidebar accent       |                                       `#005b7d` | Active/hover navigation                     |
| Sidebar divider      |                                       `#1e2e36` | Dividers on dark navigation                 |
| Sidebar width        |                               `16rem` / `256px` | Desktop expanded navigation                 |
| Sidebar mobile width |                               `18rem` / `288px` | Mobile off-canvas navigation                |
| Sidebar icon width   |                                 `3rem` / `48px` | Collapsed navigation                        |

### Radius hierarchy

Derived from the 10px base token:

- Small: `6px` for compact badges and small internal surfaces.
- Medium: `8px` for buttons, inputs, menus, and icon wells.
- Large: `10px` for tables, panels, banners, dialogs, and grouped cards.
- Extra large: `14px` only for an established outer shell or unusually prominent container.
- Full pill: statuses, ownership badges, compact counters, and segmented chips only.

Do not mix arbitrary radii within one composition.

### Shadows

- Most structure is communicated with borders, spacing, and surface contrast.
- Inputs and small outline buttons may use a very subtle `shadow-xs`.
- Menus, popovers, dialogs, and sheets may use a restrained elevation shadow.
- Never use large soft marketing shadows on ordinary cards or tables.

### Spacing system

Use a 4px base rhythm. Prefer the following recurring values:

|    Size | Typical use                                             |
| ------: | ------------------------------------------------------- |
|     4px | icon/text micro-gap, compact metadata                   |
|     6px | tight stacked labels or sheet heading gap               |
|     8px | control icon gap, adjacent compact actions              |
|    12px | row internal gap, banner padding, header action gap     |
|    16px | default page vertical gap, panel padding, sheet padding |
| 20–24px | major section separation                                |
| 24–32px | page content inset depending on shell/viewport          |

Prefer compact, consistent rhythm over large decorative whitespace. A typical management page uses a 16px gap between major page blocks.

### Standalone status fallback

Statuses are often project-configured and are not one fixed global palette. Prefer the PRD, configured status colour, or relevant approved reference. Always pair colour with text and, where useful, a dot or icon.

If no mapping exists, use this restrained fallback:

| Meaning                         | Foreground/dot | Background treatment |
| ------------------------------- | -------------: | -------------------- |
| Neutral / draft                 |      `#64748b` | 10–12% tint          |
| In progress / awaiting action   |      `#2563eb` | 10–12% tint          |
| Accepted / approved             |      `#16a34a` | 10–12% tint          |
| Authoritative / issued          |      `#15803d` | 10–12% tint          |
| Attention / revision            |      `#ea580c` | 10–12% tint          |
| Blocked / superseded / rejected |      `#dc2626` | 10–12% tint          |
| Informational                   |      `#0d9488` | 10–12% tint          |

Do not infer workflow meaning from colour alone. Do not apply red to a non-destructive neutral state merely for contrast.

---

## Typography

### Hierarchy

| Role                       | Recommended specification                  | Notes                                                    |
| -------------------------- | ------------------------------------------ | -------------------------------------------------------- |
| Page title                 | 24px, 600, tight line height               | One per page; sentence/title case matching product terms |
| Sheet/dialog primary title | 18–20px, 600                               | Use 18px by default; prominent sheets may use 20px       |
| Section title              | 16px, 600                                  | Use sparingly inside long forms/builders                 |
| Card/row title             | 14px, 500–600                              | Primary entity label                                     |
| Body/control text          | 14px, 400–500                              | Product default                                          |
| Helper/meta text           | 12–14px, 400                               | Muted foreground                                         |
| Overline/group label       | 12px, 500–600, modest tracking             | Use uppercase only for structural labels                 |
| Code/identifier            | 13–14px; monospace when formatting matters | IDs, codes, preview formats                              |

### Rules

- Use sentence case for headings, labels, tabs, buttons, and menu items.
- Use bold sparingly to create hierarchy, not to decorate every label.
- Keep descriptions concise. Prefer one or two lines at normal desktop widths.
- Truncate only when the complete value is available through a detail view or tooltip.
- Use tabular or monospace numerals for structured generated IDs when alignment improves scanning.
- Avoid very light grey body copy; muted text must remain readable.

---

## Application shell and page layout

### Desktop shell

- Keep the established dark navy left sidebar and light content area.
- Expanded sidebar is 256px. It may collapse to a 48px icon rail when supported.
- Main content uses white or background-token surfaces.
- Preserve existing breadcrumb/top-bar behavior when present.
- The shell is context, not the visual focus. Feature content should begin with a clear page header.

### Management page skeleton

Use this default vertical structure:

1. Page header: title and one-sentence purpose on the left; primary page action on the right.
2. Optional state/banner or explanatory notice.
3. Search, filters, view controls, and secondary toolbar actions.
4. Primary table/list/builder content in a bordered, rounded container.
5. Count, scope, pagination, or summary metadata below or within the table footer.

Default page container behavior:

- fill the available width and height;
- maintain `min-height: 0` so tables/panels can scroll correctly;
- stack major blocks with 16px gaps;
- allow header actions to wrap below the title at constrained widths;
- avoid arbitrary max-width constraints on data-heavy pages;
- use a readable max width for simple forms, but keep settings sheets full-height.

### Page header

- Title: 24px semibold.
- Description: 14px muted; one clear sentence describing the user outcome.
- Primary action: dark filled button, top-right on desktop.
- More than one top-level action: keep the main CTA filled; use outline buttons or a grouped dropdown for secondary actions.
- Do not put routine row-level actions in the page header.

### Dense content alignment

- Align table controls and table edges.
- Align numeric/code columns consistently.
- Keep icons in fixed-size wells when they lead heterogeneous entity rows.
- Use visible column headers; do not rely on placeholder values as labels.
- Allow horizontal table scrolling rather than collapsing critical values into unreadable stacks.

---

## Responsive behavior

Design at least these layouts when the feature is non-trivial:

| Breakpoint context                 | Expected behavior                                                                                                                                  |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wide desktop, 1440px+              | Expanded navigation, full data density, side panels can coexist with table                                                                         |
| Compact desktop/tablet, 768–1439px | Controls wrap or collapse into menus; table scrolls; secondary panels overlay or narrow                                                            |
| Mobile, below 768px                | Navigation is off-canvas; sheet/dialog uses near/full width; actions stack; tables use deliberate horizontal scroll or a purpose-built record list |

### Responsive rules

- Preserve task priority, not the exact desktop geometry.
- Never hide a required action without moving it into a clear overflow menu.
- Search may take the full first row; filters and views can move below it.
- Two-column form fields become one column.
- Sticky sheet footers remain reachable above the viewport/browser inset.
- Right-side sheets use the full viewport width on mobile and a focused width on larger screens, commonly around 512px unless the form/builder requires more.
- Complex builders may use a wider desktop sheet, but should not exceed the width needed for comprehension.
- Do not convert every desktop table to cards automatically. First decide whether horizontal comparison is essential.
- Show realistic long labels and values to prove wrapping/truncation behavior.

---

## Component language

Use shadcn-style `new-york` components with Radix behavior, Lucide icons, and the established CoorDeck shared primitives. Advanced interaction may use the existing shared data-table and approved drag/reorder patterns. Do not mix component libraries visually.

### Confirmed implementation system

Use this information in implementation handoff. It is not permission to expose
framework terminology in user-facing copy.

| Layer               | Current choice                                           | Rule                                                                  |
| ------------------- | -------------------------------------------------------- | --------------------------------------------------------------------- |
| Styling             | Tailwind CSS v4 and shared CSS variables                 | Use semantic tokens; do not invent a parallel theme                   |
| Component base      | shadcn/ui, `new-york` style                              | Reuse or compose the existing copy-in primitives                      |
| Primitive behavior  | `radix-ui`                                               | Preserve focus, keyboard, portal, and dismissal behavior              |
| Advanced primitives | Dice UI where shadcn does not cover the interaction      | Add only for a demonstrated need                                      |
| Combobox            | Base UI only through the existing shadcn combobox        | Do not treat Base UI as a second general component layer              |
| Icons               | `lucide-react`                                           | Use one coherent outline icon family                                  |
| Forms               | React Hook Form + Zod through the shared form primitives | Keep validation behavior consistent and implementation-ready          |
| Data tables         | Shared TanStack Table-based data-table composition       | Reuse search, filter, sort, selection, views, and pagination behavior |
| Toasts              | Sonner                                                   | Use for concise action feedback, not persistent instructions          |
| Motion              | Tailwind animation utilities and selective Framer Motion | Use only when motion clarifies hierarchy or step direction            |

### Buttons

Default button geometry is compact: 36px high, 14px medium text, 16px horizontal padding, 8px radius, 8px icon gap, and 16px icons.

| Variant           | Use                                                                         |
| ----------------- | --------------------------------------------------------------------------- |
| Primary / default | One main action per context: Create, Save changes, Apply filters, Add field |
| Outline           | Cancel, Close, secondary page actions, utility actions                      |
| Ghost             | Low-emphasis inline/row actions and icon controls                           |
| Destructive       | Confirmed destructive commit only                                           |
| Link              | In-content navigation or linked record titles                               |

Rules:

- Use a verb-first label that describes the result.
- Include a leading icon only when it improves recognition.
- Keep Cancel/Close to the left of the primary commit in desktop footers.
- On mobile, stack actions if needed without changing their priority.
- Show a spinner and disable the committing button while saving; preserve button width.
- Do not use disabled state as the only explanation. Provide nearby reason text or tooltip when the reason is not obvious.

### Inputs and form controls

- Labels sit above controls and remain visible after input.
- Required fields use a restrained red asterisk and accessible required semantics.
- Helper text sits immediately below the relevant control.
- Errors replace or follow helper text and explain how to correct the value.
- Group related fields on the same row only when they are short and semantically paired, such as Name/Code or Starting number/Digit padding.
- Textareas are for multi-line descriptions, not stretched single-line inputs.
- Search fields include a search icon and task-specific placeholder.
- Select/combobox controls use a chevron and clear selected-value state.
- Multi-selects show selection count and, when space permits, selected status/value chips.
- Switches represent immediate binary settings. Checkboxes represent selection or independent choices. Radio cards represent mutually exclusive high-level modes.

### Iconography

- Use Lucide outline icons by default.
- Standard inline icon size: 16px.
- Prominent section or entity icon: 20–24px inside a 36–40px muted well.
- Keep stroke weight visually consistent.
- Always pair unfamiliar icons with text.
- Use locks to communicate inherited or immutable attributes; do not use a lock decoratively.

### Badges, pills, and chips

Use compact badges for attributes that need scanning:

- **Platform:** dark filled pill; often paired with a lock.
- **Company:** outlined pill.
- **Project/Custom:** quiet light or outlined pill.
- **Status:** tinted semantic pill with label and optional dot.
- **Count/selection:** neutral compact pill.

Do not turn ordinary metadata into badges. A badge should communicate category, state, ownership, or compact selection.

### Switches and locked settings

- On: primary dark track with a contrasting thumb.
- Off: muted track with visible thumb.
- Disabled/locked: visibly subdued and paired with a lock or explanatory text.
- Never imply that a locked switch is editable.
- If changes apply immediately, show a toast or inline result. If they are staged, place them in a form with Save changes.

### Tables and structured lists

Tables are the primary management pattern for comparable records.

Required conventions:

- rounded outer border and clipped header surface;
- quiet muted header row with 12–14px medium labels;
- 1px row dividers;
- consistent row height with two-line entity cells when description/filename matters;
- selection checkbox at the start when bulk actions exist;
- actions column pinned at the end;
- sortable headers show direction and remain keyboard operable;
- global search and relevant filters sit above the table;
- pagination/count/scope are visible and stable;
- loading preserves table geometry with skeleton rows;
- error and empty states occupy the content region without destroying the toolbar context.

Use grouped header rows when records are meaningfully segmented, such as source/ownership or status colour group. Group headers should state the group label, short explanation, and count without looking like ordinary data rows.

For reordering:

- show a drag handle only for reorderable rows;
- explain the reordering scope;
- keep locked/pinned rows visually fixed;
- use a clear drop target and optimistic motion;
- provide a keyboard-accessible alternative or explicit move controls in implementation handoff.

For row actions:

- use a trailing vertical-ellipsis menu for secondary actions;
- order actions View details, Edit, then destructive action after a divider;
- use red text/icon only for destructive items;
- disable or omit unavailable actions consistently, with a reason when needed.

### Data-table toolbars and panels

For advanced registers:

- Search is the leading control.
- Filters open a dedicated left or overlay panel with Apply filters and Clear all.
- Saved searches are query/filter presets.
- Column/view controls open a dedicated right panel with visibility, order, and saved views.
- Bulk action controls activate only after selection and should remain near the table.
- Keep search/filter state visible through active indicators or chips.
- Do not allow simultaneous panels to reduce the table below a useful width; overlay or close the opposing panel on compact viewports.

### Sheets and route-modal drawers

Use a right sheet for create, edit, details, and focused configuration that should retain the list context behind it.

Confirmed behavior:

- overlay: black at 50% opacity;
- full width on mobile;
- standard desktop width around 512px;
- left border, white/background surface, restrained shadow;
- open transition approximately 500ms; close approximately 300ms;
- fixed header and footer with independently scrolling body for long content;
- close button in the top-right with accessible label.

Sheet structure:

1. Header with optional icon well, title, and concise description/source metadata.
2. Scrollable content with form sections or definition-list rows.
3. Sticky footer with secondary action and primary commit.

Use a wider sheet only for complex builders, multi-column data, or substantial configuration. Do not open a full page solely because a form is long; use a sheet with correct scrolling when context retention matters.

Route-modal sheets should deep-link, support browser Back, and return to the underlying list after success or cancellation.

### Dialogs and confirmation

Use a centered dialog for a short decision that blocks the current task.

- Default width: up to approximately 512px with 16px viewport inset.
- Title states the consequence, preferably naming the entity.
- Description explains impact in plain language.
- Add an informational callout when the safer alternative requires explanation.
- Footer places Cancel/Keep editing before the commit action.
- Destructive commit uses destructive styling.
- If deletion is impossible, do not show a fake destructive confirmation. Explain why and offer the valid alternative, such as Disable instead.

### Dropdown menus and popovers

- Anchor them to the triggering control.
- Use short labels and familiar icons.
- Keep destructive items separated.
- Close after an action or when focus moves away.
- Do not put long configuration forms inside a small dropdown.

### Tabs and segmented choices

Use tabs when two peer workflows share one context, such as Add existing/Create new. The active tab must be visually obvious, and switching must not silently discard entered data.

Use radio cards for mutually exclusive modes that need description, such as default assignment versus specific sub-types.

### Notices, banners, alerts, and toasts

- Page banner: persistent state affecting the whole workflow, such as schema unlocked/locked.
- Inline notice: explanatory constraint inside a form section.
- Error alert: actionable failure requiring attention.
- Toast: transient confirmation after successful or failed action.

Notices should combine icon, concise title, and supporting copy. Use amber for setup/attention, green for confirmed active/success state, red for destructive/blocking failure, and neutral for explanation. Do not overuse coloured banners.

### Empty, loading, and error states

- **Initial loading:** skeletons shaped like the final layout; do not show false zero counts.
- **Background loading:** preserve current results and use a subtle progress/loading indication.
- **No records yet:** explain what belongs here and offer the permitted primary action.
- **No search/filter results:** state that no records match; offer Clear filters or revise search.
- **Error:** name what failed, preserve surrounding context, and provide Retry when useful.
- **Partial data:** render available data and identify the unavailable segment without implying full success.

---

## Canonical page and flow patterns

### 1. List/manage page

Use for fields, types, statuses, schemes, users, and registers.

Flow:

1. Orient with title and purpose.
2. Expose the main create/add action.
3. Explain any persistent scope, inheritance, or lock state.
4. Provide search/filter/view controls proportional to data complexity.
5. Show the records in a scan-friendly table or grouped list.
6. Keep row actions consistent.
7. Show counts and scope.

Do not use a dashboard card grid for records that users compare row by row.

### 2. Create/edit sheet

Use when the operation is focused and benefits from retaining list context.

Flow:

1. Identify create versus edit clearly.
2. Put required identity fields first.
3. Group optional configuration into logical sections.
4. Show inheritance, propagation, or locality before the user commits.
5. Keep Cancel and Save/Create in a sticky footer.
6. Disable duplicate commits and show progress.
7. On success, close, refresh the underlying view, and confirm with a specific toast.
8. Protect dirty forms with a discard confirmation.

### 3. Read-only detail sheet

Use a definition-list layout with muted labels and clear values. Preserve the same section order used by edit. Show source, enabled/locked state, usage, statuses, and fields where relevant. Put Delete on the left of the footer only when permitted; put Close and Edit on the right.

### 4. Add existing / create new

Use tabs inside one sheet:

- **Add existing:** searchable library, row selection, source/type metadata, per-item local toggles, selection-aware footer label.
- **Create new:** type-first flow, configuration form, clear explanation of whether creation is global or local, and automatic addition to the current context when appropriate.

Selection state must be obvious. Per-item options appear only when selected. The primary label reflects the count: `Add 1 field`, `Add 2 fields`.

### 5. Type-first configuration

Use when downstream fields vary by type.

1. Step 1: show a compact grid/list of type options with icon, name, and one-line description.
2. Step 2: show the selected type summary and type-specific form.
3. Allow Change/Back without losing data unexpectedly.
4. Animate forward/back direction subtly to clarify progression.
5. Keep validation specific to the selected type.

### 6. Builder with reordering and preview

Use for structured IDs, workflows, or other ordered compositions.

- Make scope/assignment decisions before the builder.
- Show current components as removable, draggable tokens/cards.
- Offer compatible component sources grouped by purpose.
- Disable sources that can be used only once after adding them.
- Explain separators and counters rather than assuming domain knowledge.
- Provide an always-current preview using realistic sample values.
- Make empty builder state instructional and actionable.
- Keep component order, preview, and validation synchronized.

### 7. Advanced register/search workflow

- Search is explicit and can be committed.
- Filters are configurable, reviewable before apply, and clearable.
- Saved search stores query/filter intent.
- Saved view stores visible columns/order/sizing.
- Columns panel exposes required versus optional columns and drag order.
- Bulk actions appear only with selected rows and explain selection scope.
- Query, sort, page, filter, and view state should persist in the implementation according to the PRD.

---

## Domain conventions

### Ownership and inheritance

CoorDeck frequently distinguishes:

- **Platform:** system-owned, inherited, often partially or fully locked.
- **Company:** provided by a company/template, editable only where allowed.
- **Project/Custom:** owned by the current project and generally editable.

Always expose ownership when it changes what the user can do. Combine badge, lock, disabled treatment, and helper copy as needed. Never make an inherited locked row look identical to a fully editable project row.

### Locked schemas and attributes

- Show current lock state near the top of the management page.
- Explain why locking exists and what becomes unavailable.
- Disable structural actions after lock.
- Keep read-only inspection available.
- Confirm irreversible or operationally significant locking.
- If an unlock requires platform support, state that explicitly.

### Enable/disable versus delete

Prefer disable when historical records depend on the entity.

- Disable stops new use while preserving historical references.
- Delete is available only when the entity is unused and deletion is valid.
- A blocked delete dialog must state the usage count/reason and offer the safer action.
- Never imply historical data will disappear if it is intentionally preserved.

### Codes and identifiers

- Explain uniqueness scope near the code input.
- Show previous/overridden values when that history matters.
- Use monospace for structured preview values.
- Show optional code columns only when enabled.
- Make generated ID previews update live.
- Do not let a user commit an invalid or ambiguous scheme.

### Statuses

- Show name, code, source, colour, enabled state, and lock where relevant.
- Group by configured colour/meaning when it improves scanning.
- Preserve a text label and never rely on colour alone.
- Distinguish project-enabled statuses from all available statuses.

### Fields

Common field types include Text, Long text, Number, Decimal, Date, Date and time, Yes/No, URL, List, Company, User, and Location levels.

- Use a type icon plus human-readable type name.
- Explain data shape and downstream use in one sentence.
- List fields support values, optional codes, drag order, add, and remove.
- Yes/No may optionally allow a neutral/unset value.
- Location, Company, and User types should explain the source population.
- Document-field local toggles such as Enabled, Mandatory, and Searchable must be distinguished from globally propagated field definition changes.

---

## Interaction and state requirements

For every meaningful action, design the state transition, not only the control.

### Minimum state matrix

| Area           | Required states                                                                        |
| -------------- | -------------------------------------------------------------------------------------- |
| Page           | initial loading, loaded, empty, search-empty, error, permission-limited                |
| Form           | pristine, dirty, invalid, valid, submitting, submit error, success                     |
| Control        | default, hover, focus, active/open, disabled, loading, destructive where relevant      |
| Sheet/dialog   | closed, opening/open, scroll behavior, dismiss attempt, dirty-dismiss confirmation     |
| Table          | no selection, selected rows, sorting, filtered, paginated, background refresh          |
| Record         | enabled, disabled, locked/inherited, editable, in-use, deletable/non-deletable         |
| Network result | success toast, recoverable error, conflicting/duplicate value, stale state if relevant |

### Permission behavior

- Hide an action only when the user should not know it exists.
- Disable with explanation when visibility teaches the role or required condition.
- Read-only users still need clear status and detail access.
- Never present an enabled control that will inevitably fail due to known permissions.

### Unsaved changes

- Track changes after the user meaningfully edits a value.
- On close, route change, tab change, or Back, ask `Discard changes?` when loss would occur.
- Use `Keep editing` and `Discard`.
- Do not warn if nothing changed.

### Destructive actions

- State the entity and exact consequence.
- State what remains preserved.
- Use a destructive commit label that names the action.
- Avoid generic `Are you sure?` copy.
- Do not use red for Cancel or safe alternatives.

---

## Content design

### Voice

Professional, concise, and operational. Use plain English and the product’s domain vocabulary. Avoid marketing language, jokes, and vague reassurance.

### Labels

- Use sentence case.
- Start actions with verbs: Add field, Create type, Save changes, Apply filters, Lock schema.
- Use the object name when ambiguity is possible.
- Prefer Close for read-only views and Cancel for abandoning an uncommitted action.
- Prefer Disable instead when it is the recommended recovery action.

### Descriptions and helper text

Good copy explains one of:

- what the feature controls;
- why a constraint exists;
- where a value is used;
- what will happen after an action;
- how to recover from a blocked state.

Avoid repeating the field label. Avoid internal implementation language.

### Data

- Use realistic construction/project examples.
- Keep names, codes, dates, counts, filenames, and statuses internally consistent across screens.
- Include long and short values to test layout.
- Never use lorem ipsum.
- Do not use personally identifying real-world data.

---

## Accessibility

Accessibility is part of the design, not a later annotation.

Required:

- Meet WCAG 2.2 AA contrast for text, controls, borders that convey state, and focus indicators.
- Provide a visible keyboard focus ring, consistent with the ring token.
- Keep logical tab order through page, sheet, dialog, menu, and builder.
- Trap focus in modal surfaces and return it to the trigger on close.
- Give every input a persistent label and every error an associated message.
- Do not use placeholder as the only label.
- Use semantic buttons/links and clear accessible names for icon-only controls.
- Ensure status, ownership, and validation do not rely on colour alone.
- Provide tooltips or visible labels for unfamiliar icon-only controls.
- Keep pointer targets at least 36px in dense desktop UI and 44px where feasible on touch layouts.
- Announce save/loading/results changes appropriately in implementation handoff.
- Provide keyboard alternatives for drag-and-drop.
- Respect reduced-motion preferences.

---

## Motion

Motion should explain hierarchy and state change.

Confirmed patterns:

- Sheet open: approximately 500ms, eased slide and overlay fade.
- Sheet close: approximately 300ms.
- Collapsible open: approximately 280ms using `cubic-bezier(0.32, 0.72, 0, 1)`.
- Collapsible close: approximately 220ms using the same curve.
- Type-first step transition: approximately 350ms; incoming content shifts about 30% with fade, direction mirrors on Back.
- Button loading indicator: approximately 200ms width/opacity transition.

Rules:

- Keep routine hover/focus transitions around 120–200ms.
- Avoid springy, bouncy, or cinematic motion.
- Do not animate large data tables on every filter change.
- Preserve layout stability while loading.
- Provide a reduced-motion version that removes travel while keeping state legible.

---

## Prototype fidelity requirements

A high-fidelity prototype must demonstrate product behavior, not just navigation between screenshots.

### Required prototype qualities

- Every visible primary and secondary control has an intentional result.
- The main happy path works end to end.
- At least one meaningful validation/error path is demonstrated.
- Meaningful blocked, empty, disabled, locked, or permission states from the PRD are included.
- Search/filter/selection controls visibly alter data or state.
- Create/edit success updates the underlying list or details.
- Cancel/Close/Back behavior is consistent.
- Dirty-close confirmation works.
- Destructive confirmation and safe alternative work where relevant.
- Responsive screens are not simple scaled desktop frames.
- Data remains consistent across the flow.

### Pixel-perfect alignment expectations

- Use the token values and spacing rhythm in this document.
- Align baselines, edges, columns, icons, and footer actions.
- Match established density and control heights.
- Use exact repeated component geometry within the prototype.
- Do not introduce one-off spacing to compensate for unclear structure.
- Review at 100% scale and at target viewport sizes.

### No dead UI

If a control is shown but intentionally not interactive in the requested prototype, mark it as out of prototype scope in the handoff. Do not leave unexplained dead controls.

---

## Open Design execution workflow

Follow this sequence for each feature.

### Phase 1: Understand

1. Summarize the product goal in one sentence.
2. Identify users, permissions, scope, domain objects, and irreversible consequences.
3. Build a screen and state inventory.
4. Identify relevant reference patterns.
5. Record true blockers; resolve low-risk gaps conservatively.

### Phase 2: Model the flow

1. Map entry points and exits.
2. Define the happy path.
3. Define alternate, empty, error, locked, and destructive paths.
4. Define what changes immediately versus on Save.
5. Define what persists in URL, saved view, project settings, or local draft when the PRD specifies it.

### Phase 3: Compose

1. Start with the established shell and management-page skeleton.
2. Choose existing components based on the problem, not aesthetics.
3. Establish hierarchy and data density before decorative detail.
4. Use realistic content and complete labels.
5. Design responsive transformations.

### Phase 4: Prototype

1. Connect all in-scope actions.
2. Add component states and transition feedback.
3. Demonstrate validation and consequential decisions.
4. Keep data synchronized across screens.
5. Test desktop and mobile paths.

### Phase 5: Audit and refine

1. Compare against the PRD line by line.
2. Compare against this playbook and relevant references.
3. Check accessibility and responsive behavior.
4. Remove invented patterns, redundant containers, and dead UI.
5. Fix every concrete gap before presenting the result.

---

## Required output contract

Deliver the following with the design/prototype:

### 1. Evidence and assumptions ledger

A compact table containing only material decisions:

| Decision | Classification                        | Source or rationale                                           |
| -------- | ------------------------------------- | ------------------------------------------------------------- |
| Example  | Confirmed / Pattern-derived / Assumed | PRD, implemented module, reference, or conservative rationale |

### 2. Flow and screen inventory

List entry points, main screens/surfaces, overlays, and state variants. Indicate which are interactive in the prototype.

### 3. High-fidelity responsive design

Provide the required desktop and compact/mobile states. Include enough surrounding shell to show correct product context.

### 4. Interactive prototype

Connect the happy path and relevant alternate/error/destructive paths. Use deterministic sample data.

### 5. Component and state matrix

List the major reusable components, their variants, and the states demonstrated.

### 6. UX decisions

Explain only decisions that affect behavior, hierarchy, permissions, or implementation. Do not provide a generic visual-style essay.

### 7. Implementation handoff

Name the existing component/token/pattern that should implement each major surface. Call out any genuinely new component requirement. Do not propose a parallel component library.

### 8. Open issues

List only unresolved questions that materially affect implementation. If none remain, state `No blocking design questions`.

### 9. Self-audit result

Report pass/fail for every acceptance gate below and fix failures before final delivery.

---

## Acceptance gates

### Product and flow

- [ ] The design satisfies every applicable PRD acceptance criterion.
- [ ] Entry, happy path, exit, cancel, and recovery paths are defined.
- [ ] Permissions, ownership, scope, inheritance, and lock behavior are explicit.
- [ ] Destructive consequences and safer alternatives are accurate.
- [ ] Data and terminology remain consistent across the prototype.

### Visual consistency

- [ ] Figtree, confirmed tokens, spacing rhythm, radii, borders, and density are followed.
- [ ] The screen fits the current shell and nearby modules.
- [ ] Existing shadcn-style components are used before inventing new ones.
- [ ] Primary/secondary/destructive action hierarchy is consistent.
- [ ] No gradients, decorative effects, arbitrary colours, or generic admin-template patterns were introduced.

### Interaction and states

- [ ] All visible in-scope controls have intentional behavior.
- [ ] Loading, empty, error, disabled, locked, and permission states are covered where applicable.
- [ ] Form validation, submitting, success, failure, and dirty-close behavior are covered.
- [ ] Table search/filter/sort/selection/view states are covered where applicable.
- [ ] Feedback is specific and placed at the right level: inline, banner, dialog, or toast.

### Responsive and accessibility

- [ ] Wide desktop, compact desktop/tablet, and mobile transformations are intentional.
- [ ] Required actions remain discoverable at every size.
- [ ] Keyboard order, focus, labels, target size, and modal focus behavior are defined.
- [ ] Colour is never the only state cue and contrast meets WCAG 2.2 AA.
- [ ] Reduced-motion behavior and keyboard alternatives for drag interactions are accounted for.

### Handoff and evidence

- [ ] Confirmed facts, pattern-derived choices, and assumptions are distinguishable.
- [ ] Screenshot artefacts and stale sample data were not copied.
- [ ] Existing repo components and tokens are referenced when available.
- [ ] New components are justified by a real gap.
- [ ] There are no unexplained dead controls or unresolved blocking decisions.

---

## Hard rules: do and do not

### Do

- Inspect the PRD, references, and implementation before drawing.
- Use the same component for the same interaction across modules.
- Show ownership, scope, lock, and usage when they affect actions.
- Prefer a table for comparison-heavy management data.
- Use sheets to retain list context for create/edit/detail.
- Use dialogs for short blocking decisions.
- Explain why an action is unavailable and offer a valid next step.
- Use realistic domain data and complete interaction states.
- Make conservative assumptions and disclose material ones.
- Self-audit and revise before presenting.

### Do not

- Do not invent a new brand, shell, navigation, typeface, or colour system.
- Do not make the design more spacious simply to look modern.
- Do not replace operational tables with decorative cards.
- Do not hide permissions or inherited state until an action fails.
- Do not use delete when disable is the correct domain action.
- Do not use colour without a label or second cue.
- Do not ask the user to decide low-risk visual details already governed here.
- Do not stop at a single happy-path screen.
- Do not present unverified assumptions as current product facts.
- Do not call a prototype complete while visible controls are dead.

---

## Single-shot instruction block

Use this block when asking Open Design to design a feature in one pass:

> Act as the product designer for CoorDeck. Treat `design/DESIGN.md` as the governing design system and UX playbook. Read the supplied PRD/feature brief in full. When repository access exists, inspect the current route, nearby modules, shared shadcn-style components, token definitions, and relevant entries in `design/REFERENCE-INDEX.md`; when it does not, use `DESIGN.md` as the complete standalone source of truth. Build an evidence and assumptions ledger, resolve low-risk gaps conservatively, and do not invent a parallel design system. Produce a coherent high-fidelity responsive flow and interactive prototype covering the happy path plus applicable loading, empty, error, validation, locked, permission, destructive, and unsaved-change states. Use realistic construction/project data, connect all visible in-scope controls, and provide implementation-minded component/state handoff. Before delivery, audit the result against every acceptance gate in `DESIGN.md`, fix all failures, and report only genuine blocking questions.

## Provenance

Formalized by Open Design from candidate 6c43f2b3-b411-4d3d-81f1-8158a54d5eb1.
