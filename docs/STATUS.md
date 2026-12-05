# État de reprise — 2026-12-06

## Référence logicielle

- Version distribuée : **0.5.6**, release expérimentale [v0.5.6](https://github.com/Caelvanost/pf1-firearms-and-reload/releases/tag/v0.5.6), publiée 2026-11-29 UTC.
- Branche de référence : main ; dernier commit logiciel au début de la restructuration [e5d1a3c](https://github.com/Caelvanost/pf1-firearms-and-reload/commit/e5d1a3c4c56ba1c4d07f7631bd5fbce61989eaec) / PR #27. Des commits documentaires peuvent suivre sans modifier la version logicielle. Vérifier HEAD à chaque reprise.
- Manifest [module.json](../module.json) v0.5.6, Foundry 13/13.351, PF1 11.11, libWrapper requis ; version libWrapper et PF1AE réellement installées inconnues.
- Au moment de l'audit avant modifications : main seule, aucune issue/PR ouverte. Pas de preuve de checkout local propre ; accès GitHub uniquement. Voir [AUDIT](AUDIT.md).

## Dernier développement significatif

v0.5.6 : reconnaissance du long feu par catégorie, balles firearm ou valeur de long feu positive ; suivi du Roll par ActionUse même hors gestion du chargement. Test utilisateur v0.5.5 : profile:null et lastReload authorized malgré gunBullet. Le correctif est publié ; **aucun retour d'essai en jeu de v0.5.6 connu**. Voir KI-007 et ADR-009.

Chantier documentaire du 6 décembre : documentation de reprise, mémoire, ADR, exigences, audit, guide de développement/tests et .gitignore créés ; 15 fichiers ajoutés et 2 fichiers existants actualisés. Le contrôle de l'arbre Git confirme que les 16 autres fichiers sont identiques au commit logiciel ; aucun code, manifeste, package, test ou workflow modifié. La documentation conserve les guides anglais historiques et contextualise les contradictions ; le ZIP de la v0.5.6 reste inchangé.

## État fonctionnel

| Domaine | Implémentation au commit logiciel | Vérification |
| --- | --- | --- |
| Reload natif, chambres, munitions, déchargement, UI, migration | Présente | Tests Node ; validation live complète non fournie (retours historiques partiels, voir TESTING) |
| Auto-création d'actions | Familles reconnues, non toutes armes avancées/spéciales | Simulée |
| Long feu, bris, explosion et chat | Présente, critères v0.5.6 | Simulée ; Test à vérifier en jeu |
| Dégâts/explosion | Jet et boutons, zone/sauvegarde arbitrées manuellement | Simulée |
| API externe | Présente ; annulation avant hook, concurrence locale | Simulée, live et multiclient à vérifier |
| Défense portée | Provider conditionnel et résolution standalone | Simulée ; PF1AE réellement installé inconnu |
| Exceptions par ActionUse/index | Présentes, locales et temporaires | Simulées ; phase réelle à vérifier |
| Scatter, spécialités, arbitrage interclients | Incomplets / reportés | Ne pas déclarer opérationnels |

## Preuves de test disponibles

Sur commit e5d1a3c, [workflow Validate](https://github.com/Caelvanost/pf1-firearms-and-reload/actions/runs/46208806793) et [Package and Publish](https://github.com/Caelvanost/pf1-firearms-and-reload/actions/runs/46208806840) : completed / success. Release v0.5.6 + ZIP exact confirmé via GitHub. Les tests Node ne valident pas à eux seuls les chemins natifs Foundry. Pour le chantier documentaire, vérifier liens, diff et identité des blobs techniques ; consulter le résultat CI de la PR documentaire sur GitHub (ne pas déduire d'un statut d'un autre commit).

## Prochaines actions / blocages

1. Installer/contrôler v0.5.6 sur une copie de monde ; reproduire Test avec d20 naturel 1 et capturer diagnostic selon [TESTING](TESTING.md).
2. Si échec : distinguer profil nul, seuil unconfigured, Roll unresolved, statut clear ou misfire sans effet ; inspecter source et phase réelle. Ne pas pousser un nouveau correctif sans ce diagnostic si possible.
3. Si succès : enregistrer version exacte, résultat du test, limites et actualiser les docs. Reprendre [ROADMAP](ROADMAP.md) selon nouvelle demande.
4. Vérifier checkout utilisateur et modifications non suivies avant toute synchronisation. Les échanges dédiés non accessibles, mémoire Codex, configuration du monde et tests live non fournis restent à compléter. Aucune tâche interrompue distincte n'a été retrouvée dans les PR/issues ouvertes de la base.

Ce fichier décrit une référence datée : lors de la prochaine session, le mettre à jour avec la nouvelle branche, HEAD logiciel, état du diff, validation exécutée et travail restant.
