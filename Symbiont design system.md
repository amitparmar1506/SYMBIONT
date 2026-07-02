# Symbiont Design System (SDS)
**Codename:** Continuum
**Version:** 1.0.0
**Owner:** Design Systems Team
**Inspiration Lineage:** Linear (density & speed), Stripe (clarity & trust), Apple (craft & motion), Vercel (contrast & minimalism), Raycast (keyboard-first interaction), Notion (flexible content composition)

---

## 0. Design Philosophy

Symbiont products are used by engineers, scientists, and operators who value **speed, precision, and trust**. The system is built on five non-negotiable principles:

1. **Keyboard-first, mouse-optional.** Every interactive surface must be fully operable without a pointer.
2. **Density with clarity.** Interfaces favor information density (Linear/Raycast) but never sacrifice legibility or breathing room (Apple).
3. **Motion communicates state, not decoration.** Every animation must answer "what changed?"
4. **One visual language, two luminance modes.** Dark and light themes are first-class, derived from the same semantic token graph — never hardcoded per-theme components.
5. **Accessible by default, not by request.** WCAG 2.2 AA is the floor; AAA contrast targets are used for body text where feasible.

---

## 1. Design Tokens

Tokens are structured in three layers: **Primitive → Semantic → Component**. Components never reference primitives directly.

```
Primitive Tokens (raw values)
   └─ Semantic Tokens (intent: color-bg-surface, color-text-primary)
        └─ Component Tokens (button-bg-default, table-row-hover)
```

### 1.1 Color Primitives

```css
/* Neutral Scale (Warm-neutral, Apple/Linear-inspired) */
--sf-gray-0: #FFFFFF;
--sf-gray-25: #FCFCFD;
--sf-gray-50: #F7F8F9;
--sf-gray-100: #EEF0F2;
--sf-gray-200: #E1E4E8;
--sf-gray-300: #C6CBD1;
--sf-gray-400: #9AA1AC;
--sf-gray-500: #6B7280;
--sf-gray-600: #4B5563;
--sf-gray-700: #363B42;
--sf-gray-800: #23262B;
--sf-gray-900: #17181C;
--sf-gray-950: #0D0E11;
--sf-gray-1000: #000000;

/* Brand */
--sf-brand-50:  #EFF1FF;
--sf-brand-300: #9AA5FF;
--sf-brand-500: #5B6CFF;  /* Primary brand */
--sf-brand-600: #4451DB;
--sf-brand-700: #333EB0;

/* Semantic Hues */
--sf-green-500: #17B26A;   /* success */
--sf-amber-500: #F79009;   /* warning */
--sf-red-500:   #F04438;   /* danger */
--sf-blue-500:  #2E90FA;   /* info */
--sf-violet-500:#7A5AF8;   /* AI/plugin accent */
```

### 1.2 Semantic Color Tokens (Theme-mapped)

| Token | Light | Dark | Usage |
|---|---|---|---|
| `--color-bg-canvas` | `gray-25` | `gray-950` | App background |
| `--color-bg-surface` | `gray-0` | `gray-900` | Cards, panels |
| `--color-bg-surface-raised` | `gray-0` + shadow | `gray-800` | Modals, popovers |
| `--color-bg-subtle` | `gray-50` | `gray-800` | Hover backgrounds |
| `--color-bg-inverse` | `gray-900` | `gray-0` | Tooltips, inverse UI |
| `--color-border-default` | `gray-200` | `gray-700` | Dividers, input borders |
| `--color-border-muted` | `gray-100` | `gray-800` | Subtle separators |
| `--color-border-focus` | `brand-500` | `brand-300` | Focus rings |
| `--color-text-primary` | `gray-900` | `gray-50` | Headlines, body |
| `--color-text-secondary` | `gray-600` | `gray-400` | Supporting text |
| `--color-text-tertiary` | `gray-400` | `gray-500` | Placeholder, meta |
| `--color-text-disabled` | `gray-300` | `gray-700` | Disabled labels |
| `--color-text-on-brand` | `gray-0` | `gray-0` | Text on filled brand bg |
| `--color-accent-primary` | `brand-500` | `brand-300` | Interactive accents |
| `--color-success` | `green-500` | `green-500` | Positive state |
| `--color-warning` | `amber-500` | `amber-500` | Caution state |
| `--color-danger` | `red-500` | `red-500` | Destructive state |
| `--color-info` | `blue-500` | `blue-500` | Informational state |

**Contrast requirement:** all `text-primary`/`text-secondary` pairings against their designated backgrounds must meet **≥4.5:1** (body) or **≥3:1** (large text/UI icons), verified via automated CI contrast checks on token changes.

### 1.3 Typography

**Typeface:** `Inter Variable` (UI), `Berkeley Mono` / `JetBrains Mono` (code, data grids, IDs).

| Token | Size | Line Height | Weight | Usage |
|---|---|---|---|---|
| `--font-display-lg` | 40px | 48px | 650 | Marketing/auth hero |
| `--font-display-sm` | 28px | 36px | 650 | Page titles |
| `--font-heading-lg` | 22px | 30px | 600 | Section headers |
| `--font-heading-sm` | 18px | 26px | 600 | Card titles |
| `--font-body-lg` | 16px | 24px | 400 | Primary body |
| `--font-body-md` | 14px | 20px | 400 | Default UI text |
| `--font-body-sm` | 13px | 18px | 400 | Dense UI / tables |
| `--font-caption` | 12px | 16px | 500 | Meta, labels, badges |
| `--font-mono-sm` | 13px | 20px | 450 | IDs, code, tokens |

**Rules:**
- Never go below 12px for any legible content (accessibility floor).
- Line length capped at 75ch for body paragraphs.
- Font weight 600+ used only for hierarchy anchors (never for entire paragraphs).

