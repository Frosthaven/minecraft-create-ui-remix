# mod/: haven-create-ui-ux (`haven_create_ui_ux`)

Fixes for Dark Mode Everywhere (DME, `darkmodeeverywhere-neoforge-1.21.1-1.4.0`, MIT, by Buuz135) in
Create Ultimate Selection 2 (NeoForge 21.1.243, Create 6.0.10). Client only. Part of the
minecraft-create-ui-remix monorepo (see the root CLAUDE.md for layout, install and release).

How DME decides: it walks the stack for the first frame that is not GameRenderer, RenderSystem,
GuiGraphics or a `setShader` call, and skips the dark shader when that `class:method` contains an
entry of `METHOD_SHADER_BLACKLIST`. Its default list has `com.simibubi.create.foundation.gui.AllGuiTextures`,
so every Create panel stays light, and one screen cannot be told from another by caller.

The mod injects into `AllGuiTextures.render(GuiGraphics, int, int)` and, for Create's
`player_inventory.png`, `frogport_and_mailbox.png` and `clipboard.png`, draws through `DarkBlit` instead. The caller
is then `DarkBlit:blit`, which is not blacklisted, so these get the dark shader and follow DME's
toggle and shader choice. To darken more Create textures, add their paths to `DARK` in
`AllGuiTexturesMixin`. A baked dark texture would not follow the toggle: do not use one.

