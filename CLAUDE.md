# Design Tokens — Project Notes for Claude

## What This Module Is

**Design Tokens** is a Backdrop CMS module that replaces the Color module with a modern,
CSS custom property-based approach to theme configuration. It provides the infrastructure
for token-based theming; sub-modules add support for specific token types (colors, fonts, etc.).

- **Machine name:** `design_tokens`
- **Human name:** Design Tokens
- **Repo:** TBD (independent project, developed alongside Opera for testing)
- **Maintainer:** Tim Erickson (stpaultim) / Simplo / Triplo

---

## Why This Exists

The Color module is widely considered a necessary evil in both Drupal and Backdrop. It works
by doing string replacement on CSS files — a fragile, inelegant approach invented before CSS
custom properties existed. Design Tokens replaces this entirely:

| Color module | Design Tokens |
|---|---|
| Rewrites CSS files | Injects a `:root {}` block in `<head>` |
| Stores values as database variables | Stores values in Backdrop config (JSON) |
| Fixed number of color fields | Theme declares any tokens it needs |
| Generates a palette image | Live preview via JS + postMessage |
| Pre-CSS-variables hack | CSS custom properties as the native mechanism |

---

## Module Structure

Design Tokens is an infrastructure module. It knows nothing about colors or fonts on its own.
Sub-modules register token types and provide the field UI for editing them. Sites enable only
what they need.

```
design_tokens/                           ← infrastructure only: token loading, :root{}
  design_tokens.info                       injection, admin framework, config, menu
  design_tokens.module
  design_tokens.admin.inc
  design_tokens.api.php
  js/design-tokens-admin.js
  css/design-tokens-admin.css
  CLAUDE.md
  modules/
    design_tokens_color/                 ← color token type (color pickers, schemes)
      design_tokens_color.info
      design_tokens_color.module
    design_tokens_font/                  ← font token type (font selectors, stacks)
      design_tokens_font.info
      design_tokens_font.module
    design_tokens_utility/               ← CSS utility class generation from tokens
      design_tokens_utility.info
      design_tokens_utility.module
```

### Why sub-modules, not separate modules?

- The parent provides shared infrastructure all token types depend on: file discovery,
  config storage, CSS injection, admin page framework, and live preview
- Sub-modules are separable (enable/disable independently) but share the codebase cleanly
- A site that wants only font control, only color control, or both can enable accordingly
- Third-party developers can add new token types (`design_tokens_spacing`, etc.) as
  additional sub-modules without touching the parent

### Why not bake color/font support into the parent?

A given site may want one but not the other. The parent module with no sub-modules enabled
is intentionally inert — it provides no UI and injects nothing until at least one token
type sub-module is active.

---

## Architecture

### How It Works

1. A theme declares available tokens in a `tokens.inc` file in its root directory; their default values live in the theme's variables CSS file (`variables_file`)
2. The parent module discovers the file, loads the token definitions and reads the defaults from the variables file (`design_tokens_apply_variables_defaults()`): precedence `default` in tokens.inc < variables file < alter hooks; calculated values (with a parenthesis) become "Automatic" defaults (`'calculated' => TRUE`)
3. Sub-modules register token types and tell the parent how to render their fields
4. Site admin edits values through the admin UI and saves
5. Values are stored in Backdrop config: `theme.tokens.THEMENAME.json`
6. On every page render, the parent injects a `<style>` tag into `<head>`:
   ```html
   <style>:root { --color-primary: #6e0e0a; --font-heading: Merriweather, serif; }</style>
   ```
7. The theme's CSS uses `var(--color-primary)` — no CSS files are ever rewritten

### CSS Custom Property Naming

- **No prefix** — the CSS custom property name is exactly what the theme declares
- Theme author controls the names: `color-primary` becomes `--color-primary`
- This keeps theme CSS clean and readable

### Token Type Registration

Sub-modules register their token type via `hook_design_tokens_types()`:

```php
function design_tokens_color_design_tokens_types() {
  return array(
    'color' => array(
      'label'          => t('Color'),
      'field callback' => 'design_tokens_color_build_field',
    ),
  );
}
```

The parent calls `module_invoke_all('design_tokens_types')` when building the admin form
and delegates field rendering to whichever sub-module owns that type. Unknown token types
in a `tokens.inc` are silently ignored (graceful degradation if a sub-module is disabled).

