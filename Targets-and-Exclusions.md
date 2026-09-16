# Targets and Exclusions

## Target containers

Selects are enhanced when they appear inside:

- `.wp-pretty-filters`
- `.wp-filter`
- `.media-toolbar`
- `.postbox .inside`
- `.tablenav`
- `.form-table`
- `.form-wrap`
- `.customize-pane-parent`

This scoped approach avoids changing every select on every administration screen.

## Excluded controls

WP Chosen intentionally skips controls that are already enhanced or owned by known third-party interfaces. Exclusions include:

- the custom-field key selector;
- Advanced Custom Fields names;
- Easy Digital Downloads and Sugar Calendar names;
- selects already marked for Chosen or Select2;
- WooCommerce enhanced, product, customer, and category searches;
- LearnDash binary selectors; and
- SendGrid settings selects.

## Why exclusions matter

Running two select-enhancement libraries on the same field can duplicate controls, hide values, break events, or prevent submission. If a third-party field conflicts with WP Chosen, report the precise selector and owning plugin so a narrow exclusion can be reviewed.

## Custom containers

There is no PHP filter for the JavaScript selector list. Extensions that need a separate control enhanced can enqueue code after `wp-chosen` and initialize Chosen on that control, while preserving the same exclusions and event behavior.