### 1.4 Spacing Scale (4px base unit — Linear/Vercel convention)

```
--space-0: 0px    --space-4: 12px   --space-8: 32px
--space-1: 2px    --space-5: 16px   --space-9: 40px
--space-2: 4px    --space-6: 20px   --space-10: 48px
--space-3: 8px    --space-7: 24px   --space-11: 64px
                                    --space-12: 96px
```
**Layout rule:** Component internal padding uses `space-3`–`space-5`; page-level gutters use `space-7`–`space-10`.

### 1.5 Radius

```
--radius-xs: 4px    (badges, chips)
--radius-sm: 6px    (buttons, inputs)
--radius-md: 8px    (cards, dropdowns)
--radius-lg: 12px   (modals, panels)
--radius-xl: 16px   (marketing surfaces)
--radius-full: 9999px (avatars, pills, switches)
```

### 1.6 Elevation (Shadows)

Shadows are **layered, low-opacity, cool-neutral** — never pure black — to stay crisp in dark mode via border+glow substitution.

```css
--shadow-xs: 0 1px 2px rgba(16,24,40,0.05);
--shadow-sm: 0 1px 3px rgba(16,24,40,0.10), 0 1px 2px rgba(16,24,40,0.06);
--shadow-md: 0 4px 8px rgba(16,24,40,0.08), 0 2px 4px rgba(16,24,40,0.06);
--shadow-lg: 0 12px 16px rgba(16,24,40,0.08), 0 4px 6px rgba(16,24,40,0.03);
--shadow-xl: 0 20px 24px rgba(16,24,40,0.10);

/* Dark theme: shadows replaced with 1px inner border + subtle glow */
--shadow-dark-md: 0 0 0 1px rgba(255,255,255,0.06), 0 8px 24px rgba(0,0,0,0.45);
```

### 1.7 Motion Tokens

| Token | Value | Use |
|---|---|---|
| `--duration-instant` | 80ms | Icon toggles, checkbox ticks |
| `--duration-fast` | 120ms | Hover, button press |
| `--duration-base` | 180ms | Dropdown/menu open |
| `--duration-moderate` | 240ms | Modal/dialog enter |
| `--duration-slow` | 360ms | Page transitions, drawers |
| `--ease-standard` | `cubic-bezier(0.4, 0, 0.2, 1)` | Default |
| `--ease-decelerate` | `cubic-bezier(0, 0, 0.2, 1)` | Entrances |
| `--ease-accelerate` | `cubic-bezier(0.4, 0, 1, 1)` | Exits |
| `--ease-spring` | `cubic-bezier(0.16, 1, 0.3, 1)` | Command palette, drag |

**Motion Guidelines:**
- Respect `prefers-reduced-motion`: replace transform/scale animations with opacity-only fades (≤100ms).
- Nothing animates longer than 400ms except intentional skeleton shimmer loops.
- Enter animations use `decelerate`; exit uses `accelerate` (asymmetric, feels "responsive" — Apple HIG pattern).
- Elements never animate on initial page load (avoid "waterfall" staggering on dashboards) — only on *state change*.

### 1.8 Breakpoints

```
--bp-xs: 0        (mobile)
--bp-sm: 640px    (large mobile)
--bp-md: 768px    (tablet)
--bp-lg: 1024px   (small laptop)
--bp-xl: 1280px   (desktop)
--bp-2xl: 1536px  (wide desktop)
```

### 1.9 Z-Index Scale

```
--z-base: 0        --z-dropdown: 1000   --z-modal-backdrop: 1300
--z-sticky: 100    --z-popover: 1100    --z-modal: 1400
--z-fixed: 200     --z-tooltip: 1200    --z-toast: 1500
                                        --z-command-palette: 1600
```

---

## 2. Foundational Accessibility Standards

**Baseline:** WCAG 2.2 Level AA across all surfaces; AAA contrast targets for primary reading text.

### Global Rules
1. **Focus visibility:** every focusable element renders a 2px `--color-border-focus` ring with 2px offset. Never remove `:focus-visible` outlines without replacement.
2. **Keyboard parity:** all mouse-triggered actions (drag-reorder, hover-reveal, right-click menus) must have keyboard equivalents (arrow keys, `Shift+F10`/`Menu` key, explicit action buttons).
3. **Target size:** minimum 24×24px hit area (WCAG 2.2 SC 2.5.8), 40×40px for primary mobile actions.
4. **Semantic HTML first:** use native `<button>`, `<a>`, `<dialog>`, `<table>` before ARIA roles. ARIA only fills gaps.
5. **Live regions:** async state changes (toasts, form errors, loading completion) announced via `aria-live="polite"`; destructive/urgent errors use `aria-live="assertive"`.
6. **Color independence:** state is never conveyed by color alone — always paired with icon, text label, or pattern.
7. **Motion safety:** respect `prefers-reduced-motion: reduce` universally.
8. **Text resize:** layouts must not break up to 200% browser zoom / text-only resize.
9. **Screen reader labeling:** icon-only controls require `aria-label`; grouped controls require `aria-labelledby`/`fieldset+legend`.
10. **Skip links:** every authenticated app shell includes a "Skip to content" link as the first focusable element.

---

## 3. Component Specifications

Each component follows this template: **Purpose · Anatomy · Variants · Sizes · States · Accessibility · Responsive Behavior · Example · Anti-patterns · Implementation Notes**

---

### 3.1 Buttons

**Purpose:** Primary mechanism for triggering actions.

**Anatomy:** `[ Icon(optional) ] [ Label ] [ Icon-trailing(optional) ] [ Loading spinner (swap) ]`

