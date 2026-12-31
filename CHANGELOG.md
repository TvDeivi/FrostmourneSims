# FrostmourneSims changelog

## v0.1.61 Beta

- Added 35 Live on-use trinket effects with exact item IDs, magnitudes, durations and shared cooldowns. Corrected passive weapon warnings and the misleading armor penetration line on Omen of Ruin. Classic remains unchanged.

## v0.1.60 Beta

- Corrected 1,741 equipment records from exact Live IDs, including 106 item levels, ranged attack power, permanent bonuses, weapon damage, sockets and profession requirements. Existing proc estimates and phase rules are unchanged.

## v0.1.59 Beta

- Phase 2 allows one fishing Stormjewel across all slots, no regular epic cuts and at most three Dragon’s Eyes with Jewelcrafting. Gear, Batch, BiS Finder and gem tools now enforce the confirmed limits. Saved characters retain their exact IDs.
- BiS Finder avoids strictly weaker ordinary cuts of the same color and stat mix while preserving cap alternatives. Physical gem suggestions now respect phase 2. New mages start with the existing Fire P2 gear preset.
- Replaced all six remaining inherited T8 profiles using Frostmourne encyclopedia screenshots. Thanks to @perseo894-sudo for #4 and #5.
- Fixed cross-character capacitor auras during concurrent simulations, including Reign of the Dead.

## v0.1.58 Beta

- Restored Embersoul and Doomhammer as base weapons. A source label incorrectly hid them as upgrades.
- Corrected 62 Tier 8 items using exact Live IDs, including Feral imports. Restored ranged attack power on six additional Hunter pieces. Six legacy Tier 8 records still need Live data.
- Thanks to @perseo894-sudo for reporting #5 and #6.

## v0.1.57 Beta

- Batch and BiS Finder now show one read-only Gear layout at a time. Switch between the original and the selected finalist, filter to changed slots or select a highlighted piece to inspect both copies.
- Item, gem and enchant markers distinguish what changed. Local tooltips, gem icons and grouped materials help check the details before equipping.
- Compact finalists show differences and statistical status. Confidence intervals, stats and technical details are collapsible. Search and combat calculations are unchanged.

## v0.1.56 Beta

- BiS Finder now uses the Batch Adaptive search core to combine complete gear sets, explore synergy and keep room for random candidates. Lock exact item IDs in the filters.
- Light, Balanced, Deep and Custom separate exploration budget from final iterations. Cancelling keeps up to five preliminary samples for inspection. Equipping always takes an explicit action.
- Results report the budget and duplicate proposals. An independent check measures DPS uncertainty without claiming the global optimum. Phase, profession and enhancement limits remain in force.

## v0.1.55 Beta

- Gear, Batch and BiS Finder share one saved equipment phase. New profiles start in Phase 2. Choose All phases to compare across tiers. Future pools are provisional.
- Phase 2.5 projects ToC 10/25 normal drops into Ruins of Karazhan. Heroic drops remain outside that pool. Phase 2 retains T7 Epic +1 and one Stormjewel.
- Batch keeps imported copies and skips candidates outside the selected phase. Results identify the search phase and warn about incomplete legendary effects.

## v0.1.54 Beta

- Batch and BiS Finder now compare items, sockets and enchants separately, with set, meta and stat changes. Counts distinguish upgrades already fitted on available copies from new applications. Loose supplies and prices are not included.
- Significant gains, losses and inconclusive differences are labelled explicitly. Batch accounts for multiple comparisons. Check the size of the difference against the changes required before spending gold.
- Validate one alternative against the original setup with fresh paired seeds, progress and cancellation. The search order and your active character remain unchanged. Spanish Batch labels and compact results.

## v0.1.53 Beta

- Batch Adaptive now explores combinations around multiple simulated contenders, mixes their slot groups and reserves room for random exploration. It also targets set transitions, opposing rating changes, weapons, trinkets and procs. Light, Balanced, Deep and Custom budgets control screening and refinement. Quick and Exhaustive remain separate.
- Optional socket optimization reuses compact states and keeps the original copies as alternatives. New gems and enchants respect the active server tier. Each simulation stage now uses a disjoint seed range.
- Results compare the best alternative against equipped gear with DPS, percentages, changes by slot, computed stats, set bonuses, uncertainty and timings. Sampled searches can miss the global optimum. BiS Finder and combat mechanics are unchanged.

