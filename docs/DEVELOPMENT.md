# Guide développeur

## Environnement et démarrage

Prévoir Git, Node.js 22 (CI), npm, zip/unzip pour reproduire le packaging ; Foundry VTT 13.351, système PF1 11.11, libWrapper actif pour les essais live. PF1AE facultatif, mais s'il est actif, il doit déléguer réellement le rechargement. Version de libWrapper non fixée dans le manifeste ; ne pas inventer de minimum. Pas de dépendances npm déclarées ni installation de paquets obligatoire pour npm test.

    git clone https://github.com/Caelvanost/pf1-firearms-and-reload.git
    cd pf1-firearms-and-reload
    git status --short --branch
    git diff
    git diff --cached
    git log -8 --oneline
    node --version
    npm test

Lire AGENTS et STATUS/HANDOVER avant toute modification. Si un checkout existe déjà, ne pas recloner par-dessus ; inspecter les fichiers non suivis et stashes, préserver les modifications existantes. Une lecture via GitHub ne renseigne pas sur ces données locales. Ne pas copier un dossier Codex ni fichiers de session/authentication. Le dépôt est public.

## Installation Foundry et monde de test

1. Sauvegarder le monde (y compris les données Item/flags) et utiliser une copie de test. Dans Foundry, installer via le manifest : https://raw.githubusercontent.com/Caelvanost/pf1-firearms-and-reload/main/module.json ; ou récupérer le ZIP versionné depuis la [release](https://github.com/Caelvanost/pf1-firearms-and-reload/releases/tag/v0.5.6).
2. Vérifier la version dans Gestion des modules ; activer PF1FR et libWrapper, désactiver/mettre à jour PF1AE ancien si nécessaire. Pour développement local, copier/symlinker uniquement les fichiers du module dans Data/modules/pf1-firearms-and-reload d'un environnement de test, jamais committer Data ou les sauvegardes.
3. Relancer le monde, vérifier logs [PF1FR]. Le module est actif sans réglage de monde ; GM migration/scan. Ne pas réinitialiser les armes déjà chargées. Créer une arme de test générique, sélectionner des munitions natives, configurer la capacité si inférence impossible, utiliser Reload/Attack. L'action native doit avoir le type d'ammo/cost approprié.
4. Pour PF1AE, vérifier provider et mode auto, Contact décoché sur actions dynamiques. Consulter [FIREARM-DEFENSE](FIREARM-DEFENSE.md) et [TESTING](TESTING.md).

## Débogage : diagnostic complet en lecture seule

Exécuter dans la console F12 avec un token sélectionné ; choisir le nom réel de l'arme. Ne pas partager les dumps complets de documents ou flags privés.

```javascript
(() => {
  const mod = game.modules.get("pf1-firearms-and-reload");
  const api = mod?.api?.reload;
  const actor = canvas.tokens.controlled[0]?.actor;
  const weapon = actor?.items.find(i => i.type === "weapon" && i.name === "Test");
  if (!api || !weapon) {
    console.warn("PF1FR ou arme Test indisponible.");
    return;
  }
  console.log("PF1FR diagnostic", {
    version: mod.version,
    active: mod.active,
    profile: api.misfire.profile(weapon),
    reloadState: api.getState(weapon),
    lastMisfire: api.misfire.lastDiagnostic(),
    lastReload: api.lastDiagnostic(),
    ammo: api.ammoDiagnostic(weapon),
    autoAction: api.diagnoseAutoAction(weapon)
  });
})();
```

Profil null = classification non reconnue ; supported/known false = seuil indisponible ; status unresolved = d20 natif non vérifié, clear = aucun incident, misfire/explosion = effet attendu à vérifier ; lastMisfire null = pas de diagnostic enregistré sur ce client (depuis chargement/reprise). Examiner date/usage et arme de chaque diagnostic : ce sont des derniers événements, pas une preuve de l'action courante. Aucun champ de mutation dans ce script. Pour vérifier le provider : game.modules.get('pf1-automation-engine')?.api?.attackResolution?.listDefenseProviders() et game.modules.get('pf1-firearms-and-reload')?.api?.defense?.lastDiagnostic(). Pour l'API externe : game.modules.get('pf1-firearms-and-reload')?.api?.reload?.externalAmmoDiagnostic().

## Test et packaging

`npm test` exécute les 4 suites ; la CI utilise Node 22. Aucun build JS : le ZIP embarque les sources ESM. Reproduction locale du workflow depuis une copie propre, avec Bash/zip :

    set -e
    mkdir -p dist stage/scripts stage/lang
    cp module.json README.md CHANGELOG.md stage/
    cp scripts/*.js stage/scripts/
    cp lang/*.json stage/lang/
    VERSION=$(node -p "JSON.parse(require('fs').readFileSync('module.json')).version")
    (cd stage && zip -q -r "../dist/pf1-firearms-and-reload-v${VERSION}.zip" .)
    unzip -l "dist/pf1-firearms-and-reload-v${VERSION}.zip"

Utiliser un stage vide pour éviter des fichiers résiduels ; ne pas effacer un répertoire non vérifié. module.json à la racine de l'archive, scripts et langues présents ; pas de tests, .github, node_modules, secrets. Les guides docs/ et AGENTS sont dans Git, pas dans le ZIP actuel.

## Publication GitHub

Après autorisation applicable, préparer une branche ciblée/PR, vérifier diff et npm test/CI. Pour une mise à jour distribuable, augmenter version dans module.json, synchroniser download avec le tag et le nom du ZIP, documenter changelog et confirmer que la CI de PR passe avant fusion. [validate.yml](../.github/workflows/validate.yml) teste push/PR. [package-release.yml](../.github/workflows/package-release.yml) teste et génère un artifact de PR ; un push main qui modifie module.json ou ce workflow publie une prerelease via gh release. La CI a actuellement le droit contents:write et utilise GITHUB_TOKEN de GitHub Actions, jamais un token commité. Une release existante peut être écrasée par ce workflow si même version (dette KI-011) : éviter ce cas.

Après fusion, contrôler la release par tag, présence/nom de l'asset, manifeste et résultats des workflows. Ne pas utiliser /releases/latest pour conclure qu'il n'y a pas de release : les prereleases peuvent être exclues. Une PR exclusivement documentaire n'exige pas de bump du manifeste, et le workflow ne republie pas sur main sans les chemins déclencheurs. Ne pas présenter un artifact de PR comme release. Nettoyer la branche intégrée si autorisé et disponible, sans forcer ni supprimer de travail non fusionné.

## Retour arrière

Sauvegarder avant migration ; les flags historiques conservés ne reflètent pas forcément les tirs après migration, donc restaurer une sauvegarde cohérente ou effectuer une réconciliation vérifiée avant de revenir à l'ancien moteur. Ne jamais exécuter deux reload cores ensemble. En cas d'échec de release ou de test live, enregistrer preuves dans STATUS/KNOWN_ISSUES, ne pas effacer l'historique Git. Le guide de passation complète les opérations de fin de session.