**Variants:**
| Variant | Use Case | Background | Border |
|---|---|---|---|
| `primary` | Main CTA (1 per view) | `brand-500` fill | none |
| `secondary` | Standard action | `bg-surface` | `border-default` |
| `tertiary` / `ghost` | Low-emphasis, toolbar | transparent | none, bg on hover |
| `destructive` | Irreversible actions | `red-500` fill | none |
| `destructive-secondary` | Confirm-step destructive | transparent | `red-500` border/text |
| `link` | Inline text action | transparent | underline on hover |

**Sizes:** `sm` (28px height), `md` (36px, default), `lg` (44px), `icon` (square, 32/36/40px).

**States:** `default · hover · active/pressed · focus-visible · disabled · loading`

- **Loading:** label is retained in DOM (opacity 0) so button width doesn't shift; spinner replaces icon slot; `aria-busy="true"`; button becomes non-interactive but remains focusable to announce state.
- **Disabled:** `aria-disabled="true"` preferred over native `disabled` when a tooltip must explain *why* (native disabled blocks focus/tooltips).

**Accessibility:**
- Minimum contrast 4.5:1 for text on fill.
- Icon-only buttons require `aria-label`.
- Destructive buttons trigger confirmation via Dialog, never fire immediately if consequence is irreversible + high-impact.

**Example:**
```jsx
<Button variant="primary" size="md" leadingIcon={<PlusIcon/>} onClick={createProject}>
  New Project
</Button>

<Button variant="destructive" loading={isDeleting} onClick={handleDelete}>
  Delete Workspace
</Button>
```

**Anti-patterns:**
- ❌ More than one `primary` button per view/section.
- ❌ Ghost buttons for primary conversion actions (insufficient affordance).
- ❌ Changing button width on loading (causes layout shift).
- ❌ Using color alone (e.g., red text) to imply destructiveness without a `destructive` variant.

**Implementation Notes:** Build on native `<button>`; expose `as="a"` polymorphism for link-styled navigation buttons while preserving button semantics via `role` only when unavoidable.

---

### 3.2 Forms & Field Groups

**Purpose:** Structured data collection with inline validation.

**Anatomy:** `Label → Input → Helper text / Error message → (optional) Character count`

**Layout Patterns:**
- **Stacked** (default, mobile-first): label above input, full-width.
- **Horizontal** (dense admin panels): label left-aligned in fixed-width column, input right.
- **Inline group:** multiple related fields (City/State/Zip) in a responsive grid.

**Validation Strategy:**
- **On blur** for format validation (email, URL).
- **On submit** for required-field and cross-field validation.
- **Real-time (debounced 400ms)** only for async uniqueness checks (e.g., slug availability) with inline spinner.
- Errors never appear while a field is actively focused mid-typing unless correcting a previously-flagged error (progressive re-validation).

**States per field:** `default · focus · filled · disabled · read-only · error · success (optional, for verifications)`

**Accessibility:**
- Every input has a programmatically associated `<label for>`.
- Errors linked via `aria-describedby` and field marked `aria-invalid="true"`.
- Required fields marked with `aria-required="true"` + visual asterisk with text alternative ("required").
- Form-level submission errors summarized in an `aria-live="assertive"` alert region at top of form, with links jumping focus to each invalid field.

**Example:**
```jsx
<Field label="Organization Slug" required error={errors.slug} helperText="Lowercase letters, numbers, hyphens only.">
  <Input
    name="slug"
    value={slug}
    onChange={handleChange}
    aria-describedby="slug-helper slug-error"
    pattern="^[a-z0-9-]+$"
  />
</Field>
```

**Anti-patterns:**
- ❌ Placeholder-as-label (disappears on input, fails low-vision users).
- ❌ Validating every keystroke and shaking the field red mid-typing.
- ❌ Disabling submit button pre-emptively instead of validating on submit with clear errors (hides *why* action is unavailable).

---

### 3.3 Inputs

**Types covered:** Text, Textarea, Number, Password, Search, Select, Combobox, Checkbox, Radio, Switch, Slider, Date Picker, Tag/Chip Input, File Drop.

**Common Anatomy:** Container → Leading adornment (icon) → Value/placeholder → Trailing adornment (clear button, unit, spinner) → Focus ring.

**Sizes:** `sm` (28px) `md` (36px) `lg` (44px) — consistent with Button sizing for alignment in toolbars.

**Key Component Details:**

**Text Input**
- Clear-affordance (`×`) appears only when `value.length > 0` and field is focused/hovered.
- Password inputs include visibility toggle with `aria-pressed` state and `aria-label="Show password"`.

**Switch (Toggle)**
- Represents binary settings applied **immediately** (no save button) — unlike Checkbox which may be part of a form requiring submission.
- Role: `switch`, `aria-checked`, animated thumb (`duration-fast`, `ease-standard`).

**Checkbox / Radio**
- Custom-styled but built on native `<input type="checkbox|radio">` for full AT support; visual layer is `aria-hidden` decoration only.
- Indeterminate state supported via `indeterminate` DOM property for "select all" patterns in tables.

**Slider**
- Native `<input type="range">` fallback or ARIA `role="slider"` with `aria-valuemin/max/now/text`. Arrow keys ±1 step, Page Up/Down ±10%, Home/End to bounds.

**Date Picker**
- Text input accepts typed dates (`YYYY-MM-DD`) AND calendar popover. Calendar grid uses `role="grid"`/`gridcell"`, arrow-key navigation, `Escape` closes without selection.

**Tag/Chip Input**
- `Enter`/`,` commits a tag; `Backspace` on empty input removes last tag (with visual pre-highlight requiring second Backspace to actually delete — prevents accidental loss).

**Example:**
```jsx
<Select
  label="Compliance Mode"
  options={[{value:'hipaa', label:'HIPAA Strict'}, {value:'standard', label:'Standard'}]}
  value={mode}
  onChange={setMode}
/>

<Switch checked={ssoEnforced} onChange={toggleSso} label="Enforce SSO for all members" />
```

