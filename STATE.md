# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

0.2.4 is released (the PHP guard: on PHP older than 8.2 the plugin turns itself off with a notice). It is on `@wordpress/scripts` 38 with every npm and Composer package current. The rebuild left `build/` unchanged, so the e2e suite was not rerun. It last passed on the 0.2.3 build (front end 49/49, editor 23/23).

## Next

Nothing planned.

## Blocked / waiting on

- Client feedback on the 0.2.0 handle (do people now notice they can drag), carried over from the 2026-09-30 state.

## Verify

- `node tests/e2e/frontend.mjs` and `node tests/e2e/editor.mjs` against the local site named in `tests/e2e/README.md`. The editor run leaves its "MIC Editor Test" post behind; delete it afterwards.
- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- The component's divider is one unbroken line inside its shadow DOM. Making it stop at the circle would mean hiding it and drawing our own, relying on internal overflow clipping. Rejected as fragile.
- The fleet `.gitattributes` and `.distignore` leave out `src/js/` but no longer `src/css/`, `webpack.config.js` or `composer.lock`, so those now ship. That is the agreed single fleet list.
- On a site whose editor loads without the canvas iframe, the editor logs "the name img-comparison-slider has already been used with this registry". It happened with the old build too, and the block still works.
- The handle filter output is not escaped (escaping strips SVG). It is code-only input.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev` before committing vendor.
