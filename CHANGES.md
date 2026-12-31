# Changelog

## 0.2.4 (12/31/26)
* Fixed: On PHP older than 8.2 the plugin now turns itself off with a notice in the Dashboard, instead of taking the whole site down.

## 0.2.3 (12/9/26)
* Changed: Rebuilt the scripts with `@wordpress/scripts` 37.
* Changed: [Developers] Plugin updates no longer download development files.

## 0.2.2 (12/7/26)
* Changed: Updated the plugin updater to version 6.0.

## 0.2.1 (9/30/26)
* Added: The Mai icon on the Dashboard > Updates screen when Mai Engine is active.

## 0.2.0 (9/30/26)
* Added: A clearer slider handle. It's now a 48px circle with a 2px white border, 2px arrows and a soft shadow, and the divider line is 2px with a shadow, so both stay visible on light and dark photos.
* Added: `--mai-image-compare-handle-*` and `--mai-image-compare-divider-*` CSS custom properties for theming the handle and divider.
* Added: `mai_image_compare_handle` filter to replace the arrows inside the handle with your own markup.
* Changed: The component's `--divider-*` and `--default-handle-*` properties no longer style the block. Use the `--mai-image-compare-*` names instead.

## 0.1.0 (9/21/26)
* Initial release.
