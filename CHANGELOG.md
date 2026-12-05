# Changelog

## Non publié — Restructuration documentaire (2026-12-06)

### Ajouts
- Mémoire persistante versionnée, AGENTS.md, audit initial, architecture, exigences identifiées, ADR, roadmap, statut, problèmes connus, conventions, développement, tests et passation dans docs/.
- .gitignore pour les sorties locales, caches d'assistants, données Foundry, authentification et secrets.

### Modifications
- Introduction actuelle du README, archive des notes historiques conservée ; correction du classement des entrées 0.5.4 et 0.5.3 sans réécrire leur contenu.
- Protocoles de reprise et de fin de session obligatoires ; faits, hypothèses, validations simulées et validations réelles distingués.

Aucun changement de code, manifeste, dépendances, tests, workflows, version distribuée ou ZIP. Les entrées historiques suivantes sont conservées dans leur langue d'origine.

## 0.5.6 — Native firearm and ammunition misfire recognition

- Recognize native firearm metadata, firearm ammunition (`gunBullet` / `dragoonBullet`) including reload state, or a positive dedicated misfire value, regardless of display name.
- Read native weapon ammunition and action misfire fields; explicit module threshold retains precedence. Structural firearm evidence defaults to natural 1 when no positive threshold is configured. Ordinary arrows, bolts and sling bullets do not qualify on their own.
- Track verified natural dice by native ActionUse, including firearm attacks not managed by the chamber engine; ambiguous concurrent uses fail closed.
- Regression cases cover the custom Test weapon, independent native criteria and natural d20 boundaries. Existing chamber, broken and explosion behavior is unchanged.

## 0.5.5 — Custom firearm misfire recognition and persistent chat notices

- Recognize custom-named firearms from PF1 native firearm metadata or the existing PF1FR `firearmCategory` flag (`early` or `advanced`) without requiring “pistolet” in the name.
- Recognize textual thresholds such as `Long feu de 1`, `Long feu : 1`, `Misfire 1–2`, and an optional per-weapon `flags.pf1-firearms-and-reload.misfireRange` numeric override (1–10). When there is no verified threshold, remain unconfigured rather than guessing.
- Publish localized, persistent chat cards for confirmed non-explosive misfires, with weapon name, natural d20, misfire threshold, and broken status. Keep the existing explosion damage/reflex chat card; remove transient toast announcements for incidents.
- Regression tests cover custom weapon names, native metadata, explicit threshold flags, non-firearm exclusion, first misfire chat, and existing explosions.

## 0.5.4 — Correction de la suite de régression

- Isole les nouveaux scénarios de configuration manuelle dans leur propre portée lexicale pour éviter la collision de déclaration `savedName` avec un scénario historique. La v0.5.3 n'a pas été publiée en raison de cette erreur de syntaxe des tests.
- Aucun changement fonctionnel par rapport au correctif de chargement 0.5.3. Relance la validation et la publication via le manifeste actualisé.


## 0.5.3 — Configuration manuelle du chargement

- Corrige le signalement « Capacité ou type de munition introuvable automatiquement » sur une arme au nom personnalisé. La détection conserve le type natif connu même si la capacité ne peut pas être déduite automatiquement ; la capacité saisie par le MJ suffit à la configuration manuelle.
- Lit en priorité `system.ammo.capacity` si le modèle expose un entier valide ; conserve les anciens replis description/nom. Le champ exact de capacité du modèle PF1 11.11 reste à vérifier en jeu.
- Configuration possible avant création d'une action de tir si l'objet possède un type de munition natif. L'initialisation automatique exige toujours une action compatible et une munition en inventaire ; aucune chambre n'est chargée automatiquement. Les types d'action ambigus ne sont pas devinés.
- Tests de régression sur nom personnalisé, absence de capacité, capacité native simulée, absence d'action et ambiguïté. Aucune modification du moteur de dégâts ou des règles de consommation.

## 0.5.2 — Native Reload null.ammo crash fix