DME's font rule turns text light only when red, green and blue are all under 65.
`PackagePortScreenMixin` moves the frogport/mailbox title color from #3D3C48 to #3D3C40 so the
rule catches it; check other dark-panel text against the same rule.
Plain fills (no texture, no text) are not darkened: `ClipboardScreenMixin` draws the clipboard's
black mid-line cursor white while DME is on (`DarkMode.on()`, DME's `SELECTED_SHADER_VALUE`).

Build: `./install.sh` at the repo root. Gradle runs on JDK 17 locally (system default is 27, too new; CI uses 21);
the toolchain gets JDK 21.

## DME settings carried by the mod (`HavenCreateUiUx`)

No player config edits needed; the instance config stays at DME's defaults.
- IMC `dme-shaderblacklist` -> `StockKeeperRequestScreen:drawItemCount`: the Stock Keeper's item
  counts blit directly, so DME inverted them on Create's light panel.
- Stock Keeper text colours (`StockKeeperRequestScreenMixin`): #4A2D31 is scaled under DME's 65 threshold in `init`
  only (the search box). In `renderBg` Create draws the empty-list message and the category names twice, a #4A2D31
  shadow copy one pixel down-right under light text; scaled there too (up to 1.4.2), DME turned the shadow light and the
  text showed doubled.
- DME's inventory button (60x20 "Dark Mode", default X 32) overlapped the bottom-left icon
  buttons; the mod raises it 32 px (above the 28 px icons) on container screens, only while it is at the default X and Y.
- Title screen: no dark mode (the pack's FancyMenu layout). `DarkModeClientProxyMixin`
  (`haven_create_ui_ux.dme.mixins.json`, optional) answers DME's `isElementNameBlacklisted`
  with true while `TitleScreen` is open; the mod removes DME's title button there.
- DME's button kept focus after a click, and a focused widget stops Create's "hold W to ponder";
  the mod clears that focus on mouse release.
- Main HUD with a Create HUD pack: while a selected pack id contains "create-hud" (`file/haven-create-hud`),
  `HudLayers` flags NeoForge's hotbar, health, armor, food, air, experience bar/level, action bar
  layers and Create's `remaining_air`; `DarkModeClientProxyMixin` skips DME while one draws.
  ImmediatelyFast `hud_batching` (on in this pack) draws the whole HUD later in
  `BatchingBuffers.endHudBatching`, where DME sees ImmediatelyFast as the caller (so DME's own
  `net.minecraft.client.gui.Gui` blacklist never matched either). `BatchingBuffersMixin`
  (`haven_create_ui_ux.immediatelyfast.mixins.json`, optional) flags that flush and
  `tryForceDrawHudBuffers` (AppleSkin and minimap compat flush mid-HUD); DME callers starting with
  `BatchingRenderLayers` (ImmediatelyFast's HUD render types, seen with `METHOD_SHADER_DUMP` in
  debug.log as "Considering ...") are skipped too. With the pack on, DME skips the whole batched HUD.
- Also with the pack on: Sophisticated Backpacks screens and the inventory (`PackScreens`), by DME
  caller: `net.p3pp3rf1y.sophisticated*` (backpack screens only) and vanilla
  `gui.screens.inventory.*` / `gui.components.*`; JEI and other side panels stay dark.
  Mods whose asset namespace the pack contains (trash slot, Curios, Cosmetic Armor) are skipped too,
  on those screens and on their own screens: the caller class is mapped to its mod jar's ids.
  The same rule skips their HUD parts (Ars Nouveau mana bar, Iron's Spellbooks bars) while a
  GUI layer draws or no screen is open.
- Dark mode split (`SplitBlit`, `GuiGraphicsSplitMixin`, `GuiGraphicsInvoker`): the skipped screens still follow DME in
  their plain greys (panel body, slot wells, steel push buttons). The pack ships those greys as `<texture>_grey.png`
  (same size, neutral, lightened for DME to darken back; made by the pages' `greyLayer`, see the root CLAUDE.md) and
  GUI sprites as `<sprite>_grey` (the recipe book button). After every `GuiGraphics.innerBlit` of a texture, and every
  `blitSprite(sprite, x, y, z, w, h)`, that has one, `SplitBlit` draws the layer at the same place; DME's caller is then
  `SplitBlit:draw` / `drawSprite`, which is not skipped, so the layer gets DME's shader. DME off: light grey
  (vanilla-like); perfect dark: about the art's greys. No DME installed: no layer. Layers are looked up once per texture
  or sprite (cleared on resource reload) and logged once (`[dark split]`); a failing layer logs once and is dropped.
- Sophisticated upgrade tabs: Sophisticated Core draws the storage grid and tab slots from one
  texture (`slots_background.png`). `TabSlots` (`haven_create_ui_ux.sophisticated.mixins.json`,
  optional) draws tab slots from `sophisticatedcore:textures/gui/upgrade_slots_background.png`
  when a pack has it; the storage grid is told apart by caller (`StorageScreenBase`,
  `SettingsScreen`).
- Pack textures: keep alpha binary (0 or 255). Many GUI blits run without blending, so a
  half-transparent pixel shows at full color (the bright clumps on the backpack window corners).

## Built-in pack and pack defaults

- `BuiltInPack`: registers `resourcepacks/haven_create_hud` in the jar (copied from `../resourcepacks/haven-create-hud` by
  processResources) on `AddPackFindersEvent` as a required client pack fixed at the top, id
  `mod/haven_create_ui_ux:resourcepacks/haven_create_hud`. Log prefix `[built-in pack]`.
- Pack defaults: moved to haven-compat 0.5.0 (`defaults/`), a required mod; this mod no longer reads
  `config/haven-pack-defaults.json` (1.4.0).

## Compact action bar (`hud/`)

The HUD designed on the redesign page `hud-compact.html`, drawn by the mod while the pack's textures
(`createhud:textures/gui/compact/{parts,orbs,vanilla,plate_*}.png`, exported by `hud-compact-export.js` and
`hud-vanilla-export.js`) are present and the player is
not a spectator.
- Paint order: ImmediatelyFast batches HUD blits and fills per render layer (one per texture, one for fills) and draws
  the batches out of call order, which put the dash dial's chevrons (orbs atlas) under its housing (parts). Every
  draw names its kind (`HudDraw.use`); a change of kind draws the batch first (`drawBatched`: `g.flush()` and IF's
  `BatchingBuffers.tryForceDrawHudBuffers` while it batches). Immediate meshes (`sector`, `HudJoint`) flush first.
  Every flush and immediate mesh is followed by `HudDraw.restoreBlend` (default function, then enable LAST): drawing a
  batched render type ends with its clearRenderState (blending off), and ImmediatelyFast records the blend state with
  each blit, so without it everything after a flush drew opaque (solid white glass highlight, black empty glass, digit
  cells as blocks, the selection frame's margin as a second border, the glow lighting the rim). `checkBlend` logs once
  if blending is off where a draw group starts.
- `HudJoint`: the plate joints (see the root CLAUDE.md), one immediate mesh per pass; the profile is cached per (mode,
  side scale) and logged once. `CompactAtlas.checkPieces` logs any atlas piece that is blank or outside its texture.
- `AirGear`: breathing gear on the ring (see the GearStatus note below). Side bars size: the config times
  `HudFrame.WING_BASE` (0.85).
- `CompactHud`: the layer `haven_create_ui_ux:compact_hud` (above vanilla's HOTBAR). Hides what it replaces in
  `RenderGuiLayerEvent.Pre`: vanilla hotbar, health, armor, food, vehicle health, air, XP bar and level, jump meter;
  `irons_spellbooks:mana_overlay`, `ars_nouveau:mana_hud`, `create:remaining_air`, AppleSkin's four layers. Draws at 1/8
  GUI px (pose scale) so the 8x textures land texel for texel; positions are the page's layout (x from the screen
  centre, the bar's bottom at 50) times 8. Items at vanilla's exact spots (bottom - 19, centre - 88 + 20 i), so mods that
  mark hotbar slots line up. Sets `gui.leftHeight/rightHeight` to 33 for later layers. Key "Show HUD numbers (hold)",
  Left Alt by default (Controls); numbers also show while a screen is open (`HudFrame.nums`). No dark mode on it
  (`HudLayers.MAIN`).
- Hotbar numbers (`UiConfig.HOTBAR_NUMBERS`, HOLD | ALWAYS, default HOLD; `HudFrame.slotNums` = `nums` or ALWAYS):
  `CompactHud.hotbarItems` (both modes and `VanillaHud`) ends with `slotNumbers`: the `digits` WHITE row at 1.2x
  (`SLOT_NUM_K` 0.75 font px), glyphs 0.75 px in from each item's top left (the outline's corner on it), z 300 (over item
  counts at 200 and the attack veil at 250). The page's `ccSlotNumbers` / `CC_SLOT_NUM`.
- In game the whole bar (items included) is drawn at the config's size (`UiConfig.HUD_SCALE`, 1.0) around the screen's
  bottom centre.
- Classes: `CompactHud` (registration, the plate, hotbar, XP pipe and level, dash dial, floating plates,
  items), `HudFrame` (one frame's state, the wing ends), `OrbHud` (orb mode), `BarHud` (bar mode), `VanillaHud` (Almost
  Vanilla: no plate; see below), `HudDraw` (blits,
  circle and pill clipped fills, textured sectors that reveal a ring by angle, the digit sets), `Smooth` (breath and the
  backtank eased between the game's steps).
- Glows are drawn on black in the atlas and added with a screen blend (`ONE, ONE_MINUS_SRC_COLOR`); ImmediatelyFast's
  HUD batching keeps the blend state (`RenderSystemState`).
- Exhaustion: `FoodData.getExhaustionLevel()` (NeoForge): bars a slim solid strip under food (fills, `BarHud`
  EXH_*); orbs the crescent glow on the food half.
- `CompactAtlas`: the textures' layout; KEEP IN STEP with `hud-compact-export.js`. `checkLayout` logs any overlap between
  parts-atlas pieces once (a cell reaching into a neighbour draws a stray bit of it: the wing casing once sat inside the
  selection cell and showed under the selected item).
- `MipTexture`: the bar's textures load with 3 mip levels (alpha-weighted, transparent texels bled with their
  neighbours' colour) and linear filtering. With vanilla's nearest sampling, 8x textures drawn at 1/8 skip texels at GUI
  scale 2 to 4, so thin bright lines (rims, rivets, plate edges) showed as white specks. Logged once per texture.
- `OrbHud`: the orbs at `S` (2) x around their centres (pose scale), their numbers and the tank time too. `BarHud`: the
  meter blocks at `S` (2) x around (±ANCHOR, BY). `HudFrame.Ends`: the page's ccEnds (dial sizes, item centring).
- Side bars size (`UiConfig.SIDE_SCALE`): `HudDraw.side` scales each wing's parts around (±WING_ANCHOR, the bottom);
  the plate is drawn in three crops (centre, each wing); the offhand item follows; the effects rail moves with it.
- Exhaustion: `HudFrame.exhaustShown` eases (Smooth, 400 ms for the reset jump); orbs reveal the screen-blended
  `exhaust` cell by angle, bars draw the strip's width.
- Attack cooldown: on the selected socket whenever the attack indicator is not OFF, vanilla's attack strength (the
  ticker, via `LivingEntityAccessor`, plus the partial tick) over a delay from the held item's own attack speed
  modifiers: on an item change the client's ATTACK_SPEED keeps the old item's until the server's attribute packet,
  so `getAttackStrengthScale` refilled twice. The indicator mode is logged on change.
- `HudStats`: Iron's mana (`ClientMagicData.getPlayerMana`, attribute `irons_spellbooks:max_mana`), Ars mana
  (`CapabilityRegistry.getMana`), the dodge roll (`RollAttachment.fromPlayer`: rollCount, getCooldown), Create's backtank
  (under water / in lava: persistent `VisualBacktankAir`; out of the water while the tanks' `BacktankUtil.getAir` total
  falls, a Create Jetpack in flight, and 3 s after: that total; capacity `maxAir` over `getAllWithAir`), by reflection: a
  missing mod hides its row.
- `VanillaHud` (meter display Almost Vanilla, `UiConfig.MeterDisplay.ALMOST_VANILLA`; Bars is the default; the page's
  hud-vanilla*.js, layout in the root CLAUDE.md): reuses `CompactHud.hotbar`, `offhandSocket`, `hotbarItems`, `take`,
  `dialAt` (the dial at 9 / 7.75 x, filling the offhand's 18 x 18 box) and `instruments` (with a top); draws the gauge,
  rows and icons from `compact/vanilla` (`CompactAtlas` VAN_*). Faded icons (glows, previews, the rows dimmed to 40 %
  under numbers) draw one at a time with `RenderSystem.setShaderColor` alpha, the batch flushed before and after. Sets
  `gui.leftHeight/rightHeight` to the stack's height.
- `RollHudMixin` (`haven_create_ui_ux.bosses.mixins.json`, optional): cancels Block Factory's Bosses' own roll icon
  (`ClientEvents.renderGUI`, a RenderGuiEvent.Pre we cannot hide as a layer) while the bar is active.
- `Followers`: Haven Link's web map followers from its chat lines; reset on logout.
- `HudLog`: logging in latest.log, all lines prefixed `[compact HUD]`, never per frame: once per event or when a value
  changes (activation and why, each hidden layer, mods found and their values, extensions, mode, vehicle, followers,
  the roll mixin), errors with stack traces once per kind; a failing frame is skipped, not crashed.
- Every preview feature is in game: `HudExtras` reads each mod the way its own HUD does (Iron's cast, MekaSuit energy,
  Immersive Aircraft health and engine, Create train speed / toolbox slots / schematic slot, Artifacts Helium Flamingo
  and cooldowns, Immersive Armors steampunk chestplate, AppleSkin food and health previews, vanilla attack indicator),
  through `Reflect` (cached, absent mod = hidden, logged once). `HudEffects`: buffs and debuffs (replaces EFFECTS) where
  `UiConfig.EFFECTS_ANCHOR` puts them: `corner` (TOP_LEFT, the default: buffs row then debuffs row from (2, 2) GUI px at
  2x, the bar's size undone so it follows the screen, wrapping at half the screen; called by `CompactHud.draw` after
  either mode) or `draw` (ACTION_BAR: the rail above the left wing, inside the modes' K pose); hover tooltip while a
  screen is open; worn gear as cyan sockets in the buffs line (`GearStatus.Gear`: fraction, name,
  the mod's amount text, the worn item rendered as the icon; percent, no sign, in the `CYAN` digit row; effect times in
  `BUFF` / `DEBUFF`). `GearStatus` reads (bytecode of the pack's jars): MekaSuit energy (`HudExtras.mekaSuit`); Ad Astra Jet Suit energy `getEnergy(stack, ModifyOnlyContext)` (full set; no separate fuel); a Create
  Jetpack in flight (`HudStats.jetpackFlight`: the tanks' air falling out of water, and 3 s after; the first tank as
  the icon); the Helium Flamingo's charge (its item as the icon) and an aircraft's hull (the vehicle's pick item), from
  `HudExtras.flamingo` / `aircraftHealth`. The ring and bar row 1 are breathing only (`HudStats.backtank`: under water
  or in lava, plus AirGear's sources).
- Attack cooldown: `CompactHud.attackVeil`, after the items (z 250), a cool grey veil over the selected item hanging
  from the slot's top, shrinking as the swing recharges, a light and an amber line at its bottom.
  `AirGear` puts breathing gear on the ring (the frame's `tank`, seconds {left, capacity}), shown while in use (under
  water, without breathable air, or its amount fell in the last 3 s), the one falling now first, else Create backtank >
  Creating Space > Mekanism scuba > Ad Astra (logged as "breathing ring: ..."): Create (`HudStats.backtank`); Creating
  Space `OxygenBacktankItem` chest, `OxygenBacktankUtil.getOxygen` / `maxOxygen(ItemStack)`, 1 O2 a second
  (CSEventHandler every 20 ticks); Mekanism `ItemScubaTank` chest with `CommonPlayerTickHandler.isScubaMaskOn`, tank 0,
  1 mB a tick under water; Ad Astra space suit full set, `getOxygenAmount` over `FluidAmounts.toPlatformAmount(tankSize)`,
  1 mB per 12 ticks without air (`OxygenApi.API.hasOxygen`) and per 12 with the eyes in water (`inventoryTick`). Hidden: Creating Space's
  `creatingspace:remaining_oxygen` layer (its O2 dial alone). Kept: Mekanism's top-left `MekanismHUD` (one layer for all
  its gear's lines), except the jetpack's: `MekanismJetpackHudMixin` (`ItemJetpack.addHUDStrings`) and
  `MekanismJetpackUnitHudMixin` (`ModuleJetpackUnit.addHUDElements`), optional config `mekanism.mixins.json`, leave them
  out while the bar is active, since the instrument plate's jetpack chip shows them (`GearStatus.jetpack`:
  `IJetpackItem.getPrimaryJetpack`, `getJetpackMode`, tank 0; not a gear status any more; its mode key is a key hint).
  `WordChips` draws the jetpack chip's words at 1.5x; its text is at most 4 characters (Shane's rule): the words come from
  `ChipText` (pure, no game classes: jetpack REG VECT HOVR OFF, LOAD, fire modes, the ammo table), and `WordChips.fit` cuts
  any longer text to 4 with one `chip text ... is longer` log line. Ad Astra's overlay (oxygen, battery and the rocket launch bar in one draw call). The bar hides those mods' own layers (`REPLACED`).
- Slot badges (`SlotBadges` draws, `SlotRead` reads; the page's `ccSlotBadge`, root CLAUDE.md): called from
  `CompactHud.hotbarItems` (all modes) and after each offhand `slotItem` (`CompactHud`, `VanillaHud`), z 300, bottom right in
  the slot numbers' digits; `jetRow('V')` orange for low ammo, `jetRow('D')` red for none, the bucket mode ON `jetRow('N')` green (OFF white), `DIM` for an enum's OFF; no keys on slots (key hints carry them). Reads (no compile dependency, bytecode of the pack's jars): NTGL weapons (`IWeapon`; Create
  Gunsmithing's revolver, shotgun, flintlock, nailgun, gatling, launcher, blazegun, pneumatic hammer): `ntgl:ammo_count`
  each frame over `WeaponModifierHelper.getMaxAmmo(new WeaponData(stack, player))`, the counter from
  `getAmmoConfig(getCurrentAmmo(data).getId(), data).getCounter()` (`ntgl:bar` / `ntgl:percent`: the percent; these are
  the weapon's ammo, refilled by the reload key like rounds: `ReloadTracker.reloadMagazine` takes the Pneumatic Hammer's air
  from a Create backtank, the Blazegun's from burnable fuel or a Blaze Cake, so red and RELOAD apply to them too), both cached
  500 ms per stack; `ntgl:throw` weapons (grenades) and capacity 0 left out; guns carry no slot key; a held Mekanism mode item's slot (selected slot,
  offhand) always shows the item mode key. `GunRead` (the held gun, main hand else offhand; NTGL methods looked up by exact
  parameter types, as `getFireMode` has a private ItemStack overload): the Fire mode key hint's state while `getFireModes(data)` has more
  than one (`WeaponStateHelper.getFireMode(data)`'s id path: AUTO, SEMI, MULT, others its first 4 letters; key
  `key.ntgl.fire_select`), the Ammo key hint's state while `getAmmoItems(data)` has more than one (the AmmoHolder `getCurrentAmmo(data).getId()`,
  the ammo item from the weapon data's "ammo" list, through `ChipText.AMMO`: cgs round_* RND, *_piercing AP, flechette FLEC,
  flechette_steel STFL, incendiary FIRE, *_blank BLNK, nail NAIL, nail_steel STEL, burnable FUEL, blaze_cake CAKE, rocket
  RCKT, rocket_small MINI; unknown: the holder's translated `getDescriptionId()`, first 4 letters; key `key.ntgl.ammo_select`).
  Check the table against `data/cgs/weapons/*.json` "ammo" lists on a Create Gunsmithing update. `SlotRead.reloadRow`: the held
  gun (main hand, else offhand) is empty (a low gun shows only its orange count): the Reload key hint shows LOAD in red. `CrossbowItem`:
  `charged_projectiles`. Other `ProjectileWeaponItem`s (bows, Mekanism Electric Bow, Create and TFMG potato cannons,
  Cataclysm Cursed Bow, Ars spell bow, Mystical Agriculture and Aquaculture bows): the inventory's stacks that
  `getAllSupportedProjectiles()` accepts; Power Grid's Electro Zapper (accepts none, battery) left out. Mekanism
  `IModeItem$IAttachmentBasedModeItem` items that `supportsSlotType(MAINHAND)`: `getMode(stack)` (enum names abbreviated by
  `SlotRead.MODES`, unknown ones their first 4 letters; Booleans ON / OFF; an item with ammo too, the Electric Bow, shows
  only its ammo: one line per slot); key
  `MekanismKeyHandler.handModeSwitchKey` (`GearStatus.handModeKey`). The Meka-Tool has per-module radial modes: none. Hidden:
  NTGL's `ntgl:ammo` layer (`REPLACED`; its fire mode, ammo type icon and fuel bars go with it). `MekanismHandHudMixin` (optional
  `mekanism.mixins.json`, gated on `CompactHud.active()`): Mekanism's top-left `MekanismHUD.render` reads the hand slots'
  mode items (`IModeItem`) and the Meka-Tool (`IModuleContainerItem`) as empty (`SlotRead.hideHandHud`), so their "Mode:"
  lines are left out; armor lines and the centred mode-change message stay. Ammo total (1.6.1, `SlotBadges`): under the
  loaded count, the inventory's reserve for the current ammo kind from NTGL's own `WeaponHud.getInventoryAmmoCount`
  (cached 100 ms; bar guns as a percent of the magazine), and for bows and crossbows the accepted projectiles. Logs: `slot ammo:` /
  `slot mode:` once per item and value change.

## Contextual and stateful key hints (`KeyRules`, `KeyHintsHud`, 1.6.0)

Two parts, each with a client config switch (`[keyHints]` keyPrompts, keyHints; on by default), in their own GUI layer
(`haven_create_ui_ux:key_hints`, above the bar's layer), only while the bar is active, no screen is open and the HUD shows.
No plate: game font with a black outline (`Font.drawInBatch8xOutline`); keys in small caps (black, grey edge, the bar's
digit glyphs at 1.6x: ALT, CTRL, SHIFT, SPACE, M1 left, M2 right, M3 middle, M4, M5; `WordChips.keyName(name, true)`).
- Contextual key hints: one line centered above the bar's top (the chips' top when chips show, `KeyHintsHud.barTop` from
  `CompactHud.instruments`), "[keys] words" per action, for the crosshair's target with what the main hand holds. No target
  name (Jade shows it). Nothing shows when the hand cannot act on the target (no "hold a wrench" rows).
- Stateful key hints: bottom right (above the right wing in orbs and bars mode), one group per thing ridden, held, worn, a dim
  heading (its name), rows "[state] words" right-aligned against one column of keys. States: fire mode, ammo kind, LOAD
  (red, empty gun), a held Mekanism item's mode, the jetpack's mode.
- Offhand: its own group "<item> (offhand)", every key with sneak first, as the mods do it: NTGL's InputHandler picks the
  hand by sneaking (fire select, ammo select, reload, unload, attachments, inspect; melee and alt main hand only), and
  Mekanism's item mode key reaches the offhand only while sneaking (haven-compat ModeHand). States read per stack
  (`GunRead.fireMode/ammo(p, stack)`, `SlotRead.empty`).
- Escape menu (`PauseScreen`, `KeyHintsHud.onScreenRender`): the global keys in the stateful key hints' place: Map
  (JourneyMap's key or Haven Compat's second one, "/" between either key), Add waypoint, Chat, Social menu, Inventory.
- Keys stay in sync: every cap reads the mapping's current binding each frame (by id), so a rebind, the pack's key moves
  or a keymap import show at once; an unbound key drops its row.
- Every row names real key mappings by id, looked up in `options.keyMappings`; a missing or unbound mapping drops the row
  ("key hints: <id> is unbound" once in the log). Each rule is the mod's own condition, read from its code:
  Drekki Rancher `DrekkiInteract` (feed, ride, pet, open, hat, Potion of Horizons; each with its group from
  `Access.may(player, drekki, Group)`, 0.11.2: Manage opens the screen, a borrower has Care and Handle; inventory key while
  riding; whistle use / sneak use, the attack check on the drekki's `keeper`; at work, 0.11.8: use opens the screen unless
  `DrekkiInteract.createJob`, sneak + use pets with an empty hand, else opens it; without createJob the 0.11.7 rows), its bag on Sophisticated's open-backpack
  key (`SophKeys`, `Access.mayBag`: owner, Manage, borrower), the nest's Hatch / Take egg (`Nest.takeEgg`, `Access.mayEgg`)
  and troughs linked to one's own hatchery (`TroughLinks.tunes`); the mailbox and the adventure board (1.7.10,
  `KeyBlocks.drekkiOpen`; the board's parts read the master through `AdventureBoardBlock.entity`; a board only while
  `AdventureClient.mayOpen(pos)`) Open, and Dye on every drekki block only for its owner or on an unowned one
  (`drekkiDye`, as their `useItemOn`); the Guild Invitation Certificate's Join the guild while held and not
  `AdventureClient.member()` (KeyRules, no data row; a Drekki Rancher without AdventureClient: both shown); the decorative
  named grave's Edit name (1.7.11, `KeyBlocks.drekkiGrave`: `NamedGraveBlockEntity.editHint(player)`, its placer or anyone
  able to build on a grave no one placed; the server also lets builders on claimed land edit, which the client cannot see); a decorative
  tombstone (`showsRecord` false: crafted, or its drekki came back) shows Light candle for Pay Respects, Easy
  Villagers `VillagerEvents.arePickupConditionsMet` (shown as sneak + use while its client config `sneak_pick_up` is on, else its key), Create `IWrenchable` with `create:wrench`, AE2 `IPartItem` on
  `ae2:cable_bus` with `key.ae2.part_placement_opposite`, block entities that are `MenuProvider` (Open), Mekanism
  `IModeItem.supportsSlotType` per slot (item mode, head/chest/legs/feet modes) and `IModuleContainerItem` (module
  tweaker), NTGL guns (all eight gun keys), Ars Nouveau spell books, Building Gadgets 2 gadgets, Chisels & Bits chisels,
  bitsaws and measuring tape, Steam 'n' Rails' bogey menu on `create:railway_casing` (`BogeyMenuEventsHandler`),
  Immersive Aircraft (boost, dismount), Ad Astra's Jet Suit (suit flight). Log lines: `key prompts: [...]`, `key hints: [...]`
  on change. A new rule: find the mod's own check for the key first (bytecode), then add it here.

### Where each hint comes from (order in `KeyRules.prompts`)

General rules first; data adds rows; a fallback only where nothing else spoke. An absent mod's class never matches
(`Reflect` by name), so a missing mod is no rule, never a crash.
- `KeyCreate`: Create elevator floors (Contraption Controls on an elevator contraption via
  `ContraptionHandlerClient.rayTraceContraption`; the WHEEL pseudo-cap, not a key mapping), value boxes and filter slots
  (`ValueSettingsBehaviour` testHit / mayInteract / onlyVisibleWithWrench / bypassesInput, as `ValueSettingsInputHandler`),
  schedules to a train-seated mob, shopkeepers (`StockTickerInteractionHandler.getStockTickerPosition`), item application
  (every `create:item_application` recipe in the level's recipe list: casing on logs and the mods' and KubeJS's own).
- `KeyFluids`: item, fluid and XP hatches, tanks (Create and TFMG tanks only in creative or a creative tank), buckets on
  sources (a `SOURCE_ONLY` clip, so flowing liquid in front does not hide them), Mekanism tank bucket mode.
- `KeyVanilla`: vanilla blocks, entities and held uses by vanilla's own checks (signs, campfire cooking, brushing, leads
  on fences, armor stands, chest minecarts and boats, Bucketable catch, llama/donkey chests, taming, own pets sit/stand,
  animals, item frames, cauldrons, ...). `KeyBlocks`: seats, tool uses (`getToolModifiedState`, scrape and wax off before
  strip), farm words, levers/buttons/doors/trapdoors, Open for screens, Diagonal Blocks angles, hatchery eggs. On a block
  with a screen (chests, barrels, any inventory) a tool use other than Create: Oxidation's own scrape event shows Open on
  M2 and the tool word on sneak + M2 (1.7.0): M2 opens the screen there.
- `KeyMods`: Carry On (its key, else sneak, with both hands empty and its config) and ElevatorID (jump up, sneak down).
- `KeyWrench` (1.6.1): any `c:tools/wrench` on Create `IWrenchable` blocks (the word from the `onWrenched` override class:
  Toggle window, Remove casing, Cut belt, Remove bracket, ...; none on casings and tracks), AE2, Refined Storage, Mekanism
  `BlockBase`, FramedBlocks, Pipez sides; Refurbished Furniture's wrench gets no rows (its event cancels every click).
- `KeyColonies` (1.6.1): MineColonies citizens, visitors, huts, barrel, crops and the Structurize / MineColonies tools.
- `KeyAddons` (1.6.1): event and mob uses: Cataclysm stun (no rows), Waxed Up bottle filling, Pipez sides and destination
  tool, Easy Villagers blocks, Climbable Ropes grab, Living Things elephant (reads `Tamed`, not the owner), Steam 'n' Rails
  conductor, Curios equip on use (`canEquipFromUse` per free slot). `KeyRiding`: mounts and vehicles, plus Hypertube travel
  and rope climbing (no vehicle). `KeySable`: ship blocks are hit in plot space; distances and the block underfoot go
  through Sable's `projectOutOfSubLevel` / `getTrackingSubLevel`.
- In-game test: `item replace ... weapon.mainhand` follows the server's selected slot, which can differ from the client's
  right after a join: fill all nine hotbar slots. Thin blocks (shafts, cables, fences, valves) need the crosshair aimed at
  their centre (`execute anchored eyes facing`). Prompts log only on change: an unchanged scene has no new line.
- Data (`assets/haven_create_ui_ux/key_hints/`): `blocks.json` (`KeyData`), `entities.json` and `items.json`
  (`KeyThingData`: an entity's interact code; an item's use in the air (stateful), on a block or on an entity). Every
  "when" must hold; one the reader does not know fails, so a row never shows on a guess.

### Remaking the data (after mod updates)

`keyhints/`: `scan.py` lists block classes with their own `useWithoutItem`/`useItemOn`; `scan2.py` lists entity
interact methods, item `use`/`useOn`/`interactLivingEntity` and right-click event handlers. Agents audit each class from
bytecode, lang, tooltips and ponder text per `SCHEMA.md` (blocks) and `SCHEMA2.md` (entities, items, events) into
`data*.jsonl`, `entities*.jsonl`, `items*.jsonl`, `events*.jsonl`; `creative_check.py` lists uses that may need creative.
`python3 -I keyhints/merge.py` writes the three JSON files and asserts every "when" key is one the readers know: add a
reader case before a new key. Rows whose condition cannot be written are dropped, not guessed.

### Worn devices, fuel and other mods' HUDs (1.6.0)

- No jetpack chip above the bar. Mekanism's jetpack (also a MekaSuit's jetpack unit): the Chest mode row names the mode
  in Mekanism's words and its colour (`CompactAtlas.jetRow`); `Fly (hold)` (jump) and `Sink (hold)` (sneak, Hover only)
  always show, red words when the mode or an empty tank stops them (`Row.off`); the hydrogen is a white `%` tag on Fly
  (red EMPTY) and a cyan status (the Jetpack item's icon). Ad Astra's Jet Suit: Suit flight, then Fly with its energy.
- MekaSuit: every piece's mode row (red without a mode module), its energy on Modules, each enabled module's readout
  (`GearStatus.mekaModules`, Mekanism's own HUD elements) as a row on the Module Tweaker key and as a cyan status.
- While the bar is active these other HUDs are left out (mixins): Mekanism's jetpack lines, the MekaSuit HUD's battery
  icons, module icons and compass, Ad Astra's space suit overlay (not in a rocket). Oxygen stays on the breathing meter.
- The right-side legend draws at `HINTS_SCALE` (0.84) with `GROUP_GAP` between groups; its height and any overlap with
  JourneyMap's minimap are logged (`key hints: N lines fit`, `the stack's top ... JourneyMap minimap`).
- `%` is a glyph of the digits strip (key punctuation row, white); regenerate `parts.png` with `tools/hudpack.py`.
- "Key hint text size" (`keyHintScale`, client config, 0.5 to 2.0, default 1; 1.7.0): `KeyHintsHud.hintsScale()` is
  `HINTS_SCALE` times it, for the right legend and the middle prompts (scaled about their bottom centre). 1 is the size
  before the option.
- Load cost (1.7.0, traintest profile 2026-11-24/25): a client reload listener builds the bar's mipmapped textures
  (`CompactHud.installTextures`) on the first client tick after the reload ends (no loading overlay; not inside the reload. The
  Steam 'n' Rails sprite start crash seen in the rig on 2026-11-25 also came with 1.6.1: not caused by this), not on the first frame in a world (a 160-320 ms stall at join),
  and clears the per-reload answers: `HudLayers.createHudPack()` (asked for every HUD layer of every frame; it walked
  every selected pack id) and `PackScreens.namespaces()` (it copied the pack list on every draw).
