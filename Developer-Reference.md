# Developer Reference

## Script and style handles

- `jquery-chosen` is the default handle for the bundled Chosen library.
- `wp-chosen` is the plugin's integration script and stylesheet handle.

The library handle is filterable:

```php
add_filter( 'wp_chosen_enqueue_handle', function () {
	return 'my-existing-chosen-handle';
} );
```

Use this only when the replacement handle provides a compatible Chosen implementation before `wp-chosen` runs.

## JavaScript options

The packaged integration uses:

```js
{
  disable_search_threshold: 13,
  search_contains: true
}
```

## Refreshing a changed select

When extension code changes the options in an already enhanced select, notify Chosen:

```js
jQuery( '#my-select' ).trigger( 'chosen:updated' );
```

If the field itself is replaced, initialize the new element after it enters the document. Do not bind WP Chosen to a field already managed by Select2, selectWoo, or another Chosen instance.

## Public PHP helpers

- `wp_chosen_get_plugin_url()` returns the plugin asset URL.
- `wp_chosen_get_asset_version()` returns the packaged asset version, or a changing value when `SCRIPT_DEBUG` is enabled.
