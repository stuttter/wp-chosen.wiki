# Troubleshooting and FAQ

## A select was not enhanced

Confirm that it is inside a supported target container and is not covered by an exclusion. Search is hidden for controls with 13 or fewer choices, but the enhanced presentation may still be active.

## A select appears twice

Another plugin is probably initializing Chosen, Select2, or selectWoo on the same element. Identify the field's classes and owning plugin, then remove one initializer or add a narrow exclusion in custom integration code.

## Choices changed but the control did not

Trigger `chosen:updated` after changing the original select's options or selected value.

## The control does not match a custom color scheme

Load narrowly scoped overrides after `wp-chosen`. Include normal, hover, focus, active, disabled, and multiple-choice states.

## Does WP Chosen change stored values?

No. It changes the interface around native selects. Submitted names and values remain those of the original field.

## Can it enhance front-end forms?

Not automatically. The plugin targets WordPress administration and Customizer containers. A theme or plugin can enqueue and initialize compatible assets separately for a front-end use case.

## Where should bugs be reported?

Use [GitHub Issues](https://github.com/stuttter/wp-chosen/issues) for reproducible development issues or the [WordPress.org support forum](https://wordpress.org/support/plugin/wp-chosen/) for site support.
