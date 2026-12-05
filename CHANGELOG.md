# FrostmourneSims changelog

## v0.1.2 Beta

- Added all six custom Frostmourne glyphs to the class selectors and character importer.
- Unknown glyphs retain their original identifiers and socket positions through JSON export and import. The importer warns that their effects are excluded from simulation.
- FrostmourneExporter 2.0.2 preserves socket positions, including gaps between equipped glyphs.
- The engine accepts the Frostmourne item IDs for Reckoning, Shattering Throw and Omen of Clarity. Quick Pain retains its haste interaction. The Flametongue regression verifies 2% spell critical strike chance per imbued weapon.
- Pending verification includes an in-game check of FrostmourneExporter 2.0.2 and a direct client record linking the Glyph of Stars item #131085 to its use spell.

## v0.1.1 Beta

- Added six confirmed race and class combinations. Independently selected racial kits carry through character import, simulation, APL, JSON export and Batch.
- Level 80 base attributes for the added combinations still use inherited values pending in-game measurements.

## v0.1.0 Beta

- Initial GitHub Pages release with the Frostmourne equipment catalog, strict and estimated item-effect modes, all gear phases visible by default and the `/fme` character importer.