**Anti-patterns:**
- ❌ Using Switch inside a form that requires an explicit "Save" click (breaks the immediate-effect mental model).
- ❌ Custom checkboxes built purely with `<div>` + `onClick` (no keyboard/AT support).
- ❌ Number inputs without unit/format hints (e.g., unclear if "30" means days or seconds).

---

### 3.4 Dropdowns & Select Menus

**Purpose:** Choose one (or multiple) values from a bounded list without consuming permanent screen space.

**Anatomy:** Trigger button → Popover panel → Search/filter (if >7 items) → Option list → Optional footer action ("Create new…").

**Variants:** `single-select`, `multi-select` (with checkmarks + chips summary), `combobox` (typeahead + free text), `icon-trigger` (compact, e.g., avatar-menu).

**Behavior:**
- Opens on `Click`/`Enter`/`Space`/`ArrowDown`.
- Typeahead: typing jumps focus to matching option (250ms reset buffer).
- `Escape` closes and returns focus to trigger.
- Selecting an option in single-select closes the panel; multi-select stays open until explicit close/outside click.

**Accessibility:** Implements the ARIA **Combobox/Listbox** pattern (`role="listbox"`, options `role="option"`, `aria-selected`, `aria-activedescendant` for virtual focus rather than moving real DOM focus).

**Positioning:** Auto-flips above trigger if insufficient viewport space below (collision detection), constrained within an 8px viewport margin.

**Example:**
```jsx
<Dropdown
  trigger={<Button variant="secondary">Status: Active</Button>}
  items={statusOptions}
  multi={false}
  onSelect={setStatus}
/>
```

**Anti-patterns:**
- ❌ Native `<select>` styled to look custom but losing scroll/keyboard nuance without testing across browsers — acceptable for simple cases, but complex multi-select must use full ARIA combobox pattern.
- ❌ Dropdown panels wider than viewport on mobile without becoming a full-screen sheet.

---

### 3.5 Menus (Context Menu / Action Menu)

**Purpose:** Contextual list of actions bound to an element (row, card, right-click surface).

**Anatomy:** Trigger (`⋯` icon button or right-click) → Menu panel → Grouped items with dividers → Destructive items visually separated at bottom (red text) → Optional submenus (`▶` chevron) → Keyboard shortcut hints (right-aligned, muted).

**Accessibility:** ARIA **Menu** pattern (`role="menu"`, `menuitem`, `menuitemcheckbox`). Right-click support supplements but never replaces the `⋯` trigger button (right-click has no touch/keyboard equivalent).

**Interaction:**
- Arrow Up/Down navigates; `Enter`/`Space` activates; `Escape` closes; typeahead jumps to item.
- Submenus open on `ArrowRight`/hover-with-150ms-delay (prevents accidental triggering while traversing to other items — "safe triangle" cursor logic, Mac-menu-inspired).

**Example:**
```jsx
<Menu trigger={<IconButton icon={<MoreIcon/>} aria-label="Row actions"/>}>
  <MenuItem icon={<EditIcon/>} shortcut="⌘E" onSelect={edit}>Edit</MenuItem>
  <MenuItem icon={<CopyIcon/>} onSelect={duplicate}>Duplicate</MenuItem>
  <MenuSeparator/>
  <MenuItem icon={<TrashIcon/>} destructive onSelect={confirmDelete}>Delete</MenuItem>
</Menu>
```

**Anti-patterns:**
- ❌ Placing destructive actions adjacent to common actions without a separator (accidental deletion risk).
- ❌ Menus that don't close on scroll/outside-click.

---

### 3.6 Breadcrumbs

**Purpose:** Communicate hierarchical location and enable upward navigation.

**Anatomy:** `Org → Project → Sub-resource` separated by `/` or chevron; final crumb is non-interactive (current page, `aria-current="page"`).

**Behavior:** Collapses middle items into an `…` menu on narrow viewports (`Home / … / Current`), expandable via click.

**Accessibility:** Wrapped in `<nav aria-label="Breadcrumb">` with an ordered list (`<ol>`); current page has `aria-current="page"` and is not a link.

**Example:**
```jsx
<Breadcrumbs>
  <BreadcrumbItem href="/org/apex-genomics">Apex Genomics</BreadcrumbItem>
  <BreadcrumbItem href="/org/apex-genomics/projects">Projects</BreadcrumbItem>
  <BreadcrumbItem current>CRISPR Validation — Phase III</BreadcrumbItem>
</Breadcrumbs>
```

**Anti-patterns:**
- ❌ Making the current-page crumb clickable/navigable to itself.
- ❌ Using breadcrumbs as the sole navigation (must complement, not replace, sidebar nav).

---

### 3.7 Badges & Tags

**Purpose:** Compact status/category signaling.

**Variants:** `neutral, brand, success, warning, danger, info, outline`
**Sizes:** `sm` (18px), `md` (22px, default)

**Anatomy:** Optional leading dot/icon → Label (never truncated below 3 chars — prefer wrapping the container).

**Accessibility:** Status badges pair color with text (e.g., "● Active" not just a green dot). Purely decorative badges are `aria-hidden`.

**Example:**
```jsx
<Badge variant="success" leadingDot>Active</Badge>
<Badge variant="warning">Past Due</Badge>
```

**Anti-patterns:** ❌ Badge as a clickable button substitute — badges are informational only; use a Chip/Tag component (dismissible, interactive) for actionable tags.

---

### 3.8 Cards

**Purpose:** Group related content/actions into a bounded, scannable unit.

**Anatomy:** `Container [border/shadow] → Header (title + optional meta/actions) → Body → Footer (actions/metadata)`

**Variants:** `default (bordered)`, `elevated (shadow, no border)`, `interactive (hover-elevate, clickable whole-card)`, `outline-dashed (empty/upload state)`.

