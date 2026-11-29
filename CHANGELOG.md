# Changelog

## [Unreleased] — from 7a82f27 to e00813b (2026-11-29)

### Added
- Recommended products can now be manually sorted in the CMS. The "Also Recommended Products" grid has drag-and-drop ordering, and the saved order is stored on the relation and used when recommendations are listed.
- A database index on the sort column of the recommended-products join table to keep ordered lookups fast.

### Changed
- The CMS labels for the two recommendation grids are clearer: "Also Recommended Products (if you buy this, also get ...)" and "Recommended For (if you bought something else, we would recommend this)".
- The "archive" action was no longer explicitly removed from these grids; they now use the standard product grid configuration as is.
- The module now requires `sunnysideup/ecommerce` at `5.x-dev` instead of any version (`*`), aligning it with Silverstripe 5.
- Minor internal tidying of the recommendation form, modifier and extension (stricter comparisons, removal of redundant checks, consistent use of the owner accessor).

### Fixed
- Configuration lookups for the maximum number of recommended products now use the proper owner accessor (`getOwner()`) rather than the raw property.

### Dependencies
- `sunnysideup/ecommerce`: constraint changed from `*` to `5.x-dev`.
- Sortable rows in the grid use `UndefinedOffset\SortableGridField` (`GridFieldSortableRows`), which is now used in code but not declared in `composer.json`.

### ⚠️ Review carefully
- **Database change:** a new `SortOrder` column is added to the many-many join table for recommended products, plus an index. Run `dev/build` on deploy. Existing recommendations will have empty/0 sort values until re-ordered.
- **Undeclared dependency:** the sortable grid class comes from the `undefinedoffset/sortablegridfield` package, which is not listed in this module's requirements. The CMS may error if it is not installed through another package.
- **Dependency constraint:** requiring `5.x-dev` of ecommerce may block installs on projects using stable releases or older ecommerce versions.
- **Behaviour change:** `EcommerceRecommendedProducts()` is now overridden to always sort by `SortOrder`; this affects the cart modifier's recommendations. Note that the "also recommended" list then applies a `PopularityRank` sort afterwards, which may override the manual order.
- The recommendation form no longer replaces non-`FieldList` fields/actions with an empty list; callers passing something else will now fail.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
