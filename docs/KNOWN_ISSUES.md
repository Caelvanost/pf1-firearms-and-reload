# Problèmes connus et régressions historiques

Gravité : critique = risque de corruption/perte ; haute = automatisation principale fausse/inutilisable ; moyenne = cas particulier/intégration/limitation ; faible = dette documentaire/outillage. « Corrigé code/CI » ne veut pas dire confirmé en jeu. Les références datées sont celles du Git consulté ; détails additionnels dans [DECISIONS](DECISIONS.md) et [TESTING](TESTING.md).

## KI-001 — Concurrence et réconciliation (ouverte, haute)
- Symptôme : deux clients peuvent débiter la même pile/retirer les mêmes slots ; écriture native déjà effectuée avec état de chambre divergent ; un rejet Promise peut masquer une écriture acceptée.
- Reproduction : lancer reload/tir/consumeAmmo en parallèle depuis deux clients ou interrompre une mise à jour Item ; stock ou slots incohérents.
- Attendu : aucun double débit ni retrait arbitraire, anomalie signalée. Observé : protections locales et compensation best-effort, aucune atomicité inter-Item/interclient garantie.
- Cause : documents distincts et absence d'arbitre distribué ; RL_BUSY, RL_FIRING et clés locales ne sont pas partagés entre clients.
- Contournement : un seul client propriétaire agit ; inspecter pile native et slots, réparer manuellement avant de retirer externalAmmoNeedsReconciliation ; ne pas effacer le flag pour relancer aveuglément.
- Réf. : [reload-core.js](../scripts/reload-core.js), [EXTERNAL-AMMO-API](EXTERNAL-AMMO-API.md). Tentatives historiques : verrous, clés 32, read-back/compensation, commit 85ec306. Proposition d'arbitrage dans ROADMAP.

## KI-002 — Ancien moteur PF1AE concurrent (protection implémentée, haute)
- Repro : activer PF1AE contenant scripts/reload-core.js avec PF1FR.
- Attendu : un seul moteur ; observé : rlAllowed refuse et affiche erreur GM persistante ; ancien moteur potentiellement encore actif.
- Cause : extraction/migration depuis PF1AE 1.24.5. Ne pas définir reloadDelegated à la main.
- Contournement : désactiver/mettre à jour PF1AE vers adapter réel ; sauvegarde préalable. [ownership.test](../tests/ownership.test.mjs), ADR-001.