- Fix a PF1 11.11 crash when choosing a native non-attack Reload action from the ActionSelector: `ActionUse.generateChatAttacks()` could encounter an ammo-marked attack entry without a corresponding ChatAttack and attempt to access `null.ammo`.
- Clear only transient ammo selections for the exact non-attack Reload ActionUse immediately before native chat generation; leave actual ranged attacks, loaded chambers, inventory ammunition, and all rule logic untouched.
- Add regression reproducing a stale native ammo entry on Reload and confirming ordinary firearm attacks are unchanged.

## 0.5.1 — Updated Foundry module summary

- Expanded the short `module.json` description to cover all major features: chamber-based reloading, native and external ammunition consumption, misfires, explosions, range-based touch AC, and per-attack defense overrides.
- Documentation/manifest-only release. No behavioral changes to automation code.

## 0.5.0 — External ammo consumption API (experimental)

- Public `api.reload.canConsumeAmmo(weapon,{count})` is synchronous and read-only: returns structured `ok/reason/loaded/capacity/needed` including missing inventory, destroyed weapons, permissions, uninitialized loading and busy state.
- Public `await api.reload.consumeAmmo(weapon,{count,reason,idempotencyKey})` deducts **the actual loaded cartridge Item quantity** and removes precisely the corresponding reserved chambers without calling an attack. Supports multiple chambers, native PF1 ammo, explicitly linked legacy loot/ammo and `system.abundant` ammunition.
- One-client weapon + ammunition-stack operation locks prevent double submissions and interleaved native shots; an operation's successful idempotency key is persisted in the weapon's existing reload state (last 32 operations).
- Transaction safety: inventory-first writes, reread pre-commit, best-effort compensation on failure; when changes cannot be verified or restored, set `externalAmmoNeedsReconciliation`, emit diagnostic hook, and reject future external consumption. No claim of atomic cross-Item transactions or cross-client exactly-once semantics.
- Optional native Script Call guard `findExternalActionUse({item,action})` and `abortExternalUse({item,action,reason})` allows a named native ability use to be rejected through the synchronous, cancellable `pf1PreActionUse` hook **when the guard is installed before that hook executes**; does not simulate retroactive cancellation.
- Hooks `pf1frAmmoConsumed`, `pf1frAmmoConsumeDenied`, `pf1frAmmoReconciliationRequired`, `pf1frAmmoExternalUseBlocked`, and diagnostic `api.reload.externalAmmoDiagnostic()`.
- Add French/English diagnostic strings and complete documentation with safe Utility-style item Script Call example. No class-specific or resource-cost automation.
- Expand tests for 2→1→0, unloaded/insufficient stock, broken vs exploded, idempotency, concurrent requests, abundance, native/external ordering, failed writes and native cancellation.
- Existing reload actions, PF1 native ammunition handling, long feu, explosion, defense providers and libWrapper integration remain unchanged.

## 0.4.3 — libWrapper compatibility for native PF1 use methods

- Fix the libWrapper detected non-libWrapper wrapping warning on ItemPF.prototype.use. Remove direct assignments to native prototype.use methods.
- Register PF1 ItemPF.use through libWrapper WRAPPER (always forwards the call). Register ItemAction.use through MIXED, since a recognized Reload action deliberately routes directly to weapon.use({actionId,skipDialog:true}).
- Keep native attack actions and their arguments unchanged, preserve immediate Reload and ActionSelector closing, and avoid changes to ammunition, misfire, explosion and defense providers.
- Register each native method owner once, even if several global names refer to it.
- Require lib-wrapper in module.json. If it is missing at runtime, log a warning rather than monkey-patching native methods.
- Regression tests cover the libWrapper chain, idempotence, absent-library behavior, Reload and normal attacks.

## 0.4.2 — Generic native ActionUse defense overrides (experimental)

