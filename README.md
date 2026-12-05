# PF1 Firearms & Reload

**Module Pathfinder 1re édition pour Foundry VTT 13 / PF1 11.11 — version distribuée 0.5.6 (expérimentale au 6 décembre 2026).**

PF1FR automatise le chargement par chambre des armes à feu et arbalètes, la consommation native unique des munitions au tir, les longs feux et l'état brisé, les explosions avec cartes de chat, ainsi que la sélection de défense de contact et les exceptions temporaires par attaque avec PF1 Automation Engine (PF1AE) compatible. Il propose également des APIs génériques pour les Script Calls qui doivent dépenser une cartouche sans tirer. Les ressources de classe et la comparaison générique des attaques ne relèvent pas de PF1FR.

## Installation et compatibilité actuelles

- Foundry VTT v13 (manifeste vérifié 13.351), système Pathfinder 1 v11.11 et libWrapper requis. PF1AE est optionnel, mais sa version doit déléguer l'ancien moteur de rechargement lorsqu'il est actif.
- Dans Foundry, installer le module par l'URL de manifeste : https://raw.githubusercontent.com/Caelvanost/pf1-firearms-and-reload/main/module.json.
- Release expérimentale [v0.5.6](https://github.com/Caelvanost/pf1-firearms-and-reload/releases/tag/v0.5.6) et [ZIP](https://github.com/Caelvanost/pf1-firearms-and-reload/releases/download/v0.5.6/pf1-firearms-and-reload-v0.5.6.zip). Sauvegarder le monde, tester sur une copie, activer PF1FR et libWrapper. Pas de réglage global supplémentaire.
- Le GM migre les états PF1AE valides sans écraser ni supprimer les flags historiques. Ne pas activer simultanément les deux moteurs de chargement.

## Utilisation et configuration actuelles

Configurer les munitions natives d'une arme et sa capacité dans le widget de chargement (sous Solidité/Hardness). Le GM peut saisir la capacité si l'inférence échoue ; l'auto-création de l'action Reload cible les armes reconnues, préserve les actions existantes et accepte Recharger. Reload réserve une cartouche, Attack utilise la consommation native de PF1 et PF1FR retire les slots ; aucun débit physique au rechargement. Les armes inhabituelles nécessitent parfois une configuration manuelle.

Le long feu utilise le **d20 naturel**. Depuis v0.5.6, catégorie native, munitions gunBullet/dragoonBullet ou valeur native positive de long feu identifient une arme même au nom personnalisé ; les champs natifs/flags déterminent le seuil. Pour les armes structurellement reconnues sans valeur positive, le défaut actuel est 1. Les incidents confirmés produisent des cartes persistantes. L'état brisé/explosion est géré sans effacer l'Item. Les cartes explosion laissent l'adjudication de zone/sauvegarde au GM. Le correctif de l'arme Test est validé en CI, pas encore confirmé en jeu.

Pour la CA dynamique, laisser Contact natif décoché, PF1AE en auto ; consulter les guides dédiés. Ne pas supposer que les critères de classification de défense et de long feu sont déjà identiques. Les dons de rechargement, spécialités et scatter ne sont pas complètement automatisés ; les opérations interclients ne sont pas atomiques.

## Développement

Node.js 22, npm et Git ; aucune dépendance npm ni transpilation. À la racine : `npm test`. Le packaging CI archive module.json à la racine, README, CHANGELOG, scripts et langues, puis publie une prerelease lors d'un push main du manifeste versionné. Lire [AGENTS](AGENTS.md) avant de travailler ; [DEVELOPMENT](docs/DEVELOPMENT.md) contient la procédure exacte.

- [Index de la documentation](docs/INDEX.md) : navigation, mémoire et passation.
- [État actuel](docs/STATUS.md) et [passation](docs/HANDOVER.md) : reprendre sans conversation antérieure.
- [Architecture](docs/ARCHITECTURE.md), [exigences](docs/REQUIREMENTS.md), [décisions](docs/DECISIONS.md), [problèmes connus](docs/KNOWN_ISSUES.md), [tests](docs/TESTING.md).
- [Défense firearm](docs/FIREARM-DEFENSE.md), [overrides ActionUse](docs/ACTIONUSE-DEFENSE-OVERRIDES.md), [consommation externe](docs/EXTERNAL-AMMO-API.md).
- [Historique des versions](CHANGELOG.md).

---

## Archive historique des notes originales

Les sections **ci-dessous** sont conservées sans perte pour retracer le développement (principalement en anglais). Elles décrivent plusieurs versions successives et contiennent des affirmations devenues obsolètes : preview sans ZIP, pas de création automatique ou de long feu, absence ancienne de provider PF1AE, etc. Ne pas les lire comme l'état actuel ; l'introduction ci-dessus, STATUS, CHANGELOG et le code versionné font foi pour la version concernée. Les contradictions et limites sont listées dans [AUDIT](docs/AUDIT.md).

La configuration manuelle du chargement permet de saisir la capacité même si le nom ou la description de l'arme ne permettent pas de la déduire. Le type de munition natif doit être renseigné ; une action de tir compatible et les munitions nécessaires restent indispensables pour utiliser l'arme normalement. Depuis 0.5.3, `system.ammo.capacity` est lu s'il est disponible et valide.

Development extraction of the **tested PF1 Automation Engine v1.24.5 reload core** for Foundry VTT 13.351 / Pathfinder 1e 11.11.

> **Development preview — do not install on a production world yet.** No release ZIP is published. The legacy PF1AE reload engine has **not yet** been removed. If old PF1AE is active and still loads its own reload core, the standalone engine refuses to register duplicate reload hooks; use the paired PF1AE adapter branch.

## Preserved semantics

- Weapon-specific `flags.pf1-automation-engine.reloadState` schema 1 (read-only legacy fallback), copied to `flags.pf1-firearms-and-reload.reloadState`.
- Loaded `slots` reserve rounds, without subtracting inventory at reload time.
- PF1 native attack action deducts inventory ammunition **once** on firing; the module then clears the fired loaded slots.
- Default ammunition and explicitly linked legacy `loot/ammo` are respected.
- Existing non-attack `Recharger` / `Reload` actions are preserved and triggered from `pf1PostActionUse`.
- No automatic Reload action creation, Rapid Reload effect, misfire, explosion or Quick Clear automation in this preview.
- Counter remains in the sidebar below the native Hardness field.

## Data migration and rollback

GM-only initial migration iterates world actors and accessible linked/unlinked scene token actors. It does **not** overwrite existing destination flags, delete source flags, alter ammunition quantities, reset weapon loading, change native PF1 actions or infer new quantities. Per-weapon legacy state is validated and read back. Re-running is idempotent; malformed records are logged and skipped. Prior to testing, **back up the Foundry world**. Roll back by disabling this module and returning to PF1AE v1.24.5; legacy flags are preserved.

## Known limitations / requirements before release

- Local reload/unload/configure writes are now blocked while the same weapon has an in-flight native shot. The post-use update reads current chamber slots under the local lock; a mismatch is reported for manual reconciliation. **This is still not a distributed transactional lock**: simultaneous actions from different clients may race.
- The source regression suite relies on a simulated PF1 ActionUse and **does not replace live Foundry v13.351 / PF1 v11.11 validation**.
- Migration coordination by the lowest active GM ID avoids routine simultaneous runs but does not establish a distributed lock.
- **Always-on behavior:** enabling the Foundry module is sufficient. There is no `reloadEnabled` or similar world setting. Historical PF1AE preferences are ignored and preserved unchanged for rollback.
- The source adapter and regressions exist in draft branches; real Foundry integration, distributed synchronization, acceptance tests and release publishing remain pending.

## Public API (preview)

```js
const api = game.modules.get("pf1-firearms-and-reload")?.api?.reload;
api?.getState(weapon);
api?.infer(weapon);
api?.ammoDiagnostic(weapon);
api?.lastDiagnostic();
api?.configure(weapon, { capacity: 2, ammoType: "gunBullet" });
await api?.reload(weapon, { count: 1 });
await api?.unload(weapon, { count: 1 });
```

Do not set `api.reloadDelegated` manually. That marker belongs exclusively to a future PF1AE version with its legacy engine physically removed.

## Transition verification (development branch)

A draft PF1AE 1.24.6 branch removes `reload-core.js` from `esmodules` and installs a compatibility-only `reload-adapter.js`. The standalone engine starts whenever enabled in Foundry, except when an active old PF1AE still owns reload hooks. The guard checks the legacy manifest modules (and bridge marker where needed); incompatible legacy installations produce a persistent GM notification rather than running two engines. Node tests cover the scenarios. This is **not** proof of multiplayer atomicity or a live PF1 ActionUse regression test.

## Automatic operation

Enable **PF1 Firearms & Reload** in Foundry's *Manage Modules*. No additional setting is required or provided. The Reload/Chargement widget and native Reload actions are available automatically for supported weapons. Clicking an unambiguous non-attack **Recharger / Reload** action now runs PF1's own ItemPF.use with `skipDialog: true`, bypassing the handedness/roll-mode configuration dialog. Normal attacks, unrelated actions and ambiguous feat-based Reload actions retain their native dialogs; native action scripts and inventory consumption are unchanged. Pair it with an updated PF1AE whose manifest replaces `scripts/reload-core.js` with `scripts/reload-adapter.js`; older active PF1AE versions must be upgraded or disabled to avoid double processing. The old PF1AE `reloadEnabled` preference is not read or copied. Per-weapon legacy states are still migrated.

## Concurrency and safety note

A shot blocks competing local chamber mutations until the PF1 post-use handler has removed the fired slots. When the ammunition identity or available chambers differ from the authorized shot, the module logs a `shot-reconciliation-required` diagnostic rather than silently discarding an unrelated cartridge. The underlying native PF1 inventory deduction cannot be undone safely at this stage. **Cross-client atomicity is not yet implemented.** Do not run simultaneous reload/tir operations from separate browser clients on the same weapon in this preview.

## Legacy event compatibility

The standalone engine emits its own `pf1frReload`, `pf1frReloadShot`, `pf1frReloadUnload` and `pf1frReloadFireDenied` notifications, while **also emitting** the original `pf1aeReload`, `pf1aeReloadShot`, `pf1aeUnload` and `pf1aeReloadFireDenied` event names for existing macros. Each notification is emitted after its corresponding operation only once; these hooks do not subtract inventory ammunition. Legacy PF1AE's reload core must not be loaded at the same time.

### Development ZIPs

The pull request packaging workflow publishes a **temporary GitHub Actions artifact**, not a GitHub Release. The future tag-only release workflow validates that `module.json` refers to the exact versioned ZIP asset before publishing. Both modules must be updated together and tested on a copy of the world; the old PF1AE reload engine is deliberately excluded from the future PF1AE package.

## Instant Reload action (v0.1.1)

The module automatically detects a non-attack `Recharger` or `Reload` action on a weapon (and a standalone Reload feat when there is exactly one eligible weapon). It calls the **same native PF1 Item.use action**, using the original `actionId` and any supplied roll mode, but sets `skipDialog: true`. This removes the action-usage pop-up without changing attack handling, ammunition deduction, or the existing Reload post-use hook. There is no new world setting. If the action could resolve to multiple weapons, the native dialog remains instead of guessing.

## v0.1.2 — Action-sheet click fix

The v0.1.1 Item.use-only hook missed PF1 action-sheet buttons. This version also hooks `pf1.models.components.Action.prototype.use` so the action itself delegates to PF1 with `skipDialog: true` before opening its normal configuration popup. The module remains always-on and does not change attack dialogs. Test this release directly in Foundry; the regression harness simulates the native action forwarding path.

## v0.1.3 — Native ActionUse dialog guard

The v0.1.1 and v0.1.2 sheet-method wrappers were insufficient in real-world testing. This release adds a more direct `pf1CreateActionUse` integration: recognized non-attack Reload actions receive `shared.skipDialog=true`, and their own `process()` is invoked with `skipDialog:true`. Other uses are untouched. This is an experimental update; verify the actual behavior in Foundry.

## Automatic Reload action creation (v0.2.0)

When a GM opens a world, PF1 Firearms & Reload now scans existing actor-owned weapons and automatically creates a **native non-attack** `Recharger` action on supported crossbows and early firearms that do not already have one. Newly created/updated weapon Items are handled as well. This is built using PF1's native Action component API, not a character feat; existing manually configured Reload actions are kept unchanged.

Default action economy (before feats, cartridges and special rules): **light/hand crossbow: move; heavy crossbow: full; early one-handed pistol: standard; early two-handed musket/blunderbuss: full**. Each activation reloads one chamber under the existing first-stage engine. Unrecognized/exotic, repeating and advanced firearms are intentionally excluded until their correct magazine and action rules have dedicated handling; we do not insert incorrect actions. Rapid Reload and cartridge adjustments are also a follow-up feature.

The UI's separate native PF1 action-use dialog remains a known live-testing issue despite experimental bypass attempts in v0.1.1–0.1.3; this release adds actions, but does **not** claim that the popup is resolved in all sheet variants.

## v0.2.1 — Stock crossbow fix

The v0.2.0 automatic action creator incorrectly required a native attack with fully populated `ammo.type` and positive `ammo.cost`. An ordinary stock light crossbow might have only `Attack` without those settings. Recognized crossbows and simple early firearms are now classified by weapon identity and get their native `Recharger` action even when attack ammunition is not configured. Loading itself still validates compatible PF1 ammo. For debugging, select a weapon Item and call `game.modules.get("pf1-firearms-and-reload").api.reload.diagnoseAutoAction(weapon)` in the Foundry console.

## v0.2.3 — Reload action name

New automatically created weapon actions are named **Reload** (not Recharger). Previously created Recharger actions and manual custom action names are preserved and continue to be recognized; the native Attack action is unchanged.

## v0.2.4 — PF1 v11.11 Reload dialog

The experimental popup bypass now also targets the older PF1 `pf1.components.ItemAction.use()` entry point used by the system's action buttons, rather than only the newer `pf1.models.components.Action.use()`. Only weapon-owned non-attack Reload actions are affected. Full in-world verification is still required.

## v0.2.5 — Direct weapon Reload use

For weapon-owned Reload/Recharger actions, the module now invokes the parent weapon's native `ItemPF.use({actionId,skipDialog:true})` (same API as the validated Foundry macro) instead of trying to forward dialog options via the `ItemAction.use` wrapper. Other actions and native ammo rules are unchanged. This remains a live-test prerelease.

## v0.2.6 — PF1 ActionSelector click interception

The real action selector UI uses `form#ActionSelector-...` and `div.action[data-action="click"]`, bypassing `ItemAction.use`. The module now resolves a weapon's exact selected Reload action from that chooser and uses the native `Item.use({actionId,skipDialog:true})` operation that worked in the user's macro. This is deliberately limited to an unambiguous Reload/Recharger action; attack buttons remain untouched. Verify in Foundry.

## v0.2.7 — Close the Reload action chooser

Upon selecting a weapon-owned Reload or Recharger entry, the module now closes the **specific** PF1 ActionSelector window using Foundry 13's `foundry.applications.instances` ApplicationV2 registry, before invoking the existing successful native Reload flow. Legacy `ui.windows` remains a fallback. Other windows, Attack actions, and ammunition processing remain unchanged.

## v0.3.0 — Long-feu (misfire) detection, phase 1

The module now inspects native PF1 attack rolls from authorized firearm shots to detect the **natural d20** result against an explicit `Misfire / Long feu 1–N` value in the weapon description. A verified misfire emits `pf1frMisfireDetected` and warns the shooter to check the broken condition. Check the most recent inspection via the Foundry console:

```js
console.log(game.modules.get('pf1-firearms-and-reload').api.reload.misfire.lastDiagnostic());
```

The possible results are `misfire`, `clear`, `unconfigured` or `unresolved`. This deliberately **does not** yet set PF1's broken condition, destroy a weapon, cancel damage, resolve scatter attacks or roll an explosion. Do not treat this first phase as complete automated long-feu rules. It is the safe instrumentation stage for verifying PF1 v11.11's actual roll data and adding those consequences in subsequent releases.

## v0.3.1 — Native PF1 attack roll hook

For live PF1 11.11 misfire detection, this version listens to `pf1AttackRoll`, which exposes the evaluated native D20RollPF directly. This avoids relying on `shared.chatAttacks` whose shape differed from the phase-one test mocks. Check `game.modules.get('pf1-firearms-and-reload').api.reload.misfire.lastDiagnostic()` after a firearm attack. Misfire warnings are observational only; no broken state, explosion or damage automation is implemented in this test release.

## v0.3.2 — Origin flag for a firearm broken by misfire

When a **verified first** firearm misfire occurs, the module updates the weapon once with native PF1 `system.broken=true` and the permanent module flag `flags.pf1-firearms-and-reload.misfire=true`. This flag distinguishes a misfire-broken gun from an item broken due to ordinary damage. The future repair ability can test `weapon.getFlag("pf1-firearms-and-reload","misfire") === true` before removing the flag and native broken status. No repair automation or subsequent-misfire explosion behavior is implemented here.

## v0.3.3 — Second long feu, broken misfire range and explosion

A broken firearm's effective misfire range increases by +4 (default), or +2 if the GM explicitly sets **`flags.pf1-firearms-and-reload.brokenMisfireIncrease=2`** for the applicable weapon-specific Gun Training ability. This does **not** automatically infer a pistolier's class ability. When a recognized **early firearm** misfires again while broken, the module records `flags.pf1-firearms-and-reload.exploded=true`, `explosionPending=true`, and blocks further native firing/reloading. This change retains the original weapon Item rather than deleting it, and emits `pf1frFirearmExplosion`. Advanced firearms are never flagged as exploded on subsequent misfires.

The module creates a chat notice describing the firearm's burst size if found in the weapon description, the origin at a corner of the shooter's square, normal weapon damage to creatures in the burst, and the **DC 12 Reflex save for half damage**. The GM still resolves the damage, saves, location, and whether a magical firearm is wrecked or a nonmagical one destroyed. Automatic explosion damage, token selection, and destructive Item deletion are not yet available. Multi-target scatter attack rolls remain deliberately unresolved to avoid false positives. As before, `flags.pf1-firearms-and-reload.misfire` identifies a misfire-broken weapon for a future repair ability script.

## v0.3.4 — Explosion damage card and save button

Once a primitive firearm explodes, the module immediately rolls its native PF1 attack damage formula (or an explicitly configured `flags.pf1-firearms-and-reload.explosionDamageFormula` for unusual damage profiles). The resulting single card contains the rolled damage and three commands: **Jet de Réflexes DD 12**, **Appliquer les dégâts**, and **Appliquer la moitié**. Select or target the affected tokens; controlled tokens take priority. The save uses `actor.rollSavingThrow('ref')` and damage uses `actor.applyDamage(...)`. Neither button rerolls the explosion damage. A given card can apply damage to an individual actor only once to guard against accidental double-clicks. Saving throws and damage selection are intentionally separate; the GM chooses full or half following the save (including any Evasion). If the system's native damage parts cannot be read, the card warns rather than fabricating an amount. This is an experimental first release of the interactive card; validate it in Foundry v13 + PF1 v11.11 before use in a live campaign.

## v0.3.5 — Explosion hit points

When a nonmagical primitive firearm explodes, its native PF1 Item current HP are set to 0; if its durability model exposes an HP offset, that offset is adjusted to keep the derived current HP at zero. Maximum HP remain unchanged, and the Item is retained instead of being deleted. An enchanted/magical firearm retains its HP while becoming unusable under the prior `exploded` flag. Damage to the carrier is still handled independently through the explosion chat card. This version does not retroactively modify guns that already exploded before the update.

## v0.4.0 — Experimental standalone firearm target-defense API

Primitive firearms use touch AC in their first range increment, advanced firearms in their first five, with maximum ranges of five and ten increments respectively. `game.modules.get('pf1-firearms-and-reload').api.defense` now exposes `getWeaponProfile`, `resolveForAttack`, `setAttackOverride`, `cancelAttackOverride` and diagnostics. **This does not yet modify native attack resolution**: the required PF1AE `attackResolution` provider API is not present in PF1AE v1.24.6. The standalone API requires a reliable external target distance, and unknown distance or units fail closed. See [docs/FIREARM-DEFENSE.md](docs/FIREARM-DEFENSE.md). Existing reload and misfire features are unchanged.

## v0.4.1 — PF1AE v1.25 integrated defense provider

This version integrates the standalone firearm defense resolver with PF1AE's newly published `attackResolution` API. It registers the `pf1-firearms-and-reload` provider with priority 100; PF1AE still handles the native attack and AC comparison. Keep native PF1 firearm **Contact unchecked** and PF1AE action defense **Auto**. PF1FR reuses PF1AE's occupied-grid distance measurement and unit conversion, so the same range increments drive touch/normal selection without doubling penalties. It returns a manual decision when the target, token identity, scene, weapon units or precise distance cannot be verified. Deadeye validation and per-shot Script Calls require further integration. See [docs/FIREARM-DEFENSE.md](docs/FIREARM-DEFENSE.md).

## v0.4.2 — Temporary defense overrides for external scripts

PF1FR now exposes a **class- and resource-neutral** in-memory API for selecting the targeted defense on one exact native PF1 ActionUse and attack index. `api.defense.prepareAttackOverride({actionUse,attackIndex:0,defense:"touch",reason:"external-script"})` accepts the actual ActionUse object before its rolls. For native weapon Usage Script Calls that do not directly expose ActionUse, use `api.defense.prepareForCurrentUse({item,action,attackIndex:0,defense:"touch",reason:"external-script"})` after `pf1CreateActionUse`; it rejects concurrent ambiguous uses. Cancel via `cancelPreparedAttackOverride({actionUse,attackIndex})`. The exception is removed after PF1AE's resolution event or upon cancellation/expiry. The module never alters native Contact, range penalties, attack, damage, ammunition or flags. See [the exact API, complete Script Call and diagnostics](docs/ACTIONUSE-DEFENSE-OVERRIDES.md). Native PF1AE 1.25.1's checked Contact still takes precedence over the provider. This version needs live Foundry validation of the particular Usage Script Call phase.


## v0.4.3 — libWrapper compatibility

PF1FR now registers its native PF1 ItemPF.use and ItemAction.use interception with libWrapper instead of directly replacing prototype methods. The module requires the **lib-wrapper** Foundry module. Ordinary native actions continue to the next wrapper; Reload still uses actionId and skipDialog to avoid the second configuration dialog. The original ActionSelector click shortcut remains unchanged. If libWrapper is not available, PF1FR warns rather than directly patching prototypes. Existing reloading, ammunition, misfire, explosion, and temporary defense features are otherwise unchanged.

## v0.5.0 — Public external ammo consumption for PF1 Script Calls

An external ability or feat can now spend a loaded weapon's reserved ammunition through `game.modules.get('pf1-firearms-and-reload').api.reload.canConsumeAmmo(weapon,{count:1})` and `await api.reload.consumeAmmo(weapon,{count:1,reason:'external-script',idempotencyKey:'unique-use'})`. This does **not** call a native weapon attack. Public events and diagnostics expose consumed/refused/reconciliation outcomes; the new `abortExternalUse` helper can request native use cancellation **before** the cancellable PF1 pre-use hook. See [the complete API, safety limitations and Script Call example](docs/EXTERNAL-AMMO-API.md). Transactions spanning two Foundry Item documents are best-effort, not atomic across clients.

## 0.5.5 — Custom firearm misfires and chat cards

Custom-named PF1 firearms can be identified through native firearm metadata or the existing module `firearmCategory` flag; optional `misfireRange` (integer from 1 to 10) allows an explicit threshold where the item description lacks it. Misfire text recognizes both `Long feu de 1` and `Long feu : 1`. Confirmed non-explosive misfires now post persistent French/English chat cards rather than disappearing notifications. Explosions retain the existing damage/Reflex card. No changes to native roll/ammo consumption or reloading.

## 0.5.6 — Native misfire recognition

Native firearm metadata, `gunBullet` / `dragoonBullet` ammunition (including saved chamber configuration), or a positive native misfire field each identify a firearm for misfire detection regardless of display name. The dedicated native weapon/action fields or existing override determine the threshold, with a natural 1 fallback for structurally recognized firearms without a positive threshold. A GM may set `firearmCategory: other` to exclude a special weapon; `advanced` distinguishes advanced firearms from the existing early default.

Verified native ranged firearm uses are inspected even without a configured reload state; no extra ammunition is consumed by this inspection.
