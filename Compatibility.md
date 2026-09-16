# Compatibility

## WordPress administration

WP Chosen is designed for administration screens and the Customizer. It does not automatically enhance arbitrary theme-side forms.

## Third-party select libraries

Select2, selectWoo, Chosen instances owned by another plugin, and several plugin-specific search controls are excluded. This prevents competing libraries from binding to the same field.

## Accessibility

The original select remains in the document and the enhanced control mirrors its value. Site owners should still test keyboard navigation, focus indication, labels, contrast, and screen-reader behavior with their actual administration color scheme and plugin stack.

## JavaScript failures

If JavaScript fails before WP Chosen initializes, the native select should remain usable. A blank or duplicated field usually indicates an asset conflict, a second enhancement library, or markup changed after initialization.

## Generated assets

The repository keeps SCSS sources and generated runtime CSS synchronized. Development changes should use the project's build commands and pass `npm run build:check`; packaged CSS should not be edited independently.
