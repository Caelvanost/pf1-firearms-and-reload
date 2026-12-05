# Architecture technique (base v0.5.6)

Le module est un ES module JavaScript exécuté dans le client Foundry, sans serveur propre, compilation ou dépendance npm. L'architecture existante est conservée. Le code est la source de l'implémentation ; les règles attendues sont dans [REQUIREMENTS](REQUIREMENTS.md).

## Composants

| Fichier | Responsabilité / symboles importants |
| --- | --- |
| [module.json](../module.json) | identité, compatibilité, dépendances, entrée reload-core.js, langues, URLs |
| [reload-core.js](../scripts/reload-core.js) | `rlAllowed`, `rlState`, `rlInfer`, `rlConfigure`, `rlReload`, `rlUnload`, `rlCheck`, `rlCommitShot` : réservation/validation/commit natif ; `rlLock` et registres locaux |
| même fichier | `rlEnsureReloadAction`, `rlReloadProfile`, `rlSheetWidget`, `rlInstallInstantUse`, `rlInstallSelectorReload` : actions, sidebar, intégration UI |
| même fichier | `rlMisfireProfile`, `rlNaturalD20`, `rlOnNativeAttackRoll`, `rlInspectMisfire`, `rlTrackMisfire`, `rlMarkMisfireBroken`, `rlMarkExplosion`, `rlAnnounceExplosion`, `rlInstallExplosionChat` |
| même fichier | `rlCanConsumeAmmo`, `rlConsumeAmmo`, `rlExternalUseFor`, `rlAbortExternalUse` et hooks externes ; `rlInstallDefenseProvider` |
| [defense.js](../scripts/defense.js) | `createFirearmDefenseAPI` : classification, portée, overrides, registres ; `createPF1AEDefenseProvider` : adaptateur contexte/tokens/distance |
| [migration.js](../scripts/migration.js) | `migrateLegacyReload`, OLD_NS et NEW_NS : migration GM, acteurs monde et tokens synthétiques, validation schema 1 |
| [lang/fr.json](../lang/fr.json), [lang/en.json](../lang/en.json) | clés PF1FR.Reload, Defense, ExternalAmmo, Misfire |
| [tests](../tests/) | régressions Node sur migration, ownership, defense, reload simulé ; pas d'instance Foundry |

```mermaid
flowchart TD
  F[Foundry VTT 13 / PF1 11.11] --> H[Hooks et ActionUse natifs]
  H --> R[reload-core.js]
  R --> M[migration.js]
  R --> C[Chambres et inventaire PF1]
  R --> I[Incidents et cartes de chat]
  R --> D[defense.js]
  A[Script Calls / capacités externes] --> R
  A --> D
  D -->|provider optionnel| E[PF1 Automation Engine]
  E -->|mesure et comparaison CA| F
  L[libWrapper] --> R
```

## Cycle de vie

Sur ready : migration GM si applicable, création des API dans game.modules.get('pf1-firearms-and-reload').api, observation des ActionUse et hooks de défense, tentative différée d'enregistrement du provider (réessayée canvasReady). rlAllowed refuse les hooks d'usage si PF1FR inactif ou PF1AE actif conserve scripts/reload-core.js / n'a pas d'adapter ni de marqueur reloadDelegated légitime. Après le contrôle, installation des wrappers libWrapper, de la logique native, des cartes interactives et de la sidebar. Le GM scanne les armes existantes et les nouvelles/mises à jour pour ajouter l'action Reload si éligible. Pas de réglage global reloadEnabled.

## Persistance / modèle B

Les données persistantes sont dans les documents Item Foundry ; aucun stockage ChatGPT, DB distincte ni fichier utilisateur dans le dépôt. Le schéma principal de `flags.pf1-firearms-and-reload.reloadState` est :

