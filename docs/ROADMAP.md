# Feuille de route

Cette liste distingue demande explicite (D), choix accepté (A), dette identifiée (T), proposition non validée (P) et travaux reportés historiquement (R). Les priorités suivantes sont des recommandations de reprise, non un engagement à réaliser sans demande.

| ID | Horizon/priorité | Origine | Travail | Validation / dépendances |
| --- | --- | --- | --- | --- |
| RM-001 | Immédiat P0 | D/A | Vérifier le correctif v0.5.6 en jeu sur Test | Foundry 13.351/PF1 11.11, ammo gunBullet et d20 1 ; profil non nul, broken, flag, chat, consommation unique. Demander retour réel, pas une nouvelle version par défaut. |
| RM-002 | Immédiat P0 | D | Maintenir la mémoire pérenne et la passation | AGENTS, STATUS, HANDOVER, docs pertinentes à chaque tâche ; dépôt seul suffisant ; preuves et lacunes déclarées. |
| RM-003 | Court P1 | T/P | Vérifier champs PF1 natifs, distinction early/advanced, seuil 0 et modificateurs | Obtenir schéma PF1 11.11 / captures assainies ; couvrir cas nom personnalisé, valeurs natives et cas avancés. Dépend RM-001 ; KI-008. |
| RM-004 | Court P1 | P | Unifier les critères de classification entre long feu, défense et chargement sans changer leur périmètre métier | Catégorie inconnue distincte de firearm reconnu ; test des familles, aucun faux positif/effet destructeur. Valider approche avec propriétaire ; dépend RM-003. |
| RM-005 | Court P1 | T | Valider intégration live de Reload, wrapper, provider PF1AE et phases Script Call | Matrice TESTING, UI ApplicationV2, actions natives, metric/imperial, multi-canons, hooks avant/après ; version PF1AE réelle à relever. |
| RM-006 | Moyen P1 | T/P | Étudier arbitrage multiclient et récupération des opérations | Conception séparée (single-writer/GM possible), test deux clients, compensation/échec sans double déduction. Ne pas prétendre garantie actuelle ; dépend des API existantes. |
| RM-007 | Moyen P2 | R | Groupement de scatter, chargeurs/spécialités et économie de rechargement (Rapid Reload/cartouches) | Règles PF1 validées et données natives précises ; vérifier catégorie/phase, tests négatifs. Les capacités et coûts spécifiques restent externes. |
| RM-008 | Moyen P2 | R/P | Quick Clear / exemples d'usage des APIs, moderniser filtre de l'exemple Utility | Exemples complets avec flag origine, vérification vraie réparation/explosion, prérequis côté appelant ; ne pas supposer phases ni classe. |
| RM-009 | Moyen P2 | P | UI traduite pour catégorie/portée et diagnostic plus explicite des armes non reconnues | Ne pas ajouter des options de world-setting non demandées ; valider UX. |
| RM-010 | Long P2 | T/P | CI : validation de liens, vérification stricte de tag/ZIP immuable, éventuellement découpage du cœur | Tests sur PR, archive inchangée à version identique, version bump explicite. Refactoriser uniquement si bénéfice démontré ; pas de déplacement arbitraire. |
| RM-011 | Long P3 | P | Étendre validation en monde et envisager release non expérimentale | Retours jeu datés, migrations et régressions sur copie du monde, validation des versions installées ; décision explicite du propriétaire. |

## Approches abandonnées/rejetées

Double moteur de rechargement, déduction au Reload puis au tir, patch direct prototype.use, fabrication d'un ID de Roll/total, réparation générique de tout bris, déduction d'une ressource de classe dans PF1FR et suppression automatique de l'Item explosé. Raisons et remplacements dans [DECISIONS](DECISIONS.md). Aucun travail n'est déclaré terminé uniquement parce qu'il figure ici ; statut réel dans [STATUS](STATUS.md).

## Travaux interrompus ou non retrouvés

Aucune PR/issue ouverte au moment de l'audit ; aucune branche distante autre que main avant le chantier. Les discussions Codex/ChatGPT non disponibles peuvent contenir des tâches supplémentaires : ne pas les inventer. Ajouter une demande nouvelle avec provenance et critères d'acceptation.
