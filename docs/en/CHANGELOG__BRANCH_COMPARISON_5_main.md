# Breaking changes: 5 -> main

Compared: `5` (e00813b) -> `main` (796f229), generated 2026-12-07.

## Summary

`main` targets Silverstripe 6 (framework ^6.3.10, recipe-cms ^6.0) and no longer supports Silverstripe 4/5. It also changes a few public behaviours in this module.

## Breaking changes

### PHP

- `EcommerceAlsoRecommendedDOD` now extends `SilverStripe\Core\Extension` instead of `DataExtension`. Code relying on `DataExtension` behaviour or type checks may break. Check any subclasses or `instanceof` checks.
- `RecommendedProductsModifier`: the method `i18n_plural_name()` was replaced by `plural_name()`. Callers of `i18n_plural_name()` must switch to `plural_name()`.
- `RecommendedProductsModifier::getModifierForm()` signature now has nullable typed parameters (`?Controller`, `?Validator`) and `Validator` comes from `SilverStripe\Forms\Validation\Validator`. Subclasses overriding it must match.
- `RecommendedProductsModifierForm`: submitted values are now parsed differently. Only values `1`, `'1'`, `true` or `'on'` count, keys must contain `|`, the class must be a `DataObject` subclass, and the ID must be greater than 0. Previously only the integer `1` was accepted, so the old check effectively never matched. Custom code posting other values may now behave differently.
- `RecommendedProductsModifierForm`: the buyable title in the default (non-template) checkbox label is now HTML-escaped. Any HTML in product titles will now show as text.
- Product grid fields in `EcommerceAlsoRecommendedDOD::updateCMSFields()` no longer include the archive action (`GridFieldArchiveAction` removed). The CMS UI changes.
- `ArrayData` and `ArrayList` now come from `SilverStripe\Model\...` (Silverstripe 6 adaptation, not breaking on its own).

### Database

- `RecommendedProductsModifier` now sets `$table_name = 'RecommendedProductsModifier'`. Previously the table name was derived from the namespaced class name or default. If the old table had a different name, data will not be found. Check and rename the table or migrate the data (unconfirmed).

### Configuration

- `_config/database.legacy.yml`: the `classname_value_remapping` config moved from `SilverStripe\ORM\DatabaseAdmin` to `SilverStripe\Dev\DbBuild`. This is a Silverstripe 6 change. Custom config targeting `DatabaseAdmin` for these classes must be moved to `DbBuild`.

### Composer

- `silverstripe/recipe-cms` changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 are no longer supported.
- Added `silverstripe/framework` `^6.3.10`.
- `sunnysideup/ecommerce` changed from `5.x-dev` to `dev-main`. Your project must use a compatible ecommerce branch.
- Added the requirement `undefinedoffset/sortablegridfield` `^3.0`.