**States:** `default · hover (interactive only) · focus-visible (if clickable) · selected (checkbox/border-accent) · loading (skeleton)`

**Accessibility:** If the entire card is clickable, wrap in a single semantic `<a>`/`<button>` rather than a `<div onClick>` with nested interactive elements (avoid nested-interactive-element anti-pattern — if the card must contain its own buttons AND be clickable, only the title becomes the link, and other actions stop propagation).

**Example:**
```jsx
<Card variant="interactive" onClick={openProject}>
  <CardHeader title="CRISPR Validation" meta="Updated 2h ago" actions={<MenuTrigger/>} />
  <CardBody>
    <Badge variant="success">Active</Badge>
    <ProgressBar value={72}/>
  </CardBody>
</Card>
```

**Anti-patterns:** ❌ Nesting a `<button>` inside an entire-card `<a>` wrapper (invalid HTML, breaks AT). ❌ Nine+ actions crammed into a card footer — escalate to a Menu.

---

### 3.9 Dialogs vs. Modals

**Distinction (Symbiont convention):**
- **Dialog:** small, task-focused, interrupts flow for a decision (confirm delete, rename). Max width 480px.
- **Modal:** larger, may contain forms/tabs/complex content (Create Project wizard). Max width 640–800px, can be full-screen on mobile.

**Anatomy:** Backdrop (scrim, 40% opacity) → Panel → Header (title + close `×`) → Body → Footer (secondary + primary action, right-aligned; primary on the right per Stripe/Linear convention).

**Behavior:**
- Focus moves to the panel (first focusable element or heading) on open; **focus trap** contains Tab/Shift+Tab within panel.
- `Escape` closes (unless an unsaved-changes guard intercepts with a nested confirm).
- Focus **returns** to the triggering element on close.
- Backdrop click closes non-destructive dialogs; **destructive/data-loss dialogs disable backdrop-click-to-close** to prevent accidental dismissal.

**Accessibility:** `role="dialog"` or `"alertdialog"` (for destructive confirmations), `aria-modal="true"`, `aria-labelledby` pointing to title, background content marked `inert`/`aria-hidden="true"`.

**Example:**
```jsx
<Dialog role="alertdialog" open={isOpen} onClose={close} title="Delete Workspace?">
  <DialogBody>
    This permanently deletes all projects, files, and audit history. This cannot be undone.
  </DialogBody>
  <DialogFooter>
    <Button variant="secondary" onClick={close}>Cancel</Button>
    <Button variant="destructive" onClick={confirmDelete}>Delete Workspace</Button>
  </DialogFooter>
</Dialog>
```

**Anti-patterns:** ❌ Stacking more than 2 modals. ❌ Auto-focusing the destructive button by default (focus should default to Cancel/safe action for high-consequence dialogs). ❌ Scrollable page content behind an open modal (must lock scroll).

---

### 3.10 Command Palette (⌘K)

**Purpose:** Universal, keyboard-driven action/navigation launcher (Raycast/Linear/Vercel-style) — the primary power-user accelerant.

**Anatomy:** Centered overlay (top-aligned, ~15% from top) → Search input (autofocused) → Grouped results (Recent, Navigation, Actions, Search Results) → Footer hint bar (`↑↓ Navigate  ↵ Select  Esc Close`).

**Invocation:** Global shortcut `⌘K` / `Ctrl+K` from anywhere in the app; also accessible via a visible search-trigger button in the top nav for discoverability.

**Behavior:**
- Fuzzy-matches across commands, navigation targets, and content (projects, files, people) via unified ranking.
- Contextual commands surface based on current page (e.g., "Rename this project" only appears inside a project).
- Supports nested modes: typing `>` filters to Actions only, `#` to navigation, `@` to people (Raycast/Notion-inspired prefix operators).
- Recently used commands persist at top for repeat efficiency.

**Accessibility:** `role="dialog"` with a `role="combobox"`/`listbox` composite pattern; `aria-activedescendant` tracks highlighted result; results announced via a visually-hidden live region ("12 results found").

**Motion:** Opens with `ease-spring`, 200ms; backdrop fades independently at `duration-fast`.

**Example:**
```jsx
<CommandPalette open={cmdkOpen} onClose={closeCmdk}>
  <CommandInput placeholder="Search or jump to…" />
  <CommandGroup heading="Navigation">
    <CommandItem icon={<FolderIcon/>} onSelect={()=>navigate('/projects')}>Projects</CommandItem>
  </CommandGroup>
  <CommandGroup heading="Actions">
    <CommandItem icon={<PlusIcon/>} shortcut="⌘N" onSelect={createProject}>New Project</CommandItem>
  </CommandGroup>
</CommandPalette>
```

**Anti-patterns:** ❌ Blocking rendering on network search results (must show local/cached results instantly, then stream remote results in). ❌ Losing scroll position/highlighted item when results update mid-type.

---

### 3.11 Sidebar & Navigation

**Purpose:** Persistent primary navigation and workspace switching.

**Anatomy:** `Workspace/Org Switcher (top) → Primary Nav (Projects, Search, Inbox) → Collapsible Sections (Teams, Favorites) → Secondary/Footer (Settings, Invite, Profile)`

**Variants:** `expanded (240px)`, `collapsed (64px, icon-only + tooltip)`, `overlay (mobile, slides over content)`.

**Behavior:** Collapsible via persistent user preference (stored setting, not session-only). Active route indicated via left accent bar + bold label + subtle background, never color alone.

**Accessibility:** `<nav aria-label="Primary">`; collapse toggle has `aria-expanded`; icon-only collapsed state still exposes labels via `aria-label` and visible tooltip on hover/focus.

