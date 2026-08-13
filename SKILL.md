---
name: wp-elementor-template-plugin
description: Create, improve, migrate, or audit WordPress sites and importer plugins that build fully editable Elementor pages with Astra, using native Elementor controls and persistent Elementor/Astra global design variables instead of presentation CSS classes or plugin-dependent styles. Use for Elementor page generation, Astra headers/footers, design systems, responsive typography, colors, cards, buttons, forms, menus, media assets, mockup-to-WordPress conversions, or migrations away from custom CSS/classes.
---

# WP Elementor Template Plugin

## Core Principle

Build the site as native, persistent Elementor and Astra data.

Store layout and appearance in Elementor element settings, Elementor Site Settings, Astra Customizer settings, WordPress menus/widgets, and the media library. A generated page must retain its core design when the importer plugin is disabled.

Do not use CSS classes or external/custom CSS for presentation. Do not reproduce a mockup by pasting HTML.

## Required Workflow

1. Inspect the mockup, existing Elementor JSON, Astra settings, plugin/importer, assets, and dirty worktree.
2. Define the global design system before building page blocks.
3. Map each visual property to an Elementor or Astra native control.
4. Build with standard Elementor sections/containers, columns, and widgets.
5. Store editable content in WordPress/Elementor rather than generated HTML.
6. Import, clear Elementor caches, inspect saved JSON, and verify visually.
7. Disable the importer plugin temporarily and confirm the design persists; reactivate it immediately.

Read [references/implementation-patterns.md](references/implementation-patterns.md) completely before creating or significantly changing an importer, builder, design system, page, header/footer, form, or CSS architecture.

## Native-Only Rules

- Keep `css_classes` and `_css_classes` empty for page presentation.
- Permit `_element_id` only for meaningful anchors or integrations.
- Use no HTML widget when standard widgets and nested Elementor structures can express the content.
- Use no plugin stylesheet for page blocks, cards, grids, typography, colors, buttons, spacing, borders, radii, shadows, image sizing, backgrounds, overlays, alignment, or responsive behavior.
- Use no generated `<style>` tag, inline CSS string, pseudo-element decoration, or JavaScript layout workaround.
- Do not use `!important` to make a generated page design work.
- Do not introduce custom CSS for an integration without explicit user approval. If native controls cannot express a requirement, report the limitation and propose a native alternative first.
- Do not require Elementor Pro unless the user explicitly accepts that dependency.

## Global Design System

Create named Elementor global colors and typography before composing blocks. Also map the relevant values into Astra so theme chrome and Elementor content share one system.

Define semantic colors such as:

- brand primary, brand secondary, accent;
- text strong, text muted, inverse text;
- surface page, surface card, surface alternate, surface dark;
- border/subtle separator;
- success, warning, and error when needed.

Define separate responsive typography styles for:

- display/hero;
- H1, H2, H3, H4;
- lead/emphasis;
- body;
- small text;
- meta/information;
- eyebrow/kicker;
- button;
- key statistic.

Use `rem` for font sizes, `em` for line-height and letter-spacing, and explicit desktop/tablet/mobile values. Store family, weight, transform, line-height, and letter-spacing in every style so Elementor system defaults cannot leak into it.

Create semantic component tokens or helper defaults for cards and repeated UI: background, border, radius, shadow, padding, image height/object-fit, button variant, and responsive spacing. Elementor does not provide global variables for every control, so encode these defaults in native builder helpers that write real Elementor settings—not CSS classes.

## Editable Content

- Use heading widgets for semantic H1–H4.
- Use text-editor widgets for paragraphs, labels, metadata, and prices.
- Use image widgets with media-library assets and native dimensions/object-fit/radius.
- Use button widgets with native colors, border, radius, padding, typography, and link settings.
- Build cards, price rows, schedules, statistics, galleries, and partner grids from sections/containers, columns, and widgets.
- Use WordPress menus and Astra builders for navigation/footer chrome.
- Use a native form widget or a form plugin whose own controls can produce the required editable result without project CSS.
- Preserve supplied copy unless the user asks to rewrite it.

## Verification

Run checks proportionate to the change:

- `git diff --check`;
- PHP lint in the available PHP/WordPress container;
- importer execution and Elementor cache clearing;
- HTTP checks on affected pages;
- JSON audit proving no presentation classes and no avoidable HTML widgets;
- desktop, tablet, and mobile screenshots;
- computed-style checks for global typography when cascade conflicts are suspected;
- temporary importer-plugin deactivation, screenshot/HTTP verification, and immediate reactivation;
- `git status --short` to preserve unrelated user files.

When reporting completion, state any remaining CSS or plugin dependency precisely. Never claim a page is independent merely because it uses Elementor widgets.