## v0.1.52 Beta

- Batch counts equipment rows before gem validation. It now yields during preparation, streams bounded requests to WebAssembly, supports cancellation and labels sampled results. Quick and Adaptive screen large inventories and retest finalists on a fresh seed. Exhaustive checks every legal equipment combination or reports why it cannot finish. Optional EP-based enhancements supplement the original copies.
- Imported bags retain exact sockets, enchants and quantities separately from catalog suggestions. Profession tools are skipped. The exporter format stays at 2.1.0.
- Thanks to @perseo894-sudo for [#3](https://github.com/TvDeivi/FrostmourneSims/issues/3) and [#4](https://github.com/TvDeivi/FrostmourneSims/issues/4). T8 searches offer documented T7 Epic +1 upgrades, not +2 through +5. Unknown unlocks cannot bypass that ceiling. One Stormjewel per T8 set is a conservative group rule pending independent Live confirmation. Ordinary epic gems do not share that limit.
- BiS Finder now has Spanish and English controls, readable specialization names, advanced diagnostics and whole-loadout socket checks. Quality alone does not determine gem selection.

## v0.1.51 Beta

- Batch is now a standard tab alongside Gear and BiS Finder. Setup groups equipped pieces and candidates by slot with exact IDs, sockets, enchants, item levels and local tooltips. Search by name, ID, set or item level, or import favorites and FrostmourneExporter 2.1.0 bags.
- Equipped gear is the unchanged control. Batch compares distinct legal combinations with active talents, glyphs, buffs and rotation. A physical copy cannot fill two slots. Different socket layouts, enchants and upgrade IDs stay distinct. Optional EP-based gem and enchant trials supplement the unmodified combinations.
- Results show the control and the highest scoring comparisons with paired differences. Equip loads the exact set and returns displaced pieces to the working selection. The saved bag snapshot stays separate. If the selection exceeds browser limits, Batch stops before ranking instead of screening candidates.

## v0.1.50 Beta

- FrostmourneExporter 2.1.0 adds two independent /fme buttons. Exportar equipo keeps the existing character code and Import > Addon workflow. Exportar mochilas captures only wearable gear from the backpack and four carried bags. No bank scan.
- Import > Importar mochilas saves a separate inventory for this browser and specialization. Inspect items by slot, view tooltips and remove individual copies. Reimport to replace the saved list. IDs, upgrade stages, enchants and gem positions stay attached to each copy.
- Use saved bags in Batch explicitly loads compatible copies. Unresolved IDs stay visible in the inventory and are never substituted. Inventory import leaves active gear, talents, glyphs, buffs, rotation and simulation settings intact.

## v0.1.49 Beta

- Fixed a simulation crash when Warriors or Rogues equip Black Bow of the Betrayer #32336. Its stats remain equipped. The mana return now checks for a mana bar and a landed ranged hit.
- BiS Finder can now test a socket and its enchant together during refinement. Secondary sockets, belt buckles and active blacksmith sockets participate. A seeded draw spreads the same simulation budget over eligible slots.
- Repeated neighbors no longer consume independent trials. Equipped unique ring or trinket conflicts are excluded from the candidate pool. The original gear is retained for comparison.

## v0.1.48 Beta

- Restored 14 to 50 armor penetration rating on 16 exact weapons, including Hailstorm #440491. The engine now uses the permanent rating from the Live spell record. Weapons already carrying the rating retain their stats.
- Added Illusion #42988 as an explicit APL use. Its six-second shield absorbs up to 1,500 damage. Removal restores 1,500 mana to mana users. Five-minute cooldown.
- Berserker #442989 now stacks melee and spell critical rating in Estimated. The client lists a 50% chance, 35 per stack, up to three stacks, and 12 seconds. Eligible events follow the base card and remain unverified. Strict skips the proc.

## v0.1.47 Beta

- Enabled the last 30 captured Epic ranks (+1 through +5) across six families, including Crusader Strike and Healing Wave. All 420 captured upgrade records now have exact IDs in the simulator. The original unlock phase is still unknown for some ranks.
- Forethought Talisman uses the captured healing values. Estimated mode inherits a critical-heal requirement and a 45-second internal cooldown. Strict mode skips that proc. Living Ice Crystals can be activated manually on a friendly target.
- BiS Finder checks the initial loadout and changes against the same gem constraints, considers a required off-hand before selecting a weapon and samples set thresholds across distinct available slots.

## v0.1.46 Beta

- BiS Finder is available as an experimental tab on every standalone DPS simulator. It searches complete loadouts with the selected character, talents, glyphs, professions and combat settings in local WebAssembly.
- Filter by phase and exact IDs, include optional upgrades with unknown unlocks, compare gems and enchants, and pause or cancel without changing gear. Repeating an interrupted search with identical inputs in the same tab reuses completed batches.
- Search, validation and the final equipped-gear comparison use separate samples. Results show the best loadout sampled, uncertainty, alternatives, item warnings and exact-ID JSON export. A search does not certify a mathematical optimum.

## v0.1.45 Beta

- Corrected the Live base damage granted by Sigil of Awareness for Death Strike, Scourge Strike and Obliterate. Its five Epic stages now use their individual client values, also shown in local item tooltips.
- Aspect of the Viper now restores mana from landed Volley ticks in Frostmourne. Multi-Shot and Volley award one return per simultaneous group of hits. The server's exact proc cooldown remains unverified. Classic retains its existing behavior.

## v0.1.44 Beta

- Added the Frostmourne Holy Priest rework, including Unbroken Faith, automatic Lightwell and its glyph, and Divine Hymn with the updated Test of Faith cooldown.
- Updated healing coefficients, mana costs, Serendipity, Holy Concentration and Spirit scaling. The talent tree keeps existing talent allocations and addon imports compatible. Classic rules are unchanged.

## v0.1.43 Beta

- Updated the homepage and simulator links to use FrostmourneSims on GitHub and its issue tracker, including crash reports.
- Removed the Discord link and added the official PayPal monogram and “Support the project”. Project links have English tooltips and open securely in a new tab.
- Kept the original WoWSims credits, MIT license and clearly labeled Classic desktop downloads.

## v0.1.42 Beta

- Added 370 exact-ID Epic raid upgrades across stages +1 through +5 with Live client data. Checked 20 existing records and corroborated nine previously estimated records.
- Updated the engine with 80 item-specific trinket and relic profiles, including Illustration of the Dragon Soul, Dying Curse, Grim Toll and Mark of Norgannon. Estimated proc rules are identified separately.
- Thirty captured upgrades remain disabled pending effect validation. Ascended II and III are outside this update.

## v0.1.41 Beta

- Raid upgrade families now follow the Live client’s item-ID and stage table.
- Both gear selectors show known upgrades whose data is pending as disabled options. These upgrades cannot be equipped or simulated.
- Added regression coverage for exact `/fme` IDs. When an upgrade’s item data is missing, the importer reports its ID and preserves the existing gear.

## v0.1.40 Beta

- Restored 18 trinket effects using exact Frostmourne item and spell links, including Brewfest Epic variants. Estimated triggers and cooldowns retain their evidence labels.
- Restored verified permanent attack power, ranged attack power or spell power on 77 weapon records, without changing their IDs.
- Damage procs that use the shared damage handler now hit the target that triggered them. Added directed tests and an item-level audit of legendary, weapon and trinket effects.

## v0.1.39 Beta

- Thunderfury applies the client-documented attack slow to its primary target. It shares the existing non-stacking slow category.
- Changing the ranged weapon recalculates both raw and normalized Hunter ammo damage. Thori’dal uses its own ammo rule only while equipped.
- Dwarf gun and Troll bow specialization update ranged critical strike when swapping weapons. New iterations restore the original weapon and bonus.

## v0.1.38 Beta

- Thunderfury applies each bounce debuff to the target it hits. Thunderfury and Shadowmourne only generate new procs while equipped, including when equipped from the alternate weapon set.
- Ashtongue Talisman of Lethality now uses the combo points actually spent by the finisher.
- The gear picker and equipment diagnostics flag missing, partial and unconfirmed effects. The audit adds functional coverage for legendary weapons, special-effect weapons and trinkets.

## v0.1.37 Beta

- Restored missing effects on 21 exact Epic and Ascended trinket IDs across 14 families. Each variant keeps its own item and spell links, and inherited proc rules remain estimated.
- Custom auras use names and icon identifiers from the local client data. The gear picker shows Epic and Ascended ranks and keeps items with unconfirmed phases visible under the phase filter.
- Thanks to UltimateScrumMaster for documenting the missing trinket effects and related interface bugs in issue #2.

## v0.1.36 Beta

- Nibelung now reacts to the exact staff in the active weapon set, preserves already summoned guardians, and can summon guardians for Smite priests. Normal and Heroic Smite use separate spell IDs.
- Armata's extra strike no longer consumes a roll for the effect that generated it.
- Added an item-by-item weapon and trinket audit and directed checks for Nibelung, Armata, Shadowmourne and Val’anyr. Inherited trigger and cooldown parameters remain estimated.

## v0.1.35 Beta

- Black Magic expiration now retimes an in-progress auto-attack at the buff deadline.
- Added regressions for Black Magic with two enchanted weapons and for independent expiration of an activated trinket, a stacking trinket, and an enchant proc.

## v0.1.34 Beta

- Simulate, Batch, and stat weights enforce known profession requirements for equipped items, enchants, and gems, including alternate weapons. The Live cache supplied requirements for 48 exact item IDs.
- Batch accounts for the number of tested candidates before highlighting a difference. Fast Mode remains preliminary.
- The default Feral Tank setup now selects Blacksmithing for its extra wrist socket.
- Imports wait for saved settings to finish loading, so an import made as the page opens is preserved.

## v0.1.33 Beta

- 80 Upgrades and Wowhead Gear Planner imports load the supplemental local catalog before validating equipment.
- 80 Upgrades imports preserve empty sockets. Wowhead imports preserve exact slots, including the second trinket slot.
- Uploading a settings file replaces text already entered in the import dialog. Import errors appear in that dialog's normal error flow.

## v0.1.32 Beta

- Batch and enchant comparisons show paired 90% intervals against equipped gear. Small differences are marked inconclusive when the interval includes zero, and Fast Mode results are marked as screening.
- Published pages version their worker and WebAssembly requests to avoid mixing the new interface with a cached engine.
- Blood Draining stops gaining stacks when the last enchanted weapon is removed. Existing Blood Reserve stacks and the internal cooldown follow their original timers.

## v0.1.31 Beta

- Batch and stat weights reuse one read-only equipment catalog per request, reducing preparation and allocations.
- Equipped items, gems, enchants, and temporary effects keep their own simulation state. Exact item IDs and fixed-seed results are preserved.

## v0.1.30 Beta

- Batch and stat weights generate only the metrics their comparisons use. Simulation progress reads running DPS and HPS directly.
- Detailed Simulate results remain available. Batch and Simulate produce identical summary metrics and per-iteration samples for the same equipment and seed.

## v0.1.29 Beta

- Nibelung's Val'kyr pool is created only when the normal or heroic staff is equipped. Both versions retain their existing spells and effect parameters.
- Added a regression covering weapon set swaps while Mjolnir Runestone and Berserking are active.

## v0.1.28 Beta

- Fists of Fury and Twin Blades of Azzinoth turn their set effects on and off as weapons change. Azzinoth keeps its running internal cooldown.
- Active Berserking buffs recalculate their armor penalty after a weapon swap. Their attack power and separate expiration times are preserved.
- Batch uses a stable candidate order and honors the configured Go parallelism. Warrior auto-attacks can run without an APL.

## v0.1.27 Beta

- Sunfire and Soulfrost grant their school-specific spell power only while the enchanted weapons are equipped.
- Hand-aware weapon enchants use one handler for both hands. Berserking keeps its separate per-hand buffs.

## v0.1.26 Beta

- Saving and reloading settings preserves Strength as an EP reference.
- Weapon swaps re-evaluate meta gems, including their socket bonus, passive stats, critical multipliers and existing proc eligibility. Each iteration starts with the original equipment and stats.
- Weapon damage enchants apply to the currently equipped weapon. Batch deduplicates empty trailing gem sockets while preserving occupied positions.

## v0.1.25 Beta

- Batch evaluates meta gem activation for each equipment set and checks known sockets, unique gems, Jewelcrafting and profession-exclusive enchants.
- Batch retains equipment changes while it prepares combinations and creates full requests only for simulations in flight. All runs in one Batch operation use the same seed.

## v0.1.24 Beta

- Batch checks melee weapon proficiencies and the talents of each compared build. Titan's Grip permits eligible weapons in the off hand, and Enhancement requires Dual Wield to use a weapon there.
- Simulations keep exact off-hand, ring and trinket slots when the corresponding first slot is empty.
- Bag import preserves socket positions, resolves enchant aliases to their effect IDs and reports entries with missing or incompatible data.

## v0.1.23 Beta

- Batch requires two inventory entries to compare a weapon in both hands and respects unique-equipped weapon families in Frostmourne.

## v0.1.22 Beta

- EP intervals use the selected reference weight as their scale. The reference itself is exactly 1 EP.
- Stat weights show uncertainty across paired simulations. Crossing a stat cap with the same response across seeds does not artificially widen the interval.
- Batch stops generating equipment combinations when cancelled. Requests above the existing combination limit return an error.

## v0.1.21 Beta

- Doomhammer can trigger after equipping it through a weapon swap. Flame Shock ticks can no longer trigger it while another weapon is equipped.
- Maelstrom Weapon uses the equipped weapons’ speeds after a swap, including with the Worldbreaker four-piece bonus.

## v0.1.20 Beta

- Stormstrike resolves two weapon-hit proc checks when both weapons connect. Its initial hit check no longer generates an extra proc attempt.
- Corruption ignores critical strike when estimating ticks or refreshes without Pandemic. Channels can run without an APL.
- Algalon phases the tank on the fifth Phase Punch even when a reserve tank is absent from the simulation.
- Added fixed-seed runic power, Corruption, Drain Soul, Shadow Word: Pain and Maelstrom Weapon regression checks.

## v0.1.19 Beta

- Glyph of Smite grants its bonus only against the target affected by Holy Fire.
- Added regression coverage for Holy Fire across multiple targets and for the Protection Paladin Tier 8 block-value bonus.

## v0.1.18 Beta

- Simulate, Batch and EP can stop active simulations. A new run can start without reloading the page.
- Brain Freeze lasts 15 seconds and is consumed by the empowered cast. A projectile already in flight cannot spend it.
- Added Tier 8 regression cases for Terrorblade energy and Rupture, and Worldbreaker damage bonuses with Flametongue.

## v0.1.17 Beta

- Shadow Priest’s Twisted Faith and Glyph of Mind Flay check the actual target’s Shadow Word: Pain. The bonus no longer stacks across multiple targets. Mind Blast only triggers Replenishment on a successful hit against a target with your Vampiric Touch.
- Runs with an automatic seed retain that seed across iterations. Explicit seeds continue to reproduce the same results.
- Added Hodir regression coverage for Starlight, Storm Power and Singed in both raid sizes.

## v0.1.16 Beta

- Simulation, Batch and EP keep a worker busy until its job ends and release progress callbacks when it finishes.
- A failed WebAssembly load now reports an error. The next request can start a fresh worker without reloading the page.
- Added three-mode regression coverage for the Retribution Paladin Tier 8 set bonuses.

## v0.1.15 Beta

- Refreshing Living Bomb no longer triggers an early explosion.
- Sweeping Strikes lasts 30 seconds. Copied hits apply the secondary target’s armor once and no longer create misplaced cast counts.
- Added a Survival Hunter regression for Lock and Load’s two free shots and shared cooldown.

## v0.1.14 Beta

- Equipment and Batch share the Live availability rules. A variant confirmed unavailable in Live can be excluded from selection while imported gear and saved sets retain the exact ID.
- A family with no equipped or remembered preference favors a variant observed on Frostmourne. Both Meteorite Whetstone IDs are present in the Live client and remain selectable.

## v0.1.13 Beta

- The equipment picker remembers the last variant used in each item family for the current character and configuration. Filtered preferences require an explicit choice before equipping a different variant.
- Saved and imported configurations keep exact item IDs, including items loaded from the supplemental catalogue.
- Thanks to UltimateScrumMaster for identifying the issue and proposing the fix. [Issue #1](https://github.com/TvDeivi/FrostmourneSims/issues/1)

## v0.1.12 Beta

- Weapon swaps correctly remove and restore off-hand items when either equipment set leaves that slot empty. Stat deltas use the same set of affected slots as the swap.
- Flametongue cannot imbue an empty slot, shield, or held off-hand item. Its glyph grants spell crit for weapons that are actually imbued.

## v0.1.11 Beta

- Warlock cast times use the equipped weapon's haste when an alternate weapon is configured.
- Black Magic can trigger only while the enchanted weapon is equipped.
- Hodir's estimated campfire and Storm Cloud schedules retain fractional seconds.
- Added functional checks for the Deathbringer and Darkruned set thresholds and for glyph interactions.

## v0.1.10 Beta

- Fixed-seed simulations return combat actions and resource breakdowns in a stable order.
- Weapon swaps use socket bonuses and equipment stat multipliers and distinguish copies of the same item with different gems or enchants.
- The two Armata Strigoi IDs share a single proc. The estimated effect follows the equipped weapon when swapping.
- Expanded regression coverage for Illustration of the Dragon Soul and for agreement between Simulate, Batch and EP in all three modes.

## v0.1.9 Beta

- EP reports errors from baseline and stat-variation simulations instead of returning empty weights or interrupting the simulation worker.
- Imported profiles with shortened bonus-stat arrays produce the same weights as equivalent zero-padded profiles.

## v0.1.8 Beta

- Health-based encounters end when the damage threshold is reached. DPS and other per-second metrics use the actual fight duration, and rotation conditions retain fractional seconds.
- Simulate, Batch and EP report missing or invalid target health. EP can be retried after correcting the encounter.

## v0.1.7 Beta

- Fan of Knives casts Tricks of the Trade when the rogue has a valid raid recipient. An absent, invalid or self target leaves energy and the global cooldown available.
- APL castability checks preserve the actual spell cost and mana-wait state.
- A strict sequence that cannot complete yields to the next priority until simulation time advances.

## v0.1.6 Beta

- Fan of Knives can use Cold Blood without Felstriker equipped and waits while the Felstriker proc is active.
- Blood tank queues Rune Strike without reserving runic power for an unlearned Dancing Rune Weapon. Runeforge and sigil effects register before the first simulation.
- Elemental's advanced rotation uses the shared Illustration of the Dragon Soul aura for both item IDs and requires an available Fire Elemental before starting the snapshot sequence.
- APL duration arithmetic keeps unavailable cooldowns from wrapping into negative time.

## v0.1.5 Beta

- Adds a 10-player General Vezax preset with reference Wrath stats. Encounter timing, vapor handling and live tuning still need verification.
- Shadow Crash applies its discount after spell-specific mana cost modifiers. Arcane Blast stacks no longer distort the discount or leave an incorrect cost after exiting the pool.
- The advanced encounter picker distinguishes AIs that share an NPC ID. Editing a target leaves the original presets available for reuse.

## v0.1.4 Beta

- Firestarter uses the correct chance per landed hit for each rank. Fire AoE keeps its instant Flamestrike priority when the proc is active.
- Elemental Shaman rotations summon an enabled Fire Elemental even without a trinket snapshot. Snapshot actions keep priority during the opening window.
- APL aura conditions now follow the current target when only some enemies have the aura. Missing auras still produce a diagnostic when no target has them.
- Character imports close cleanly even if submitted during the dialog’s opening animation.

## v0.1.3 Beta

- Batch keeps same-ID gear configurations with different gems or enchants, uses comparable iteration counts for the equipped control, and handles sparse raid slots.
- Boss APL conditions follow the current target. The Frost Death Knight rotation with Unholy subspec checks both Frost runes before its Unbreakable Armor sequence. Automatic Unholy rotations respect whether Scourge Strike was learned.
- Restores General Vezax to the encounter picker and adds 10-player Hodir and Algalon. Their spell ranks are distinct, with parts of encounter timing and positioning estimated.
- Adds Restoration Druid Wild Growth and a raid-healing APL. Shadow Priest T8 set bonuses have functional tests in all rules modes.
- FrostmourneExporter 2.0.3 flags an unresolved racial kit. The simulator preserves unknown glyphs and displays import notices after the dialog closes.
- Still needs an in-game check of this addon version and server combat data for unconfirmed effects and encounters.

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
