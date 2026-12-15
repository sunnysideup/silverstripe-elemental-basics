# Breaking changes: 5 -> main

Compared: `5` (f9ede02) -> `main` (3ad5d0b), generated 2026-12-07.

## Summary

Main requires Silverstripe 6 (framework, admin, elemental 6), moves a previously global trait into a namespace, and changes where the Spacing/Colours tabs are inserted and how spacing options are resolved.

## Breaking changes

### PHP

- `BaseElementSummaryTrait` moved from the global namespace to `Sunnysideup\ElementalBasics\BaseElementSummaryTrait`. Any `use BaseElementSummaryTrait;` in your element classes (without a namespace import) will fail. Fix: add `use Sunnysideup\ElementalBasics\BaseElementSummaryTrait;` or reference the new FQCN.
- `BaseElementExtension::updateCMSFields()`: the "Spacing" and "Colours" tabs are now inserted after the `Settings` tab instead of `Main`. If your project has no `Settings` tab, or relies on tab order or on code that targets the position after `Main`, the tabs may be missing or placed differently (unconfirmed for the missing case).
- Margin/padding option handling changed: new config `margin_only_options` and `padding_only_options` are used for margin and padding fields respectively, falling back to `margin_and_padding_options` when empty. Behaviour stays the same only if you do not set these. If you already used these names for something else, behaviour will differ.

### Configuration

- No YAML changes. Note that the new configs `margin_only_options` and `padding_only_options` default to empty (fall back to `margin_and_padding_options`).

### Composer

- `silverstripe/framework` `^5.0` -> `^6.3.10`; `silverstripe/admin` `^2.0` -> `^3.0`; `dnadesign/silverstripe-elemental` `^5` -> `^6.0`. The site must be upgraded to Silverstripe 6 (and its PHP requirements).
- `sunnysideup/selected-colour-picker` `5.x-dev` -> `dev-main`. This needs a compatible dev-main version and may require `minimum-stability: dev`.
- Removed require-dev packages: `sunnysideup/sswebpack_engine_only`, `silverleague/ideannotator`, `phpunit/phpunit`, `squizlabs/php_codesniffer`, `silverstripe/standards`, `phpstan/extension-installer`. Only affects development of this module itself (tests, linting); add them to your own project if you relied on them via this module.
