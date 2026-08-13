# Native Elementor/Astra Implementation Patterns

## Contents

1. Architecture
2. Persistence boundary
3. Elementor JSON helpers
4. Global colors
5. Responsive typography
6. Native component recipes
7. Astra integration
8. Editable WordPress content
9. CSS exception policy
10. Migration workflow
11. Verification

## 1. Architecture

Use a plugin only as an importer and setup tool:

- bootstrap and hooks;
- design-system seeding;
- Elementor builder helpers;
- native reusable components;
- page definitions and exact copy;
- menu, form, Astra, and asset setup;
- admin import controls.

The plugin may write data into WordPress, but the frontend design must not require the plugin to keep serving CSS or markup.

Keep responsibilities separate. A useful structure is:

```text
plugin.php
includes/design-system.php
includes/elementor-helpers.php
includes/native-components.php
includes/pages.php
includes/seed.php
templates/pages/*.php
```

## 2. Persistence Boundary

Persist design in:

- active Elementor Kit `_elementor_page_settings`;
- page `_elementor_data`;
- page `_elementor_page_settings`;
- Astra theme options/theme mods;
- WordPress menus, widgets, forms, and attachments.

Do not rely on:

- an enqueued plugin stylesheet;
- plugin body classes;
- frontend hooks that inject page markup;
- CSS variables declared only in plugin CSS;
- JavaScript that reconstructs layout;
- shortcodes for ordinary visual blocks.

Version migrations. Seed defaults once, then avoid overwriting administrator changes. For later schema versions, update only the new or explicitly migrated tokens.

## 3. Elementor JSON Helpers

Helpers must write actual controls. Keep class parameters out of native helpers.

```php
function native_column( array $widgets, int $size = 100, array $settings = array() ): array {
	return element( 'column', array_merge( array( '_column_size' => $size ), $settings ), $widgets );
}

function native_section( array $columns, array $settings ): array {
	return element( 'section', $settings, $columns );
}
```

Use `__globals__` to connect controls to global colors and typography while retaining a local fallback value:

```php
$settings['title_color'] = '#2A2620';
$settings['__globals__']['title_color'] = 'globals/colors?id=text';
$settings['__globals__']['typography_typography'] = 'globals/typography?id=brand_h2';
```

Common native control groups:

- section: layout, content width, min-height, gap, padding, margin, background, image, overlay, position, size;
- column/container: width, alignment, padding, background, border, radius, shadow;
- heading: tag, color, typography, margin, alignment;
- text: color, typography, margin, alignment;
- button: background, text color, border, radius, padding, typography, alignment, width;
- image: media data, width, height, object-fit, position, radius, shadow.

Include desktop/tablet/mobile control keys whenever the layout or size changes across breakpoints.

## 4. Global Colors

Use semantic names, not component-specific hex labels. Example:

```text
brand_primary
brand_secondary
accent
text_strong
text_muted
text_inverse
surface_page
surface_card
surface_alt
surface_dark
border_subtle
```

System colors may occupy Elementor’s four built-in slots; add the rest as custom global colors. Preserve stable IDs so existing widgets keep their references.

Map the same palette into Astra’s global palette. Use Astra palette variables for theme options where supported.

## 5. Responsive Typography

Create distinct custom global typography records rather than one generic “titles” font.

Recommended baseline scale:

| Style | Desktop | Tablet | Mobile | Weight | Line-height |
|---|---:|---:|---:|---:|---:|
| Display | 5.5rem | 4.25rem | 2.75rem | 500 | 0.96em |
| H1 | 4.5rem | 3.5rem | 2.5rem | 500 | 1em |
| H2 | 3.25rem | 2.65rem | 2.1rem | 500 | 1.06em |
| H3 | 2rem | 1.75rem | 1.5rem | 600 | 1.12em |
| H4 | 1.5rem | 1.35rem | 1.2rem | 600 | 1.2em |
| Lead | 1.25rem | 1.125rem | 1.05rem | 400 | 1.55em |
| Body | 1rem | 1rem | 1rem | 400 | 1.7em |
| Small | .875rem | .875rem | .825rem | 400 | 1.6em |
| Meta | .875rem | .875rem | .825rem | 700 | 1.4em |
| Kicker | .8125rem | .8rem | .75rem | 700 | 1.3em |
| Button | .8125rem | .8125rem | .8rem | 700 | 1em |
| Statistic | 1.75rem | 1.55rem | 1.35rem | 500 | 1em |

Adjust the scale to the brand and composition. Maintain hierarchy and readable line lengths.

For every global typography record, persist:

```text
typography_typography
typography_font_family
typography_font_weight
typography_font_size
typography_font_size_tablet
typography_font_size_mobile
typography_line_height
typography_line_height_tablet
typography_line_height_mobile
typography_letter_spacing
typography_letter_spacing_tablet
typography_letter_spacing_mobile
typography_text_transform
```

