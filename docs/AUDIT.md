# Audit initial du dépôt — 2026-12-06

## Périmètre et preuves

Base immuable auditée : [e5d1a3c4c56ba1c4d07f7631bd5fbce61989eaec](https://github.com/Caelvanost/pf1-firearms-and-reload/commit/e5d1a3c4c56ba1c4d07f7631bd5fbce61989eaec), main, fusion PR #27 le 2026-11-29 UTC. Arbre Git : `34c4e04e221b879f6d07fc81fce6df82fc963aa8`. Inventaire récursif non tronqué ; fichiers source, tests, manifeste, langues, workflows, README, CHANGELOG et trois guides consultés via GitHub. Les 30 commits récents, tags/releases, branches, issues et PR ouvertes ont été interrogés ; les titres et descriptions des 27 PR historiques fermées/fusionnées ont également été lus ; la totalité de chaque ancien diff et de chaque discussion Git n'a pas été relue. Les informations historiques antérieures reposent sur les entrées du changelog et les documents conservés, pas sur un historique de conversation inventé.

Sources non-Git : instructions permanentes du projet et échanges visibles de ce chat, notamment le diagnostic v0.5.5 de l'arme Test et la demande de mémoire persistante. L'intégralité du chat dédié antérieur, d'une mémoire interne asynchrone ou d'un dossier Codex local n'était pas accessible. Les règles de référence indiquées par le propriétaire sont L'Art de la guerre (chapitre armes à feu, p. 135 et suivantes), Manuel des joueurs PF1 et Pathfinder-FR ; cet audit n'est pas une nouvelle validation exhaustive de chaque règle ni des sources exactes de PF1 11.11. Aucun fichier privé, export de conversations, document de campagne ou identifiant d'authentification n'a été publié.

Pas de checkout utilisateur accessible. Le répertoire de travail distant n'expose que les fichiers commités ; une tentative de lecture Git directe dans le conteneur a échoué (résolution DNS). Les changements locaux, index, stashes, hooks locaux et fichiers non suivis sur l'ordinateur du propriétaire restent inconnus. Aucun n'a été écrasé. Refaire `git status` et `git diff` localement avant de synchroniser.

## Inventaire avant restructuration

    .github/workflows/package-release.yml
    .github/workflows/validate.yml
    CHANGELOG.md
    README.md
    docs/ACTIONUSE-DEFENSE-OVERRIDES.md
    docs/EXTERNAL-AMMO-API.md
    docs/FIREARM-DEFENSE.md
    lang/en.json
    lang/fr.json
    module.json
    package.json
    scripts/defense.js
    scripts/migration.js
    scripts/reload-core.js
    tests/defense.test.mjs
    tests/migration.test.mjs
    tests/ownership.test.mjs
    tests/reload-core.test.cjs

18 fichiers suivis ; aucune .gitignore, aucun AGENTS.md, aucun lockfile ni fichier de compilation distinct. Au début de l'audit, seule la branche main était présente, aucune issue/PR ouverte ; le nettoyage des anciennes branches avait donc déjà eu lieu depuis les échanges de novembre (qui l'a effectué n'est pas connu).

## Architecture et dépendances observées

- [module.json](../module.json) : id pf1-firearms-and-reload, version 0.5.6, Foundry minimum 13/vérifié 13.351, PF1 minimum/vérifié 11.11, lib-wrapper obligatoire (version minimale non spécifiée), entrée scripts/reload-core.js et langues en/fr.
- [package.json](../package.json) : type module, privé, version de développement npm 0.1.0-dev.0 inchangée ; aucune dépendance npm déclarée. Node 22 dans les deux workflows. Pas de transpilation, bundler ou serveur autonome.
- [reload-core.js](../scripts/reload-core.js) (~83,5 ko au commit de base) : orchestration native, persistance, UI sidebar, chargement, intégration de défense, API externes, incidents et cartes de chat. [defense.js](../scripts/defense.js) : résolution et exceptions ciblées. [migration.js](../scripts/migration.js) : copie des données historiques. Voir [ARCHITECTURE](ARCHITECTURE.md) pour les flux.
- [validate.yml](../.github/workflows/validate.yml) : npm test sur push et PR. [package-release.yml](../.github/workflows/package-release.yml) : test, archive racine module.json, artifact PR, publication expérimentale sur push main modifiant module.json ou ce workflow. GitHub Actions checkout/setup-node v4 ; ZIP contient manifeste, README, CHANGELOG, scripts et langues. Pas de tests Foundry intégrés.
- Les quatre suites couvrent migration, exclusion mutuelle PF1AE, défense et simulation native rechargement/long feu/API externe. Derniers workflows du commit de base : [Validate](https://github.com/Caelvanost/pf1-firearms-and-reload/actions/runs/46208806793) et [Package](https://github.com/Caelvanost/pf1-firearms-and-reload/actions/runs/46208806840), succès. Le ZIP v0.5.6 est publié comme prerelease ; absence de confirmation de validation en jeu.

## État fonctionnel et dette

Implémenté : réservation des chambres et déduction native unique, widget et actions Reload natives supportées, migration non destructive, incidents et état brisé/explosion, cartes interactives, consommation externe, fournisseur de défense conditionnel et exceptions par ActionUse. Partiel : création d'action pour armes atypiques/avancées, identification unifiée, portée sur cibles ambiguës, scatter, garanties multiclients, intégration de capacités via scripts. Non implémenté comme automatisation générique confirmée : ajustement de rechargement par dons/cartouches, arbitrage autoritatif multiclient, automatisation complète Quick Clear, attribution automatique de zones/sauvegardes. Voir [ROADMAP](ROADMAP.md), [KNOWN_ISSUES](KNOWN_ISSUES.md) et [REQUIREMENTS](REQUIREMENTS.md).

## Contradictions et éléments anciens

| Observation | Traitement |
| --- | --- |
| Le README d'origine ouvre sur « No release ZIP is published » et nie la création d'actions, les longs feux et explosions | Texte de preview historique, contredit par le manifeste, releases et code. Nouvelle introduction actuelle ; ancienne information conservée, balisée. |
| Le guide FIREARM-DEFENSE décrit à la fois v0.4.1/0.4.2 et l'absence de provider de v0.4.0 | L'absence concernait PF1AE 1.24.6 ; depuis v0.4.1 intégration conditionnelle avec 1.25.0, overrides documentés avec 1.25.1. Version réellement installée chez le propriétaire inconnue. |
| Anciennes notes de v0.3.3 : dégâts d'explosion uniquement manuels ; v0.3.4 ajoute le jet et les boutons | Conserver l'historique, ne pas appliquer la limitation ancienne au jet actuel. Zone/sauvegardes automatiques restent manuelles. |
| v0.5.3 et v0.5.4 étaient mal placées au bas du changelog, avec un deuxième titre | Les entrées sont réordonnées sans inventer d'historique. 0.5.3 non publiée (erreur de syntaxe), 0.5.4 publiée ; pas de tag 0.5.3 dans la liste des releases. |
| package.json 0.1.0-dev.0 vs module.json 0.5.6 | Différence réelle : module.json est la version distribuée. Ne pas changer package.json pour cette seule raison. |
| README historique mentionne un workflow tag-only futur | Workflow réel déclenché par push main sur manifeste/workflow. Le bloc de contrôle de tag est conditionnel alors qu'aucun trigger de tag n'est déclaré ; la comparaison de 'v'+m.version avec tag construit depuis m.version est tautologique. Dette à corriger séparément. |
| API externe : l'exemple historique filtre encore les noms de pistolets/mousquets | Ne pas supposer qu'il accepte un Test renommé ; filtre de l'exemple, pas restriction de l'API de consommation. Le moderniser après vérification de la classification requise. |
| v0.5.5 : un seuil positif seul ne suffit pas ; v0.5.6 : il suffit et le défaut structurel vaut 1 | Décision récente, remplacer l'ancienne règle pour les nouveaux développements. |
| Défense et rechargement ne partagent pas entièrement les critères de long feu v0.5.6 | Écart réel ; ne pas promettre une classification unifiée. Voir KI-008. |

Pas de source identifiée comme supprimable sans risque. Les guides techniques, anciens hooks, flags, branches et tests historiques ont une utilité de compatibilité ou de traçabilité. Les commentaires et sections de preview dépassés doivent être contextualisés plutôt que supprimés silencieusement. La dette principale est la taille du cœur, plusieurs classificateurs, la simulation incomplète du natif, les écritures concurrentes et l'absence de validation en monde. Toute refactorisation doit être motivée par une demande, accompagnée de tests et traitée à part.

## Contrôles de la restructuration

- 15 fichiers ajoutés, 2 fichiers existants actualisés (README et CHANGELOG), aucun fichier supprimé ; 16 blobs préexistants identiques, dont tous les scripts, tests, langues, manifestes, workflows et trois guides anglais. Le README original (hors titre remplacé) est conservé comme suffixe intégral ; toutes les lignes non vides du changelog historique sont conservées et les entrées 0.5.3/0.5.4 réordonnées.
- 160 occurrences de liens relatifs vérifiées contre l'arbre Git final, aucune cible de fichier/répertoire manquante. Blocs de code Markdown équilibrés. Contrôle statique ; les URLs externes et le rendu des diagrammes Mermaid ne sont pas un test de navigation en navigateur.
- Le résultat de la CI documentaire doit être lu sur le commit/PR correspondant ; aucun test dans Foundry n'a été exécuté pendant cette restructuration. Pas de nouvelle version du module ni de modification du ZIP existant.