```javascript
{
  schema: 1,
  capacity: 2,              // entier 1..100
  ammoType: "gunBullet",
  base: "standard",         // free / move / standard / full
  actionId: null,           // ancien ID conservé
  actionCosts: {},          // ID d'action -> nombre de chambres
  slots: [{ammoId: "ID_ITEM_MUNITION"}],
  externalOps: []           // facultatif, 32 clés d'opérations réussies
}
```

slots.length <= capacity ; ID réel d'Item ammo, état cloné en lecture. Fallback de lecture historique `flags.pf1-automation-engine.reloadState` ; la migration copie sans effacer. Réservation au rechargement, pas de déduction ; inventaire natif `system.quantity` et `system.ammo.default` restent la référence de stock/sélection. Une pile native correspond à son subtype ; legacy loot/ammo seulement avec lien natif explicite. Le mélange de types/identités de cartouches n'est pas pris en charge dans le flux actuel. Les états concurrents et réservations des autres armes sont contrôlés localement.

Autres flags du namespace PF1FR : `misfire` (origine), `exploded` / `explosionPending`, `externalAmmoNeedsReconciliation` ; réglages `firearmCategory`, `misfireRange`, `brokenMisfireIncrease`, `explosionDamageFormula`, `rangeIncrement`, `rangeUnits`, `touchIncrements`, `maxIncrements`. Utiliser les API publiques et la validation plutôt que des écritures ad hoc. `system.broken` et `system.hp.value`/offset relèvent du système PF1. Les sets, WeakMaps et derniers diagnostics en mémoire client ne persistent pas au F5 ; externalOps et flags Item persistent. Les verrous locaux ne sont pas des verrous distribués.

## Flux natif : recharger / tirer

```mermaid
sequenceDiagram
 participant U as Joueur
 participant P as PF1 ActionUse
 participant R as PF1FR
 participant I as Item inventaire
 participant W as Item arme
 U->>P: Reload (non-attaque)
 P->>R: pf1PostActionUse
 R->>W: réserve ammoId dans slots
 Note over I,W: Aucun débit au rechargement
 U->>P: Attack
 P->>R: generateChatAttacks (garde)
 R->>W: contrôle capacité et munitions
 alt autorisé
 P->>R: pf1AttackRoll (Roll naturel)
 P->>I: déduction native
 P->>R: pf1PostActionUse
 R->>W: retire les slots utilisés
 R->>W: traite le long feu si confirmé
 else refusé
 R-->>P: pf1PreActionUse retourne false
 end
```

Ce diagramme représente les responsabilités ; les traitements d'incident et de commit sont déclenchés au post-use sans garantie d'ordre de terminaison asynchrone. RL_SHOTS identifie les usages autorisés, RL_FIRING/RL_BUSY protège le tir local ; vérification d'identité du slot au commit. Si l'inventaire natif a déjà été débité et que l'état n'est plus cohérent, ne pas rembourser à l'aveugle. Voir KI-001.

La création native des actions s'appuie sur Action.create([data], {parent:weapon}). Les chemins modèles/ItemAction et ActionSelector sont spécifiques à PF1 11.11 / Foundry 13. Les méthodes natives sont interceptées avec libWrapper WRAPPER (ItemPF.use) ou MIXED (ItemAction.use), les wrappers d'instance ActionUse restent ciblés. Aucune modification du prototype.use hors libWrapper.

## Flux long feu

rlMisfireProfile(weapon, action) reconnaît catégorie native/flag, ammoType gunBullet ou dragoonBullet (action, arme, état PF1FR), seuil natif positif, ou anciens noms. L'exclusion explicite firearmCategory=other l'emporte. Seuil : misfireRange explicite, surcharge native d'action, champ natif arme (system.ammo.misfire / system.misfireRange / system.misfire), texte de description ; défaut 1 si preuve structurelle. Positifs entiers 1..20 acceptés par le code v0.5.6. Une identification seulement par nom sans seuil reste non configurée. Catégorie early par défaut ; advanced si flag/métadonnées/nom spécifique. Les critères de défense et de création Reload ne sont pas identiques (KI-008).