Set `typography_text_transform` explicitly to `none` for display and H1–H4. Otherwise Elementor’s system typography may leak uppercase into custom titles. Use uppercase only for styles such as kicker and button when intended.

Use semantic HTML tags independently from visual scale. A hero may be an H1 using Display typography; a CTA may be an H2 using H1 typography. Keep one H1 per page.

Mirror H1–H4, body size, family, weight, and line-height in Astra so non-Elementor content follows the same hierarchy.

## 6. Native Component Recipes

### Card

Build a card as a column/container containing image, label, H3/H4, body, and optional button. Store directly on the card wrapper:

- surface global color;
- subtle border global color;
- radius;
- shadow;
- desktop/mobile padding;
- vertical alignment.

Store image height, object-fit, and radius on the image widget. Store all button styling on the button widget. Do not add `.card`, `.card-title`, or variant classes.

### Section heading

Use a two-column section: kicker + H2 on the left, lead/body on the right. Use native responsive padding and column widths. Add `_element_id` only when the section is an anchor.

### Price row

Use an inner section/container with label and value columns. Apply the bottom border and vertical padding to the row. Do not generate price markup in an HTML widget.

### Schedule

Represent each event as an editable column/card with date, H3, and metadata widgets. Use native width and responsive stacking.

### Statistics

Use an inner section with one column per statistic. Apply Statistic typography to the number and Small/Meta typography to the label.

### Partner grid

Use one native column/container per logo. Set surface, padding, radius, image height, and `object-fit: contain` through Elementor controls.

### Hero and CTA

Apply background image, overlay, min-height, padding, alignment, and colors to the native section. Use Display/H1 typography deliberately. Configure button variants on each button widget.

### Component tokens

Elementor global settings do not cover every card/control property. Keep a centralized PHP array or helper defaults for repeated native values:

```php
card_default = surface_card + border_subtle + 1.125rem radius + shadow + responsive padding
card_feature = alternate surface + larger padding
button_primary = brand background + inverse text + pill radius
button_outline = transparent + brand/inverse border
image_card = fixed responsive height + cover + card radius
```

Helpers must expand these tokens into Elementor settings. Never turn token names into CSS classes.

## 7. Astra Integration

Use Astra for native site chrome:

- site identity and logo;
- desktop/mobile header builders;
- WordPress menu locations;
- native header button;
- footer builder and widget areas;
- global palette and typography;
- content width and page layout.

Seed a starting configuration once. Leave subsequent Customizer changes untouched unless a versioned migration explicitly targets one option.

Test Astra without the importer plugin. Header and footer must remain usable and visually coherent.

## 8. Editable WordPress Content

Menus must remain WordPress menus. Footer content must remain WordPress/Astra widgets or blocks. Images and documents must live in the media library.

Prefer an Elementor-native form widget or a form plugin whose own settings cover the required editable result. A shortcode is an integration boundary, not permission to style the form with project CSS. If the integration cannot meet the design natively, report the limitation and propose another integration.

Do not destroy editor customizations on repeat imports. Update only managed records or require explicit regeneration when page data will be replaced.

## 9. CSS Exception Policy

Default and required architecture: no custom CSS.

When Elementor, Astra, WordPress, or a third-party integration cannot express a requirement natively:

1. verify the missing control;
2. propose a native simplification or another compatible widget/plugin;
3. report the limitation to the user;
4. do not add CSS unless the user explicitly authorizes that exception;
5. if authorized, isolate and document it as remaining technical debt rather than treating it as part of the design system.

Do not retain a large legacy stylesheet merely because migrated blocks no longer match its selectors. Remove obsolete selectors progressively after confirming no page uses them.

## 10. Migration Workflow

For an existing class-heavy site:

1. inventory classes, HTML widgets, stylesheet selectors, and plugin frontend hooks;
2. create stable global color and typography IDs;
3. build native component helpers;
4. migrate one reference page completely;
5. replace HTML widgets with nested native structures;
6. ensure migrated elements contain no class keys;
7. regenerate Elementor CSS/cache;
8. compare active-plugin and disabled-plugin screenshots;
9. migrate remaining pages by component family;
10. remove CSS selectors only when no remaining page depends on them.

Do not delete a legacy stylesheet before all consumers are migrated.

## 11. Verification

Audit saved Elementor JSON, not only source templates. Count:

- elements with `css_classes` or `_css_classes`;
- HTML widgets;
- global color references;
- global typography references;
- missing responsive settings where required.

For a fully migrated reference page, target:

```text
presentation classes = 0
avoidable HTML widgets = 0
plugin stylesheet required for core design = no
```

Capture desktop, tablet, and mobile screenshots. If a global style looks wrong, inspect browser computed styles and matched CSS rules; Elementor system styles can leak transform or typography properties when a custom global record omits them.

Temporarily deactivate only the importer plugin, verify HTTP and screenshots, and reactivate it immediately. Do not disable Elementor, Astra, or required content integrations unless the user specifically requests that test.

Finally run PHP lint, `git diff --check`, HTTP checks, and `git status --short`.
