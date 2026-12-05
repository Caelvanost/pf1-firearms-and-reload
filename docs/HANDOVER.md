# Passation à un nouvel agent — 2026-12-06

Tu n'as pas besoin du compte ChatGPT précédent ni du cache Codex pour reprendre le contexte connu. Commence par [AGENTS](../AGENTS.md), [STATUS](STATUS.md) et [INDEX](INDEX.md). Puis lis MEMORY/REQUIREMENTS/DECISIONS/KNOWN_ISSUES en fonction de la tâche. Cette page ne remplace pas ces sources.

## Contexte essentiel

PF1 Firearms & Reload est un module Foundry VTT 13 (13.351) / PF1 11.11, extrait de PF1 Automation Engine, distribué en v0.5.6 expérimentale. Le dernier changement fonctionnel est [PR #27](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/27), commit logiciel e5d1a3c. L'architecture source est conservée ; les commits documentaires suivants ne changent pas la version. PF1FR est propriétaire des règles d'arme ; PF1AE, facultatif, reste propriétaire de la résolution générique et doit déléguer l'ancien reload. libWrapper requis. La mémoire versionnée est maintenant dans docs/.

Le point critique à retenir : **ne jamais débiter l'inventaire au Reload**. Les slots réservent, PF1 déduit au tir ; le post-use supprime les slots autorisés. L'API externe est le cas spécifique où PF1FR déduit lui-même stock + slot sans tirer. Aucun verrou distribué promis. Ne pas toucher à l'audace ni à des coûts de capacité dans le moteur. Les flags legacy sont conservés pour une migration sûre.

## Dernier problème concret

Le joueur a signalé un d20 naturel de 1 sans long feu en v0.5.5 sur une arme nommée « Test ». Sa console montrait type weapon, capacité 1, ammoType gunBullet, profil null, dernier tir authorized/managed:true. Ce n'était pas la preuve d'une erreur de détection du dé : l'identification excluait l'arme du pipeline avant même l'inspection.

v0.5.6 reconnaît catégorie firearm, balles spécifiques **ou** champ natif positif ; capture les Rolls par ActionUse même hors gestion des chambres. La CI et la release ZIP sont confirmées. La validation live après installation n'a pas été fournie ; ne pas affirmer que le problème est réglé chez le joueur, ni réintroduire l'obligation de nom/flags. Un défaut de seuil 1 sur preuve structurelle et la catégorie early en absence d'indice advanced sont documentés, pas universels pour toutes les armes. Voir [KI-007/KI-008](KNOWN_ISSUES.md) et [ADR-009](DECISIONS.md).

## Reprise opérationnelle

1. Vérifier l'état réel du dépôt, branche et HEAD, fichiers non suivis, diff local/index ; ne rien réinitialiser. Au départ du chantier documentaire, main seule, aucun PR/issue ouvert, mais checkout propriétaire inaccessible. Si tu as seulement GitHub, signale que les modifications locales ne sont pas visibles.
2. Si le prochain message rapporte un bug de long feu, vérifier v0.5.6 installée, reproduire MT-006 et exécuter le diagnostic de [DEVELOPMENT](DEVELOPMENT.md). Si profil null, examiner metadata/ammoType/valeur brute ; si unresolved, capture d20/ActionUse ; si misfire sans effet, permissions et logs. Ne pas changer simultanément reload, défense et explosion sans preuve.
3. Si test réussi, inscrire le retour live avec versions et commit dans STATUS/KNOWN_ISSUES/TESTING. Si autre demande, suivre la matrice exigences/ADR et le backlog de [ROADMAP](ROADMAP.md) au lieu de choisir arbitrairement un refactoring.
4. Avant édition du code, lire [ARCHITECTURE](ARCHITECTURE.md), source exacte et suites concernées. Pour capacité externe ou exception de CA, lire [EXTERNAL-AMMO-API](EXTERNAL-AMMO-API.md) ou [ACTIONUSE-DEFENSE-OVERRIDES](ACTIONUSE-DEFENSE-OVERRIDES.md) en entier. Décrire catégorie de Script Call et fournir le code complet.
5. Avant publication, npm test sur Node 22, diff, tests live ciblés si disponibles ; release/manifeste/ZIP si changement distribuable, état Git autorisé. Doc-only : ne pas changer version ni asset.
6. Fin de session : suivre AGENTS, actualiser STATUS et cette page, mémoire/ADR/issues/roadmap/specs concernées. Livrer bilan et limitations, pas une promesse de travail ultérieur.

## Risques à ne pas oublier

- Ancien PF1AE non délégué : double moteur dangereux, garde prévue. Ne pas contourner.
- LibWrapper et ActionSelector PF1/Foundry versionnés ; ne pas monkey-patcher le prototype natif ou fermer toutes les fenêtres. Action.create accepte un tableau et ItemAction.parent est la référence native.
- D20 actif vérifié, pas total ; scatter/identités ambiguës -> manuel. Les anciens exemples de docs et code ne doivent pas être lus comme promesse de prise en charge exhaustive.
- Consommation externe : ordre inventaire/chambre, idempotence limitée, rollback best-effort et réconciliation ; un Script Call trop tardif ne peut pas annuler l'action native. Contact natif PF1AE prioritaire ; ne pas changer les flags de défense persistants pour une attaque.
- Classification misfire/reload/defense distincte ; catégorie primitive implicite peut être risquée pour une arme avancée personnalisée. Vérifier règles/metadata avant un changement destructeur.
- Les tests actuels sont Node/VM, non des tests en Foundry réel. Pas de confirmation de phase Script Call, instance, multi-client ou spécialités non fournies.

## Informations potentiellement manquantes

Le chat dédié complet, la mémoire interne ou locale de Codex, les scripts/capacités réellement installés, l'état du checkout utilisateur, les versions exactes des plugins et les validations réelles ne sont pas disponibles dans la reconstruction initiale. Compléter uniquement via sources authentiques, avec provenance, sans exporter les conversations ou données privées. Les sources, inventaire et contradictions sont dans [AUDIT](AUDIT.md).

Si une nouvelle connaissance durable change une hypothèse, enregistrer l'ancien choix et son remplacement plutôt que de réécrire l'histoire.