## KI-003 — Dialogues et actions Reload natives (corrigé code/CI, validation réelle partielle)
- Repro : clic Reload depuis fiche PF1, sélection dans ActionSelector ApplicationV2 ; ancien appel Item.use seul ne suffisait pas. Création d'action pouvait lever « e.map is not a function ».
- Attendu : action non offensive unique, pas de popup de configuration superflu ; ne pas fermer les autres fenêtres ni affecter Attack.
- Causes historiques : ItemAction.parent, Action.create exige tableau, registre Foundry 13 et DOM du sélecteur ; tentative Item.use seul puis wrapper d'Action seul insuffisantes.
- Correctifs v0.1.1–0.2.7, création et libWrapper v0.4.3 ; mocks reproduisent chemins/fermeture. La [PR #12](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/12) rapporte que Reload et tir fonctionnaient déjà en jeu en v0.2.6, mais que le sélecteur restait ouvert. Tester les variantes réelles ; conserver actions manuelles. [CHANGELOG](../CHANGELOG.md), [reload-core.test](../tests/reload-core.test.cjs).

## KI-004 — Avertissement de libWrapper (corrigé code/CI)
- Repro : ancien patch de ItemPF.prototype.use ; libWrapper signale wrapping non libWrapper.
- Attendu : chaînage compatible, pas de patch direct du prototype.
- v0.4.3 : WRAPPER/MIXED, enregistrement par propriétaire, warning si libWrapper absent. Contrôler absence d'alerte dans monde. [reload-core.js](../scripts/reload-core.js), ADR-003.

## KI-005 — TypeError null.ammo sur Reload (corrigé code/CI, haute)
- Repro : ActionSelector choisit Reload non offensif avec entrée shared.attacks hasAmmo sans ChatAttack ; generateChatAttacks dereference null.ammo.
- Attendu : Reload normal, jamais de suppression de données d'ammo d'une action de tir.
- Cause PF1 11.11 : données transitoires non offensives contenant ammo ; v0.5.2 nettoie uniquement le cas exact. [PR #25](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/25), [reload-core.test](../tests/reload-core.test.cjs). Retester live.

## KI-006 — Configuration manuelle d'une arme atypique et régression des tests (corrigé code/CI)
- Repro : arme nom personnalisé, capacity non inférable, ammoType natif présent ; message « Capacité ou type de munition introuvable automatiquement ».
- Attendu : le type reste accessible, le MJ peut saisir la capacité ; auto-initialisation seulement si action/stock valides.
- v0.5.3 lit system.ammo.capacity et conserve le type natif ; sa publication a échoué à cause d'une collision de déclaration savedName dans les tests. v0.5.4 isole la portée lexicale. Ne pas modifier le moteur pour corriger une collision de test. Champ réel de capacité en jeu à confirmer. [CHANGELOG](../CHANGELOG.md), ADR-008.

## KI-007 — Long feu de l'arme Test (corrigé code/CI v0.5.6, haute ; confirmation en jeu ouverte)
- Repro utilisateur en v0.5.5 : arme « Test » de type weapon, ammoType gunBullet, schema 1, capacité 1, tir Attack autorisé ; sur d20 naturel 1, ni long feu ni chat. Console : profile:null, lastMisfire:null, lastReload.status:authorized/managed:true.
- Attendu : une catégorie firearm, une balle firearm ou un champ de long feu positif suffit ; seuil 1 -> long feu naturel 1, carte persistante, system.broken et origine misfire.
- Cause : rlMisfireProfile n'identifiait que nom/propriétés/flag ; chemin post-use strictement lié RL_SHOTS. v0.5.5 avait réparé les textes et certains noms personnalisés mais pas cette configuration.
- Correction : v0.5.6 classification OR, champs natifs, fallback 1 sur preuve structurelle, capture d20 par ActionUse hors rechargement. PR #27 ; tests positifs et négatifs, CI + ZIP réussis. Aucun retour utilisateur après installation disponible.
- Contournement ancien : flag firearmCategory early et misfireRange 1 (uniquement si vérifié par MJ), ne plus l'exiger pour Test. En cas d'échec vérifier profil, source, dernier diagnostic, Roll natif ; ne pas forcer d20 ni modifier les flags sans diagnostic. [TESTING](TESTING.md), ADR-009.

## KI-008 — Classificateurs distincts et seuil/catégorie par défaut (ouverte, moyenne à haute)
- Repro : Test reconnu par misfire grâce à gunBullet mais defense.classify ne connaît pas la catégorie ; rlReloadProfile se base encore sur les familles nommées.
- Attendu : comportements cohérents pour une arme personnalisée sans inventer sa catégorie ou le coût d'action. Observé : critères indépendants ; pas de classificateur commun. Une arme firearm atypique non classée peut être early par défaut dans misfire mais unknown dans défense ; advanced peut être mal classée et donc explosion indue. Un seuil natif 0 ou invalide peut basculer au défaut 1 si autre preuve structurelle ; une valeur dérivée de current.misfire peut déjà comporter des modificateurs selon PF1 (non vérifié).
- Causes : évolutions incrémentales et absence de modèle PF1 exact validé dans ce chantier. Les docs d'API externe contiennent encore un filtre par noms dans l'exemple.
- Contournement : qualifier explicitement la catégorie réellement vérifiée ; exclure via firearmCategory other si nécessaire ; examiner source et données PF1 réelles. Ne pas donner un flag early par défaut comme remède universel.
- Solution proposée : classifier commun avec résultats catégorie/inconnu, distinguer valeur native brute vs effective/0 et spécialités ; discussion et tests d'acceptation avant changement de règle. [defense.js](../scripts/defense.js), [reload-core.js](../scripts/reload-core.js), ADR-009.

## KI-009 — Scatter, cibles et overrides (ouverte, moyenne)
- Repro : une action de dispersion produit plusieurs jets ou PF1AE ne sait pas associer Roll et cible ; plusieurs usages simultanés identiques.
- Attendu : ne pas appliquer le long feu/explosion ou l'override au mauvais tir. Observé : unresolved/manual lorsque non vérifié ; pas de groupement scatter exhaustif.
- Contournement : adjudication GM, relever ActionUse/index/tokens réels, ne pas deviner. Overrides en mémoire expirent après 120 s et ne traversent pas F5. Contact natif prioritaire ; laisser décoché pour dynamique.
- Réf. : [FIREARM-DEFENSE](FIREARM-DEFENSE.md), [ACTIONUSE-DEFENSE-OVERRIDES](ACTIONUSE-DEFENSE-OVERRIDES.md), [defense.test](../tests/defense.test.mjs).

## KI-010 — Réparation, spécialités, explosion et validation de phase (ouverte, moyenne)
- Repro : Quick Clear, Rapid Reload, cartouches spéciales, arme à répétition/évoluée, capacité externe qui s'exécute après pf1PreActionUse.
- Attendu : règles exactes et aucun coût/inventaire double ; zone/sauvegardes correctement arbitrées.
- Observé : pas d'ajustement exhaustif des spécialités, pas de garantie que Script Call précède le hook ; carte d'explosion exige sélection/ciblage et choix GM ; pas d'auto-zone. Les scripts Quick Clear réels ne sont pas disponibles.
- Contournement : gérer manuellement les règles non implémentées ; garder ressources de classe côté appelant ; ne pas prétendre avoir annulé une action après le hook. [EXTERNAL-AMMO-API](EXTERNAL-AMMO-API.md), [ROADMAP](ROADMAP.md).

## KI-011 — Outillage et documentation historique (ouverte partiellement, faible)
- README preview obsolète, guide de défense mêle versions, changelog 0.5.3/4 désordonné, package.json version dev, workflow de tag non déclenché et contrôle partiellement tautologique ; voir [AUDIT](AUDIT.md).
- Correction documentaire : introduction actuelle et mémoire, ordre changelog, conservation des archives ; aucune modification de code/workflow pour ce chantier. Le ZIP de release ne contient pas docs/ ; dépôt complet requis pour la passation. Ne pas republier un même ZIP pour une simple préférence documentaire. Proposition : garde release immuable et vérification automatisée des liens/manifest à traiter séparément.

## KI-013 — D20 absent du format chatAttacks v0.3.0 (corrigé code/CI, haute)
- Repro historique en jeu : arme double canon, diagnostic unresolved en v0.3.0, Roll évalué absent de l'emplacement attendu dans chatAttacks. Source : [PR #14](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/14).
- Attendu : inspecter le vrai d20, jamais le total. v0.3.1 introduit le hook pf1AttackRoll(action, roll, context), capture par UUID pendant tir autorisé, nettoyage et repli prudent ; v0.5.6 ajoute le contexte ActionUse. Retester en jeu sur les formats actuels ; ne pas réintroduire le parseur chat seul.
- Fichiers : [reload-core.js](../scripts/reload-core.js), [reload-core.test](../tests/reload-core.test.cjs), ADR-004/009.

## KI-012 — Données locales et validation live indisponibles (ouverte, haute pour qualification stable)
- Le checkout, l'historique complet de conversations/Codex et l'instance Foundry du propriétaire n'étaient pas accessibles. Les preuves de CI ne couvrent que les mocks et l'emballage.
- Attendu : reproduction réelles ciblées dans une copie du monde, relevé versions/chemins natifs et état local avant synchronisation.
- Contournement : utiliser [HANDOVER](HANDOVER.md) et la matrice [TESTING](TESTING.md), compléter par des retours datés sans publier de données privées.