**Responsive Behavior:**
- `≥1024px`: persistent sidebar, resizable via drag handle (min 200px, max 360px).
- `<1024px`: sidebar becomes an overlay drawer triggered by a hamburger/menu icon, dismissible via `Escape`, backdrop click, or swipe.

**Anti-patterns:** ❌ Auto-collapsing sidebar based on screen size without persisting user's manual override. ❌ Icon-only nav items without accessible labels.

---

### 3.12 Top Navigation Bar

**Anatomy:** `Breadcrumb/Page Title (left) → Search trigger (center/left) → Actions: Notifications, Invite, Command Palette hint, Profile Menu (right)`

**Behavior:** Sticky on scroll (`z-sticky`), condenses (reduces height ~8px, adds bottom border/shadow) after 4px scroll for subtle depth cue (Notion/Linear pattern).

---

### 3.13 Search (Inline / Page-level)

Distinct from Command Palette: this is **contextual, in-page search** (e.g., filtering a table or file list), not global navigation.

**Anatomy:** Input with leading search icon → Debounced query (300ms) → Result count/live region → Clear button.

**Behavior:** Supports operators (`status:active`, `owner:me`) surfaced via a hint dropdown as the user types — mirrors Linear's filter-search fusion.

**Accessibility:** Results count announced politely (`aria-live="polite"`); `Escape` clears query before closing/blurring (two-stage escape).

---

### 3.14 Tabs

**Purpose:** Switch between mutually exclusive views of related content without navigation.

**Anatomy:** Tab list (horizontal, underline or pill style) → Active indicator (animated sliding underline, `duration-base`) → Panels (`role="tabpanel"`).

**Variants:** `underline` (default, content-dense views), `pill/segmented` (settings, mode toggles), `vertical` (settings sidebars).

**Accessibility:** Full ARIA **Tabs** pattern: `role="tablist"`, `tab`, `tabpanel`; only active tab is in the Tab order (`tabindex=0`), others `tabindex=-1`, navigated via ArrowLeft/Right (or Up/Down for vertical); `aria-selected`, `aria-controls`.

**Example:**
```jsx
<Tabs defaultValue="overview">
  <TabList>
    <Tab value="overview">Overview</Tab>
    <Tab value="members">Members</Tab>
    <Tab value="billing">Billing</Tab>
  </TabList>
  <TabPanel value="overview">...</TabPanel>
</Tabs>
```

**Anti-patterns:** ❌ Using Tabs for sequential/wizard steps (use Stepper instead — tabs imply non-linear, independent views). ❌ More than 6–7 horizontal tabs without overflow scrolling/menu.

---

### 3.15 Tables

**Purpose:** Structured, scannable tabular data with light interaction (sort, select).

**Anatomy:** `Header row (sticky) → Sortable column headers → Body rows (zebra optional, hover highlight) → Row actions (⋯ menu, revealed on hover/focus) → Footer (pagination)`

**Accessibility:** Semantic `<table>`, `<th scope="col">`, sortable headers use `aria-sort="ascending|descending|none"` and are real buttons within the `<th>`. Row-hover-revealed actions must also appear on keyboard focus (not hover-only).

**Behavior:** Column sort toggles 3-state cycle (asc → desc → none). Row selection via leading checkbox column with header "select-all" (tri-state indeterminate).

**Responsive:** Below `md` breakpoint, tables convert to a **stacked card list** (each row → card with label:value pairs) rather than horizontal-scrolling illegible tables.

**Anti-patterns:** ❌ Horizontal scroll as the only mobile solution for critical data tables. ❌ Clickable rows AND clickable inline buttons within the row without `stopPropagation` (double-fire actions).

---

### 3.16 Data Grids (Advanced)

**Purpose:** High-density, spreadsheet-like editing and analysis (distinct from read-mostly Tables) — inspired by Notion databases + Linear issue lists.

**Anatomy:** Virtualized rows/columns → Inline-editable cells → Column resize/reorder (drag handles) → Grouping/sub-row headers → Multi-select with keyboard range (`Shift+Click`, `Shift+Arrow`) → Bulk action toolbar (appears contextually above grid when rows selected).

**Performance:** Row/column virtualization mandatory beyond 100 rows; only rendered rows exist in DOM.

**Accessibility:** ARIA **Grid** pattern (`role="grid"`, `row`, `gridcell`, `columnheader`), 2D arrow-key navigation (Up/Down/Left/Right moves cell focus, `Enter` opens cell for edit, `Escape` cancels edit and restores focus to cell).

**Example:**
```jsx
<DataGrid
  columns={columns}
  rows={rows}
  onCellEdit={handleEdit}
  selection="multi"
  groupBy="status"
/>
```

**Anti-patterns:** ❌ Rendering all rows unvirtualized (freezes on large datasets). ❌ Losing selection state on sort/filter changes without explicit user awareness.

---

### 3.17 Charts

**Purpose:** Visualize quantitative trends (usage, billing, telemetry).

**Types:** Line, Bar, Area (stacked/percent), Donut/Pie (≤5 segments only), Sparkline (inline, trend-only, no axes).

**Design Rules:**
- Max 6 distinct series colors, drawn from a dedicated **chart palette** (colorblind-safe, verified via Deuteranopia/Protanopia simulation) — separate from UI semantic colors to avoid confusing "danger red" with a neutral data series.
- Gridlines: `border-muted`, never full-opacity black/white.
- Tooltips on hover/focus show exact values; charts are keyboard-focusable as a single unit with an accessible data table fallback (`<table class="sr-only">` or a "View as table" toggle) for screen reader users — charts are **never** the sole means of conveying data.
- Empty/zero-data state shows a flat dashed baseline with "No data for this period" rather than a blank void.

**Motion:** Initial render animates in (`duration-slow`, staggered by series) only on first mount, not on every re-render/data refresh (avoid distracting re-animation on polling updates).