- New **class-neutral** API `api.defense.prepareAttackOverride({actionUse,attackIndex,defense,reason})` for a precise native PF1 ActionUse and zero-based attack index. Supports `touch` or `normal`; never changes persistent `action.touch` or weapon flags.
- `prepareForCurrentUse({item,action,...})` and `findCurrentActionUse({item,action})` offer a fail-closed bridge for PF1 native **Utilisation** Script Calls where ActionUse is not an exposed local. Multiple simultaneous matches refuse to guess.
- Native `pf1CreateActionUse` tracks the actual use. The PF1AE defense provider reads the same instance on resolution, then `pf1aeAttackResolution` consumes the override **after** the target comparison(s) for its attack index. `pf1PostActionUse` links the generated card ID when available.
- `cancelPreparedAttackOverride` cancels one index or an entire ActionUse. Completed/aborted uses cannot be reused; unresolved records expire after 120 seconds and disappear on F5. Local-only, owner-aware state avoids applying exceptions to a different player's weapon or use.
- New `lastPreparedDiagnostic()`, `lastPreparedResolution()`, `pendingPreparedOverrides()`, and French/English diagnostic translations.
- Rule-safety: maximum firearm range remains enforced; no automatic use on missing native attack indices, unknown roll pairing, or unsupported scatter attacks. Native PF1 Contact checkbox keeps its documented precedence in PF1AE 1.25.1.
- No character class, talent, feat, resource cost, attack roll, damage, ammunition, reload, long feu or explosion code added or changed.
- Extensive regression suite for per-index isolation, multiple target comparisons, double barrels, cancellation, cross-actor privacy, range, missing PF1AE and F5 semantics. See `docs/ACTIONUSE-DEFENSE-OVERRIDES.md`.

## 0.4.1 — Live PF1AE firearm touch AC selection (experimental)

- Register a true `attackResolution.registerDefenseProvider` with PF1AE **v1.25.0** (priority 100) when available; keep PF1FR functional without that module.
- Reuse PF1AE's `api.range.measure()` for closest occupied-token distance and `api.range.convert()` for its existing metric/imperial conversion, including the 5 ft = 1.5 m table convention.
- For ordinary ranged firearm attacks, automatically request **touch** AC for primitive weapons in first increment / advanced in first five, and **normal** AC beyond. Unmeasurable or out-of-range cases are left **manual**, not falsely resolved. Existing explicit action defense settings retain precedence.
- Preserve native PF1 Action `Contact` checkbox, attack rolls, ammunition, range penalties, Reload, misfire, explosions and Quick Clear scripts. No double range penalty and no synthetic attack roll.
- Tests cover PF1AE adapter (token occupied-cell measurement, precise range boundaries, missing tokens and wrong scenes) and complete existing reload regression.
- **Known limitations:** Deadeye ability Script Call pre-roll binding is not complete; PF1AE may lack verified target mapping for simultaneous/multitarget attacks. Live Foundry validation is required.

## 0.4.0 — Standalone firearm target-defense resolver (experimental)

- Add `api.defense.getWeaponProfile(weapon,action)`, `resolveForAttack(context)`, `lastDiagnostic()`, `setAttackOverride()`, `cancelAttackOverride()` and `integrationStatus()`.
- Primitive firearms: touch AC in first range increment, maximum 5; advanced firearms: touch AC in first five, maximum 10. Beyond contact range, choose normal AC. Out-of-range and unknown measurements fail closed.
- Respect explicit firearm flags and recognizable native metadata, plus conservative name fallback. Resolve measured distance in imperial or metric units; do not duplicate existing range penalties or attack comparison.
- Deadeye-style exceptions require validated conditions and a precise actor/weapon/action/attack ID; use once, cancel explicitly, expire after 120 seconds. Independent indices for double-barrel attacks.
- Add independent test suite for boundaries, imperial/metric, configurations, overrides, unusual attacks and regressions.
- **Not yet connected to PF1AE:** the published PF1AE v1.24.6 has no `api.attackResolution` provider contract. This release exposes a standalone resolver but does NOT change live attack targeting. Native target distance measurement and translated weapon UI are deferred. See `docs/FIREARM-DEFENSE.md`.
- Existing ammo, reload, long feu and explosion processing unchanged.

