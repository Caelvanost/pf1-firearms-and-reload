# Stratégie de validation

La réussite des mocks Node et du packaging prouve seulement ce qui a été exécuté. Les versions cibles et API réelles doivent être validées sur une copie de monde Foundry. Pas de qualification « stable » sur CI seule.

## Automatisé

Depuis la racine avec Node 22 :

    npm test
    node --test tests/migration.test.mjs tests/ownership.test.mjs tests/defense.test.mjs
    node tests/reload-core.test.cjs
    git diff --check

| Suite | Couverture observée |
| --- | --- |
| [migration.test.mjs](../tests/migration.test.mjs) | copie chargée 2/2, non-écrasement, invalide, acteur synthétique, joueur non GM |
| [ownership.test.mjs](../tests/ownership.test.mjs) | ancien PF1AE actif, garde de propriété et manifeste |
| [defense.test.mjs](../tests/defense.test.mjs) | limites early/advanced, unités/tolérance, metadata, incertitude, overrides et annulation, provider et cellules, indices/targets distincts, droits, late preparation, F5 |
| [reload-core.test.cjs](../tests/reload-core.test.cjs) | simulation PF1 ActionUse, hooks, libWrapper, stock/chambres/réconciliation, UI, choix munitions, actions/selector, null.ammo, capacité manuelle, consommation externe/clé/compensation, long feu, dé naturel, bris/explosion, chat, arme sans Reload |

Le harnais CJS lit reload-core.js en supprimant les imports et l'exécute dans un VM avec stubs PF1/Foundry. Il ne valide pas les modèles réels, les DOM effectifs de toutes fiches ni les garanties multi-utilisateurs. Les deux workflows utilisent npm test. Sur commit [e5d1a3c](https://github.com/Caelvanost/pf1-firearms-and-reload/commit/e5d1a3c4c56ba1c4d07f7631bd5fbce61989eaec), [Validate](https://github.com/Caelvanost/pf1-firearms-and-reload/actions/runs/46208806793) et [Package](https://github.com/Caelvanost/pf1-firearms-and-reload/actions/runs/46208806840) ont conclu success ; release v0.5.6 publiée. Ne pas attribuer ces résultats à un autre commit. Le chantier documentaire ne lance aucun test local dans Foundry ; le statut CI de sa PR est à consulter séparément.

## Retours live historiques, distincts des tests actuels