**Accessibility:** Each chart has an `aria-label` summarizing the trend ("Line chart: API requests, trending up 12% over 30 days") plus the underlying data available in an accessible table.

**Anti-patterns:** ❌ Color-only legends without text labels. ❌ 3D or heavily skeuomorphic chart styles (reduces data-ink ratio, Tufte violation). ❌ Auto-rotating carousel of charts (unreadable, inaccessible).

---

### 3.18 Notifications (Toasts)

**Purpose:** Transient, non-blocking feedback for background actions.

**Anatomy:** Icon (status) → Message (1–2 lines) → Optional action link ("Undo") → Dismiss `×` → Auto-dismiss progress indicator.

**Placement:** Bottom-right (desktop), bottom-center full-width (mobile). Stack of max 3 visible; older toasts collapse into "+2 more."

**Timing:** Informational: 4s auto-dismiss. Success with undo: 6s. Errors: persist until manually dismissed (never auto-dismiss failures).

**Accessibility:** Container is `aria-live="polite"` (`role="status"`) for info/success; `aria-live="assertive"` (`role="alert"`) for errors. Toasts must be dismissible via keyboard and pausable on hover/focus (halts auto-dismiss timer).

**Example:**
```jsx
toast.success("Project archived", { action: { label: "Undo", onClick: restoreProject } });
toast.error("Failed to save changes. Check your connection.");
```

**Anti-patterns:** ❌ Auto-dismissing error toasts. ❌ Using toasts for critical decisions requiring user action (use a Dialog instead — toasts are fire-and-forget).

---

### 3.19 Notification Center (Persistent Inbox)

Distinct from toasts: a durable, reviewable log (bell icon → panel/page).

**Anatomy:** Filter tabs (`All / Unread / Mentions`) → Grouped-by-day list → Read/unread dot indicator → Bulk "Mark all read."

**Accessibility:** Unread count badge on the bell icon exposed via `aria-label="Notifications, 4 unread"`, not just a visual number.

---

### 3.20 Profile Components

**Avatar:** Circular (`radius-full`), fallback to initials on colored background (deterministic hash-based color per user) when no image; presence-dot overlay (online/away/offline) with text alternative.

**Profile Menu (top-right):** Avatar trigger → Panel: Name/email header → Theme toggle → Settings link → Organization switcher → Sign out (visually separated, bottom).

**Profile/Account Settings Page:** Sectioned form (Avatar upload, Name, Email w/ verification badge, Password/MFA management, Connected Sessions list with "Revoke" per device, Danger Zone for account deletion — visually isolated in a red-bordered card at the bottom of the page).

**Anti-patterns:** ❌ Placing "Delete Account" near non-destructive settings without visual/spatial separation.

---

### 3.21 Authentication Screens

**Principles:** Minimal chrome, single-column, generous whitespace (Apple/Stripe-inspired), zero distraction — no nav, no sidebar.

**Screens Required:**
1. **Sign In** — Email/password + SSO buttons (grouped above the fold) + "Forgot password?" link + magic-link alternative.
2. **Sign Up** — Progressive disclosure (email first → password/details next) reduces initial friction.
3. **MFA Challenge** — Large, auto-advancing 6-digit code input (auto-focuses next digit, supports paste-full-code, auto-submits on completion).
4. **Forgot/Reset Password** — Clear success confirmation state ("Check your email") without revealing account existence (security: identical messaging whether or not email exists).
5. **SSO/Organization Discovery** — Email-first routing to the correct IdP for enterprise SSO-enforced orgs.
6. **Invite Acceptance** — Pre-filled context ("You've been invited to join Apex Genomics by Elena Rostova") building trust before credential entry.

**Security & Accessibility UX:**
- Password fields include strength meter (visual + text label: "Weak/Good/Strong," never color-only) and a visibility toggle.
- All auth forms are fully operable via keyboard, autofill-compatible (`autocomplete="email"`, `"current-password"`, `"one-time-code"`).
- Rate-limit/lockout errors are specific but not revealing ("Too many attempts. Try again in 4 minutes." — never "this account doesn't exist").

**Anti-patterns:** ❌ CAPTCHAs that fail screen readers (use accessible alternatives — invisible risk-based challenges, audio fallback). ❌ Auto-redirecting away from an error state before the user reads it.

---

### 3.22 Empty States

**Purpose:** Turn a "nothing here" moment into clear guidance rather than a dead end.