## 0.3.5 — Set nonmagical exploded firearm HP to zero

- Fix explosions that left the weapon's current hit points unchanged.
- A **nonmagical** early firearm destroyed by a verified explosion now updates native PF1 item `system.hp.value=0` (and synchronizes `system.hp.offset` when the system exposes that field), preserving maximum HP and keeping its Item record for GM inspection.
- Magical early firearms remain broken/unusable and retain their current hit points under their special rules; the `exploded` flag still blocks firing and reloading.
- If an unusual item does not provide native numeric current HP, warn instead of inventing a field or modifying actor HP.
- Tests cover nonmagical destruction, magical exception, and native HP-offset synchronization. Existing reload and explosion chat card remain unchanged.

## 0.3.4 — Automatic explosion damage roll and chat buttons (experimental)

- On a confirmed early-firearm explosion, roll damage **automatically once** from the weapon's native PF1 attack damage parts; post a dedicated chat card containing the rolled result.
- Add **Jet de Réflexes DD 12**, **Appliquer les dégâts** and **Appliquer la moitié** alongside the result. Select affected tokens before clicking; uses PF1 native `actor.rollSavingThrow('ref', ...)` and `actor.applyDamage(...)` for health changes.
- Guard against accidental duplicate damage applications to the same actor from the same chat card. Saving throws remain independent of damage application so the GM can adjudicate success/evasion.
- If the native damage formula cannot be safely identified, do **not invent a value** or roll an arbitrary die. The card indicates manual adjudication instead. For exceptional weapons, a GM may explicitly set `flags.pf1-firearms-and-reload.explosionDamageFormula` to the correct normal-damage formula.
- Damage is never applied without a deliberate button click; no automatic area targeting or automatic successful-save adjudication. Weapon state, misfire origin, ammo and Reload behavior remain unchanged.

## 0.3.3 — Second misfire and explosion tracking (experimental)

- On a broken firearm, increase the natural-d20 misfire range by **+4**; an explicit weapon flag `flags.pf1-firearms-and-reload.brokenMisfireIncrease=2` enables the PF1 **+2** exception for applicable gun training. No automatic feat inference yet.
- Evaluate successive attack rolls in order, including double-barreled weapons: a first misfire breaks the firearm, and a further misfire on an already-broken **early firearm** causes an explosion.
- **Advanced firearms never explode** from repeated misfires.
- Record early firearm explosion non-destructively as `flags.pf1-firearms-and-reload.exploded=true` and `explosionPending=true`; prevent further firing and reloading while the weapon remains exploded. The weapon Item is retained to avoid irreversible deletion and preserve its data.
- Announce the burst radius when present in the description, affected creatures, **Reflex DC 12 for half damage**, and the need to determine whether a magical gun is wrecked or a nonmagical gun destroyed. Damage, saves, center selection and final loss/restoration are resolved by the GM, **not automatically**.
- Avoid false-positive automated rulings on multirole scatter attacks; they report `unresolved` until grouped-scatter detection is implemented.
- Preserve the earlier `misfire` cause flag for future Quick Clear/repair ability scripts; no automatic repair.
- Reload and native ammo consumption logic are unchanged.

## 0.3.2 — Broken firearm misfire origin flag (experimental)

- On first **confirmed** natural-d20 long feu, mark the weapon with PF1's native `system.broken=true` and persistent `flags.pf1-firearms-and-reload.misfire=true` in one Item update.
- Flag records **why** this weapon became broken. A broken weapon from another cause does not receive the misfire origin flag.
- Future item/ability scripts can read `weapon.getFlag('pf1-firearms-and-reload','misfire')===true` and, after valid repair, clear both the flag and `system.broken`.
- No automatic repair, flag clearing, explosion, damage or second-misfire resolution in this version.
- Preserve all reload, native ammunition and chooser behaviors.

## 0.3.1 — Read the natural d20 directly from PF1 attack rolls

