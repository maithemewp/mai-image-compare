# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

0.2.2 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: `@wordpress/scripts` 37 and every `@wordpress/*` package on its latest major, Playwright 1.65.2, a fresh `package-lock.json`, `build/` rebuilt, the unused `webpack-remove-empty-scripts` removed, PHPStan at level 5 with a day-one baseline (2 errors), `config.platform.php` pinned to `Requires PHP` 8.2, the fleet `.distignore` and `.gitattributes`, and `CLAUDE.md` renamed to `AGENTS.md` with `CLAUDE.md` as a symlink. The e2e suite passed on the new build (front end 49/49, editor 23/23), and the block inserts, saves, reloads without an invalid-content warning, and renders on a second local Mai site.

## Next

- Patch release with the new build and exclusions, when Mike approves it.

## Blocked / waiting on

- Client feedback on the 0.2.0 handle (do people now notice they can drag), carried over from the 2026-09-30 state.

## Verify

- `node tests/e2e/frontend.mjs` and `node tests/e2e/editor.mjs` against the local site named in `tests/e2e/README.md`. The editor run leaves its "MIC Editor Test" post behind; delete it afterwards.
- `zsh ~/Plugins/.agents/audit.sh mai-image-compare`: the only remaining line is the 10 dev advisories wp-scripts 37 pins.
- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- The component's divider is one unbroken line inside its shadow DOM. Making it stop at the circle would mean hiding it and drawing our own, relying on internal overflow clipping. Rejected as fragile.
- The fleet `.gitattributes` and `.distignore` leave out `src/js/` but no longer `src/css/`, `webpack.config.js` or `composer.lock`, so those now ship. That is the agreed single fleet list.
- On a site whose editor loads without the canvas iframe, the editor logs "the name img-comparison-slider has already been used with this registry". It happened with the old build too, and the block still works.
- The handle filter output is not escaped (escaping strips SVG). It is code-only input.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