**Anatomy:** Illustration/icon (subtle, monochrome-tinted, never distracting cartoon) → Headline (what's missing) → Supporting text (why/context) → Primary action (create/import) → Optional secondary link ("Learn more").

**Variants:** `first-use` (onboarding, encouraging tone), `filtered-empty` ("No results match your filters" + "Clear filters" action), `error-empty` (data failed to load — see Error States), `permission-empty` ("You don't have access to view this").

**Example:**
```jsx
<EmptyState
  icon={<FolderIcon/>}
  title="No projects yet"
  description="Create your first project to start organizing pipelines and datasets."
  action={<Button variant="primary">Create Project</Button>}
/>
```

**Anti-patterns:** ❌ Generic "No data" text with no path forward. ❌ Identical empty state for "no data exists" vs. "your filters returned nothing" (these require different messaging/actions).

---

### 3.23 Loading States

**Hierarchy of Preference:**
1. **Skeleton loaders** for predictable, structured content (tables, cards, profiles) — communicates *shape* of incoming content.
2. **Inline spinners** for small, unpredictable-duration actions (button loading, small async fetch inside a fixed layout).
3. **Progress bars** (determinate) for operations with known duration/steps (file upload, export generation).
4. **Full-page loader** only on initial cold app load — never on in-app navigation (use skeletons/route-level suspense instead to preserve shell continuity).

**Rule:** Any loading state expected to exceed 300ms must render a loading indicator (below that threshold, showing then immediately hiding a spinner causes flicker — use a minimum-display-time of 500ms once shown to avoid flashing).

---

### 3.24 Skeleton Loaders

**Anatomy:** Gray blocks (`--color-bg-subtle`) matching the exact geometry (line-heights, avatar circles, card borders) of the real content, animated with a shimmer sweep.

**Motion:** Shimmer gradient sweeps left-to-right, 1.4s linear infinite loop; respects `prefers-reduced-motion` by falling back to a static pulse (opacity 0.6↔1, 1.6s ease-in-out) instead of a moving gradient.

**Accessibility:** Container marked `aria-busy="true"` with `aria-label="Loading content"`; content is announced once loaded, not the skeleton itself (skeleton is `aria-hidden="true"` to screen readers to avoid noise).

**Anti-patterns:** ❌ Skeletons that don't match final layout dimensions (causes jarring content-jump on load — must reserve exact space). ❌ Skeleton loops that never resolve due to unhandled fetch errors — must transition to an Error State after a timeout threshold (e.g., 15s).

---

### 3.25 Error States

**Levels:**
1. **Field-level** — inline red text under an input (see Forms).
2. **Component-level** — a card/panel fails to load its data; shows a compact inline error with a "Retry" button, doesn't take over the whole page.
3. **Page-level** — critical failure (404, 500, permission denied) renders a full centered state: icon, status code, human explanation, primary action (Retry/Go home), and a support/contact link.
4. **Global/Network** — connectivity loss shows a persistent, dismissible banner at the top of the app ("You're offline — changes will sync when reconnected") rather than blocking interaction.

**Tone Guidelines:** Errors are written in plain, blame-free language. Never expose raw stack traces or internal error codes to end users (only a support-reference ID for triage, e.g., "Reference: ERR-7f3a2").

**Example:**
```jsx
<ErrorState
  code="403"
  title="You don't have access to this project"
  description="Ask an organization admin to grant you access."
  action={<Button variant="secondary" onClick={requestAccess}>Request Access</Button>}
/>
```

**Anti-patterns:** ❌ Silent failures (button click does nothing with no feedback). ❌ Technical jargon ("XHR failed: 500") shown to non-technical end users.

---

## 4. Component Variant Matrix (Summary)

| Component | Variants | Sizes | Key States |
|---|---|---|---|
| Button | primary, secondary, tertiary, destructive, link | sm/md/lg/icon | hover, active, focus, disabled, loading |
| Input | text, search, password, number | sm/md/lg | default, focus, error, disabled, read-only |
| Badge | neutral, brand, success, warning, danger, outline | sm/md | static |
| Card | default, elevated, interactive, dashed | — | hover, selected, loading |
| Dialog/Modal | dialog, alertdialog, modal, fullscreen(mobile) | sm/md/lg | open/closed, closing |
| Tabs | underline, pill, vertical | — | active, disabled |
| Toast | info, success, warning, error | — | entering, visible, exiting |
| Sidebar | expanded, collapsed, overlay | — | hover, active-route |

---

## 5. Composition Usage Examples

**Dashboard Page Composition:**
```
AppShell
 ├─ Sidebar (expanded)
 ├─ TopNav (breadcrumb + search-trigger + profile menu)
 └─ PageBody
      ├─ PageHeader (title + primary Button)
      ├─ Tabs (Overview / Activity / Settings)
      └─ TabPanel
           ├─ StatCard × 4 (grid, responsive 4→2→1 cols)
           └─ DataGrid (recent items) with EmptyState fallback
```

**Destructive Flow Composition:**
```
Table row Menu(⋯) → MenuItem "Delete" → Dialog(role=alertdialog, focus-default=Cancel)
  → onConfirm → Toast(error, persistent) | Toast(success, "Deleted", action="Undo")
```

---

## 6. Global Anti-Patterns Checklist

- ❌ Mixing native and custom form controls inconsistently within the same form.
- ❌ Any interactive element without a visible focus state.
- ❌ Disabling zoom/pinch on mobile viewports.
- ❌ Using `div`/`span` with `onClick` instead of semantic interactive elements.
- ❌ Modal-on-modal stacking beyond 2 levels.
- ❌ Auto-playing motion/video without user control.
- ❌ Conveying required system state changes via color alone.
- ❌ Infinite skeleton loaders with no timeout/error fallback.
- ❌ Breaking browser back-button expectations inside SPA flows.

---

## 7. Implementation Notes

**Recommended Stack:**
- **Primitives:** Radix UI / Ark UI (unstyled, accessibility-correct primitives) as the behavioral foundation for Dialog, Dropdown, Tabs, Menu, Tooltip.
- **Styling:** CSS Variables (as defined in tokens) + Tailwind CSS utility layer mapped 1:1 to tokens (no arbitrary values in product code).
- **Framework:** React + TypeScript; components exported from a single `@symbiont/ui` package with strict semantic-versioned releases.
- **Icons:** Single icon set (custom or Phosphor/Lucide-derived), 20px/16px grid, `aria-hidden` by default with explicit `title` prop API for accessible icons.
- **Theming:** CSS custom properties toggled via `data-theme="dark|light"` on `<html>`; no JS-computed inline styles for color — enables instant, flicker-free theme switching and OS-level `prefers-color-scheme` sync.
- **Testing:** Every component ships with: unit tests (RTL), visual regression (Chromatic/Playwright), and automated a11y audits (axe-core) gating CI merges.
- **Documentation:** Live in Storybook with a11y addon enabled by default; every story includes a keyboard interaction table and a "Do/Don't" visual pair.
- **Governance:** Component API changes follow RFC process; breaking changes require a major version + automated codemod where feasible.

---

**End of Specification — Symbiont Design System v1.0.0**