- Fix `unresolved` misfire diagnostics caused by reading the wrong PF1 v11.11 chat-card roll structure.
- Capture evaluated native attack rolls through `pf1AttackRoll(action, roll, context)` while the associated firearm is actively firing; use the natural d20 die face rather than the modified total.
- Preserve the previous conservative parser as a fallback, isolate simultaneous weapon rolls by UUID, and clear captured rolls after completion or errors.
- No automatic broken condition, explosion, damage or repair is applied yet. Live Foundry validation is still required.

## 0.3.0 — Long-feu: phase 1 (experimental)

- Recognize firearms with an explicit **Misfire / Long feu 1–N** value in their descriptions, distinguishing early and advanced firearms conservatively.
- Examine **natural d20 faces** from PF1 native chat attack rolls after an authorized shot, never relying on an attack total or inventing a roll value.
- Report verifiable misfires through the `pf1frMisfireDetected` hook and a visible warning; expose `game.modules.get('pf1-firearms-and-reload').api.reload.misfire.lastDiagnostic()` for live Foundry testing.
- Unknown or ambiguous roll formats fail closed with diagnostic `unresolved`; crossbows and Reload actions are excluded.
- **Phase 1 does not yet mark weapons broken, suppress damage/hits, apply explosions, destroy items, or auto-repair firearms.** These effects need in-world validation and separate regression coverage, including modifiers, scatter fire, dual barrels and second misfires.
- Existing Reload button, ActionSelector closing, ammunition accounting and multiplayer behavior are unchanged.

## 0.2.7 — Close ActionSelector after Reload (experimental)

- Fix the native PF1 ActionSelector remaining open after a successful direct Reload selection.
- Find the exact chooser in Foundry V13 `foundry.applications.instances` (ApplicationV2 registry), instead of looking only in legacy `ui.windows`.
- Close only the chooser containing the clicked Reload form, preserving other applications and all Attack actions.
- Add a regression test for V2 chooser closure and isolation; no ammo or reload changes.

## 0.2.6 — PF1 ActionSelector Reload click fix (experimental)

- Capture the real PF1 v11.11 action chooser click (`div.action[data-action="click"]` inside `form#ActionSelector-Actor-...-Item-...`), as identified in a live browser trace.
- Only for uniquely matched weapon-owned `Reload`/`Recharger` actions, prevent the selector's default handler, close its chooser and call native `weapon.use({actionId,skipDialog:true})` directly.
- Preserve normal `Attack` selection and unrelated action dialogs; no ammunition logic changes.
- Add regression test that simulates the actual chooser DOM click, action resolution and native options.
- Live in-world verification is required.

## 0.2.5 — Direct Reload button fix (experimental)

- Fix the ItemAction parent resolution in PF1 v11.11: weapon-owned `Reload`/`Recharger` buttons now directly call their owning weapon's native `use({actionId,skipDialog:true})`, the same API verified by the user's working macro.
- Preserve all other action dialogs, the native Attack flow, the action ID and supplied roll mode.
- Regression tests now simulate the actual `ItemAction.parent` structure rather than a fabricated `ItemAction.item` property.
- Requires live Foundry confirmation.

## 0.2.4 — PF1 ItemAction Reload popup fix (experimental)

- Intercept the correct PF1 v11.11 action class, `pf1.components.ItemAction.use`, before it forwards Reload to the item.
- Pass `skipDialog: true` only for recognized non-attack `Reload` and `Recharger` actions; ordinary attacks and other actions remain unchanged.
- Add a regression test using only the PF1 v11.11 action interface (no newer models Action.use shortcut).
- This change still requires confirmation in a running Foundry world.

## 0.2.3 — Default action name Reload

- Automatically created native reload actions are now named **Reload** instead of **Recharger**, regardless of the client language.
- Keep accepting both `Reload` and `Recharger` on existing manually configured or previously generated weapon actions; do not rename any existing actions or change `Attack`.
- Update regression tests for default generated action names.