rlOnNativeAttackRoll capture le d20 vérifié pendant generateChatAttacks ; v0.5.6 associe les Rolls à l'ActionUse dans RL_MISFIRE_USE_ROLLS et les usages actifs dans RL_MISFIRE_ACTIVE, y compris une arme non gérée par le chargement. Un registre historique par arme reste présent comme repli. Des usages indistinguables sont invalidés ; shared.chatAttacks est un repli. rlInspectMisfire n'évalue que hasAttack=true / rwak. Un résultat absent, ambigu ou scatter multijets non groupé reste unresolved. Au post-use, rlTrackMisfire applique les effets confirmés une seule fois (WeakSet), met à jour le diagnostic et émet le hook. La déduction de chambre reste séparée.

## Flux externe / défense

canConsumeAmmo est une lecture synchrone ; consumeAmmo verrouille localement, vérifie stock/slots, écrit inventaire puis chambre, compense si possible, signale réconciliation sinon. Pas de native attack. Détails et exemple : [EXTERNAL-AMMO-API](EXTERNAL-AMMO-API.md). Ne pas utiliser un hook synchrone comme s'il attendait une Promise. findExternalActionUse/abortExternalUse identifient l'usage actif exact avant pf1PreActionUse.

defense.getWeaponProfile/resolveForAttack effectue une recommandation de défense, pas le jet ni le hit. Le provider PF1AE (id pf1-firearms-and-reload, priorité 100) réutilise api.range.measure et convert ; renvoie touch/normal ou manual si données/range insuffisantes. PF1AE réalise la comparaison, applique la pénalité de distance, gère les cibles. Overrides par ActionUse/attackIndex capturés avant jet, consommés après pf1aeAttackResolution, expiration 120 s et isolation client. Voir [FIREARM-DEFENSE](FIREARM-DEFENSE.md) et [ACTIONUSE-DEFENSE-OVERRIDES](ACTIONUSE-DEFENSE-OVERRIDES.md).

## Contrats publics à conserver

Racine `game.modules.get("pf1-firearms-and-reload").api`.

| Groupe | Entrées publiques principales |
| --- | --- |
| reload | getState, canFire, configure, reload, unload, infer, initialize, ensureReloadAction, reloadProfile, diagnoseAutoAction, ammoDiagnostic, lastDiagnostic |
| reload externe | canConsumeAmmo, consumeAmmo, externalAmmoDiagnostic, findExternalActionUse, abortExternalUse |
| reload.misfire | profile, inspect, isMarked, isExploded, flagPath, explodedFlagPath, isMagical, explosionHitPointUpdate, explosionDamageFormula, lastDiagnostic |
| defense | getWeaponProfile, resolveForAttack, lastDiagnostic, integrationStatus, setAttackOverride/cancelAttackOverride, prepareAttackOverride/cancelPreparedAttackOverride, prepareForCurrentUse/findCurrentActionUse, pendingPreparedOverrides, lastPreparedDiagnostic, lastPreparedResolution |

Événements : pf1frReload, pf1frReloadShot, pf1frReloadUnload, pf1frReloadFireDenied (compatibilité pf1aeReload, pf1aeReloadShot, pf1aeUnload, pf1aeReloadFireDenied), pf1frMisfireDetected, pf1frFirearmExplosion, pf1frAmmoConsumed, pf1frAmmoConsumeDenied, pf1frAmmoReconciliationRequired, pf1frAmmoExternalUseBlocked. Ces notifications ne constituent pas une seconde consommation. Vérifier payload exact dans rlEvent, rlExternalEvent et les appels Hooks.callAll avant d'étendre un contrat.

Dépendances : Foundry, PF1, libWrapper obligatoire, PF1AE facultatif (contrat documenté 1.25.0/1.25.1 ; version installée non connue). Le packaging actuel ne livre pas docs/ ; les guides de reprise appartiennent au dépôt Git et les anciennes docs détaillées sont consultables sur GitHub.