Les descriptions de PR sont les seules preuves retrouvées de certains essais en jeu antérieurs : [#10](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/10) signale le popup malgré wrapper et la macro directe fonctionnelle ; [#11](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/11) rapporte une trace DOM réelle ; [#12](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/12) indique Reload/tir fonctionnels en v0.2.6 avec sélecteur non fermé ; [#14](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/14) rapporte d20 unresolved v0.3.0 ; [#25](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/25) rapporte le null.ammo utilisateur. Le diagnostic direct v0.5.5 est consigné dans KI-007. Aucun de ces retours ne valide l'ensemble des régressions de v0.5.6 en jeu.

## Matrice manuelle à effectuer (aucun de ces scénarios n'est déclaré réussi dans cet audit)

Préparation : sauvegarde, copie de monde, noter versions Foundry/PF1/PF1FR/libWrapper/PF1AE, client GM/joueur propriétaire, versions et configuration d'arme. Relever les messages chat, état d'inventaire, slots, flags et diagnostics avant/après. Attendre un dé naturel voulu ou utiliser une méthode de test contrôlée du système déjà validée ; ne pas modifier le module en production pour forcer un dé.

| ID | Scénario et résultat attendu | Exigence |
| --- | --- | --- |
| MT-001 | Arme 2 chambres et stock suffisant : 0→1→2 sans débit ; tir simple puis double si possible, débit native exactement au nombre de cartouches, slots concordants ; tir vide refusé, pas de chat offensif/débit. | FR-001/002/003 |
| MT-002 | Munition abondante, pile supprimée, stock insuffisant, default invalide, deux armes réservant même pile, legacy explicitement lié : comportement sûr, pas de quantité inventée. | FR-001/010 |
| MT-003 | Arbalète légère/lourde, pistolet/mousquet, nom atypique : actions natives existantes préservées, nouvelle action Reload unique et coût de base, configuration manuelle capacité sans nom. | FR-004/005 |
| MT-004 | Clic Reload sur fiche, ActionSelector V2, feat Reload non ambigu/ambigu, rollMode, fenêtre non concernée et normal Attack. Pas de null.ammo ni alerte libWrapper ; aucun doublon. | FR-005/NF-004 |
| MT-005 | Migration sur copie : weapon ancien chargé, destination déjà présente, acteur synthétique, état invalide, rerun ; flags et inventaire source conservés. | FR-006 |
| MT-006 | **Test prioritaire** : arme « Test », ammo gunBullet, capacité 1 et seuil réel 1 ; v0.5.6 profile non nul ; Reload, tir naturel 1 (total différent), carte FR, system.broken et misfire true, un seul débit ; arme intacte distincte d'explosée. Sur arme fraîche, naturel 2 clair. | FR-007/008 |
| MT-007 | Critères indépendants catégorie native seule, balle seule, champ positif seul, flag other, arc/flèche, arbalète/carreau, fronde/bille, seuil 2/3, valeur 0 et classe atypique : vérifier comportement implémenté et règles attendues. Relever champs natifs bruts, pas seulement total. | FR-007/NF-003 |
| MT-008 | Arme brisée (origine long feu ou dégâts), +4 ou +2 explicitement vérifié, second long feu primitive, avancée sans explosion, magique/non magique ; Item conservé, HP et blocage corrects. Tester sur copie, pas sur équipement réel de campagne. | FR-008/009 |
| MT-009 | Carte explosion : jet unique, DD12 Reflex, dégâts complets/moitié avec sélection/ciblage et contrôle de doublon ; formule inconnue -> message manuel. Pas de choix auto de zone. | FR-009 |
| MT-010 | Scatter multijets, d20 ambigu, cible manquante : pas d'incident inventé ; observer diagnostic unresolved/manual. | FR-008/011 |
| MT-011 | PF1AE absent, legacy présent et version compatible : garde/absence provider ou inscription priorité 100 ; mesure contact/max aux limites en mètres/pieds, scènes/tokens tailles différentes, Contact natif et auto ; pas de double pénalité. | NF-001/FR-011 |
| MT-012 | Overrides pré-roll, deux indices, deux acteurs/cibles, annulation, F5, expiration, phase tardive ; refus hors portée et index inconnu. | FR-012/014 |
| MT-013 | API externe 2→1→0, même clé et count, clé différente, count divergent, abondant, brisé non explosé, explosé, stock insuffisant, compensation, F5. Aucun appel de tir. | FR-010 |
| MT-014 | Utilisation d'une capacité non offensive (coût natif ammo nul) : préflight avant effets, timing pf1PreActionUse, refus tardif sans fausse annulation ; Après Utilisation/Basculer vérifiés selon besoin. | FR-013/014 |
| MT-015 | Deux clients / deux GMs / écritures interrompues : mesurer risque résiduel, ne pas exiger une garantie déjà inexistante. Reconciliation et récupération manuelle contrôlées. | NF-005 |
| MT-016 | Traductions FR/EN, nom avec caractères HTML, affichage/rollMode et sécurité des boutons ; aucun log privé publié. | NF-004 |

### Diagnostic du test MT-006

Utiliser le script complet de [DEVELOPMENT](DEVELOPMENT.md). Confirmer dans l'objet réel le type, les champs native ammo/misfire, le nom de l'action et si elle a hasAttack=true et actionType rwak. Le diagnostic historique v0.5.5 contenait profile:null/lastMisfire:null et lastReload authorized ; le correctif cible ces critères, pas un d20 forcé. Si la v0.5.6 est installée et profile toujours nul, relever les valeurs réellement exposées ; si unresolved, examiner le pf1AttackRoll et ActionUse sans modifier le total. Si misfire mais état inchangé, examiner permissions et erreurs de mise à jour. Pour une arme primitive réellement vérifiée, une seconde casse peut produire une explosion ; utiliser un objet de test, pas une arme de campagne.

## Contrôle avant publication

1. Diff ciblé, pas de données locales/secrets, liens et JSON valides ; docs et critères d'acceptation mis à jour.
2. npm test + CI sur le bon commit ; pour nouveau comportement, un test positif et négatif qui aurait échoué avant. Si possible test live ciblé. En l'absence de live, garder le statut expérimental et déclarer la limite.
3. Si release distribuable : version manifeste, tag/URL/ZIP cohérents, module.json racine, contenus scripts/lang, aucun test/secrets dans ZIP ; vérifier asset réellement publié. Doc-only : ne pas déclencher une nouvelle release ni changer le package distribué.
4. Enregistrer résultat, versions, commit, environnement, scénario et anomalies dans STATUS/KNOWN_ISSUES. Exemple : « MT-006, date, v0.5.6, Foundry..., PF1..., joueur OWNER, naturel 1, profil..., résultat..., preuve assainie ». Une réussite de test automatisé ne remplace jamais ce compte rendu.