## 0.2.2 — Native PF1 Action.create array contract fix

- Fix `TypeError: e.map is not a function` in PF1 v11.11 when automatically generating weapon-owned Recharger actions; pass an array of action data to `Action.create([data], {parent: weapon})`.
- Strengthen tests to require array inputs, preventing the earlier permissive mock from hiding the API error.
- Existing compatible weapons are re-scanned on GM world startup; no need to delete or re-add weapons.

## 0.2.1 — Stock crossbow detection fix (experimental)

- Automatically add `Recharger` to recognized light/hand/heavy crossbows and standard early firearms without requiring native `Attack` ammunition fields to be configured first.
- Reproduce a stock `Arbalète légère` containing only `Attack` in a regression test; verify native `move` action and nonduplication on subsequent updates.
- Add `game.modules.get('pf1-firearms-and-reload').api.reload.diagnoseAutoAction(weapon)` for precise Foundry-side diagnosis.
- The real reload operation still requires compatible PF1 ammunition, and the native use-dialog bypass is not verified in all sheet variants.

## 0.2.0 — Automatic weapon-owned Reload actions (experimental)

- On GM world startup, scan existing actor-owned weapons and create the native PF1 `Recharger` action where absent.
- Also create the action for new or updated eligible weapon Items; no world-level activation setting.
- Select native activation costs: light/hand crossbows (`move`), heavy crossbows (`full`), early one-handed pistols (`standard`), muskets and blunderbusses (`full`).
- Do not modify existing Reload actions; avoid duplicates and do not guess specialized/repeating weapons.
- Retain PF1 native ammo deduction and current reload state handling.
- Rapid Reload feats, alchemical cartridges, repeating magazines and advanced firearm categories are **not automatically adjusted** in this initial release.
- The native usage-dialog bypass still requires further live verification.

## 0.1.3 — ActionUse dialog bypass (experimental)

- Skip the PF1 action configuration dialog on a recognized Reload by marking `ActionUse.shared.skipDialog` and wrapping `ActionUse.process({skipDialog:true})` through the `pf1CreateActionUse` hook.
- Preserve native PF1 attack processing, reload hooks, ammunition accounting, attack dialogs and roll options.
- Expand tests to assert no dialogue in the simulated native ActionUse processing pipeline.
- Live PF1 v11.11 validation remains necessary.

## 0.1.2 — Native action-sheet Reload dialog fix (experimental)

- Fix direct click on Recharger/Reload from PF1 v11.11 character sheet by intercepting the Action component's `use()` in addition to Item `use()`.
- Keep attack dialogs, chat roll options, native PF1 ammo deduction and post-use reload hooks unchanged.
- Add simulated character-sheet Action.use regression coverage; full Foundry verification still required.

## 0.1.1 — Instant native Reload (experimental)

- Automatically bypass PF1 handedness and roll-configuration dialogs for unambiguous non-attack `Recharger` / `Reload` actions using the native `ItemPF.use({skipDialog:true})` option.
- Preserve native action IDs, existing roll modes, attack dialogs, normal PF1 action hooks and ammo tracking.
- Support standalone Reload feats targeting exactly one eligible weapon; ambiguous targets remain unchanged.
- Add regression tests for direct Reload, default action, ordinary attacks, feature association and wrapper idempotency.

- Always-on reload manager: removing the world enable/disable setting and its migration; only Foundry module activation controls operation.
- Fail visibly and safely when an active legacy PF1AE still owns reload hooks.
## 0.1.0-dev.0 (unreleased)

- Initialized standalone Foundry manifest for v13.351 and PF1 11.11.
- Extracted the PF1AE v1.24.5 reload core without intentional changes to shot accounting.
- Added non-destructive legacy flag migration and preserved fallback reads.
- Copied English/French reload translations.
- Disabled the new engine while an active PF1AE has not explicitly declared reload delegation.
- **Not production-ready:** compatibility adapter, regression tests, multiclient locking and release ZIP are outstanding.