### Storage

Config file per theme: `theme.tokens.THEMENAME.json`
```json
{
  "tokens": {
    "color-primary": "#6e0e0a",
    "color-primary-text": "#fff6ff",
    "font-heading": "Merriweather, Georgia, serif"
  }
}
```

No database variables. Config is exportable, deployable, and version-controllable.

---

## Token Declaration Format (`tokens.inc`)

### Why `tokens.inc` and not the `.info` file?

The `.info` format is INI-based — it can only handle flat key/value pairs. It cannot
express the nested structure needed for token definitions (label, type, group, default)
or preset schemes with grouped values. A PHP file also supports `t()` for translatable
labels, which `.info` files do not. The name `tokens.inc` is a deliberate parallel to
`color.inc`, making it immediately familiar to anyone who has worked with the Color module.

### Format

Themes place a `tokens.inc` file in their root directory. The module detects it automatically. Since the defaults-from-variables-file change, themes normally leave out `'default'` and write the values only in their variables file; the example below still works (a `'default'` is used when the variables file doesn't set the token). README.md, "Writing a theme for Design Tokens", has the current format.

```php
<?php
$info = array(
  // CSS file to remove when Design Tokens is active (the theme's static variable defaults).
  'variables_file' => 'css/opera-variables.css',

  // Optional: section dividers for the admin UI. Groups are rendered under labeled <h3>
  // headers. Backward compatible — themes without this key render groups flat as before.
  'sections' => array(
    array(
      'label'  => 'Site Colors',
      'groups' => array('header', 'buttons', 'links'),
    ),
    array(
      'label'  => 'Front Page',
      'groups' => array('hero', 'block_1', 'block_2'),
    ),
  ),

  // Optional: sub-module list rendered as a collapsed accordion at the top of the
  // admin page. Helps site architects know what to enable.
  'submodules' => array(
    array(
      'name'        => 'Design Tokens: Color',
      'machine'     => 'design_tokens_color',
      'description' => 'Adds color pickers and scheme presets.',
    ),
  ),

  // Token groups for organizing the admin UI. Can be a simple string label or an
  // array with 'label' and optional 'description' keys.
  'groups' => array(
    'header'     => array(
      'label'       => t('Navigation & Footer'),
      'description' => t('Primary brand color — drives nav, footer, buttons, and links.'),
    ),
    'typography' => t('Typography'),
  ),

  // Available tokens. Each token's 'type' must be provided by an enabled sub-module;
  // unknown types are silently ignored (graceful degradation).
  'tokens' => array(
    'color-primary' => array(
      'label'        => t('Background'),
      'type'         => 'color',
      'default'      => '#6e0e0a',
      'group'        => 'header',
      'utility'      => TRUE,       // opt into utility class generation
      'contrast_with' => 'auto',   // auto-pick best contrast text color
    ),
    'font-heading' => array(
      'label'   => t('Heading Font'),
      'type'    => 'font',
      'default' => 'Merriweather, Georgia, serif',
      'group'   => 'typography',
    ),
  ),

  // Pre-defined schemes. Only token types provided by enabled sub-modules are applied.
  'schemes' => array(
    'default' => array(
      'title'  => t('My Theme (default)'),
      'tokens' => array(
        'color-primary' => '#6e0e0a',
        'font-heading'  => 'Merriweather, Georgia, serif',
      ),
    ),
  ),
);
```

### Important: Token defaults must match `opera-variables.css`

When Design Tokens is active, it removes the theme's `variables_file` and injects its own
`:root {}`. This means the `default` values in `tokens.inc` are what the site uses — not
the values in `opera-variables.css`. These two must be kept in sync. A mismatch causes
visible color differences between Design Tokens active vs. inactive states.

**Example of a past bug:** `color-hero-text` was `#002000` in `tokens.inc` but `#ffffff`
in `opera-variables.css`. Hero text appeared white without Design Tokens and dark green
with it. Fixed by setting both to `#ffffff`.

---

## Admin UI

### URL Structure

| Path | Purpose |
|---|---|
| `admin/appearance/tokens` | Overview — lists all themes with token support |
| `admin/appearance/tokens/%theme` | Token settings for a specific theme |

### Settings Page Layout

1. Link to theme settings (for non-token options)
2. Sub-module status accordion (if `submodules` declared in `tokens.inc`)
3. Collapse all / Show preview buttons
4. Preset scheme selector
5. Token groups, organized under section headers (if `sections` declared in `tokens.inc`)
6. Save / Reset to defaults buttons

### Section Headers

If `$info['sections']` is declared in `tokens.inc`, `design_tokens_settings_form()` inserts
`<h3 class="design-tokens-section-header">` dividers between the relevant token group
fieldsets. Styled in `css/design-tokens-admin.css`. Fully backward compatible.

### Sub-module Accordion

If `$info['submodules']` is declared, a collapsed `<details>` element appears at the top
of the page listing each sub-module with its name, one-sentence description, and
Enabled/Not enabled status. Links to the modules admin page.

### Live Preview

Modern approach — no image generation, no server round-trips:

1. Admin page renders an iframe showing the live site
2. JavaScript listens to field `input` events in real-time
3. Uses `postMessage` to send updated CSS variable values to the iframe
4. Iframe applies them instantly as inline `:root {}` overrides
5. No page reload required

### Important: Admin theme context

The Design Tokens admin page renders under the **site's admin theme** (e.g. Seven), not
the configured theme. This means hook implementations in a theme's `template.php` do NOT
fire on this page. Any admin page logic that needs to run for a specific theme must be
placed in the Design Tokens module itself (e.g. `design_tokens_settings_form()` reading
theme-provided data from `tokens.inc`).

---

## Key Hooks

### Hooks the parent module implements
- `hook_css_alter()` — removes static variables file, injects the `:root {}` inline CSS
- `hook_js_alter()` — loads preview listener script for supported themes
- `hook_menu()` — registers admin pages
- `hook_permission()` — `administer design tokens`

### Hooks sub-modules implement
- `hook_design_tokens_types()` — registers a token type and its field callback

### Hooks themes/modules can implement
- `hook_design_tokens_info_alter(&$info, $theme)` — alter token definitions after loading
- Documented in `design_tokens.api.php`

---

## Sub-module: design_tokens_color

Registers the `color` token type. Provides:
- Color swatch + hex text field for each color token
- Scheme preset selector (populates all color fields at once via JS)
- Contrast ratio badges on text/background token pairs
- Group indicator dots in fieldset legend (red = Fail, orange = AA Large only)
- `hook_requirements()` reports contrast failures on the Status page
- Live preview updates via postMessage

**Status:** Complete and functional.

---

## Sub-module: design_tokens_font

Registers the `font` token type. Provides:
- Font selector with system stack presets and Google Fonts integration
- Google Fonts loaded via `hook_css_alter()` (NOT `hook_preprocess_html` — unreliable for sub-modules)
- Custom (non-preset) fonts: `design_tokens_font_extract_name()` extracts the first font
  name and builds a Google Fonts URL automatically
- Live preview updates via postMessage

**Status:** Complete and functional.

---

## Sub-module: design_tokens_utility

Generates CSS utility classes from token definitions, letting site architects style
individual blocks by adding a class in the layout editor.

Tokens with `'utility' => TRUE` in `tokens.inc` opt into class generation.

**Status:** In development.

---

## Opera Integration

Opera is the reference implementation and primary test case. See `themes/opera/tokens.inc`
for a full real-world example of all `tokens.inc` features.

### Opera token groups (in section order)

**Site Colors:** header (Navigation & Footer / primary), header_bar (Logo Bar), secondary,
buttons, links, cards

**Typography:** typography (font-heading, font-body)

**Front Page:** hero, block_1–block_9

### Opera-specific hooks in template.php
- `opera_css_alter()` — injects computed `--color-block-N-link` and `--color-block-N-text`
  variables based on WCAG luminance of each block's background color
- `opera_design_tokens_info_alter()` — hides block color groups beyond `front_page_block_count`

---

## Development Notes

- Developed alongside Opera in the same DDEV environment
- Independent project — separate git repo from Opera
- Opera is used as the reference test theme during development
- Use `bee` as preferred CLI tool for Backdrop operations
- Follow Backdrop coding standards (see global CLAUDE.md)
- PHP compatible to 7.1 minimum
