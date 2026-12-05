# Exigences et critères d'acceptation

Identifiants stables pour relier décision, problème et test. « Implémenté » signifie présent dans v0.5.6, sans assertion d'acceptation en jeu. Les règles de jeu reposent sur PF1 1e ; vérifier L'Art de la guerre (armes à feu, p. 135 et suivantes) et les règles de combat du Manuel des joueurs. Les choix techniques particuliers (fallback de catégorie, etc.) ne sont pas automatiquement des règles officielles.

| ID | Besoin / comportement attendu | Critère d'acceptation | État |
| --- | --- | --- | --- |
| FR-001 | Charger par chambres, conserver la pile réelle, pas de consommation au chargement | Arme vide 0/2 -> 1/2 -> 2/2, stock inchangé ; tir natif consomme 1 et retire 1 slot | Implémenté, tests simulés |
| FR-002 | Interdire tir insuffisamment chargé ou incohérent | Aucun dé/débit natif si manque de chambres/stock, mauvais ammo ou arme explosée ; message de refus | Implémenté pour flux géré |
| FR-003 | Décharger sans déduire/rendre artificiellement du stock | Slot retiré ; stock inchangé, pas de pile fictive | Implémenté |
| FR-004 | Configuration manuelle arme personnalisée et inférence prudente | Capacité 1..100, type connu conservé même si inférence impossible, pas de chargement automatique, ambiguïté refusée | Implémenté, champs natifs à confirmer |
| FR-005 | Actions Reload/Recharger non offensives natives et UI | Pas de doublon ni renommage d'action existante ; standard pistolet primitif 1 main, full mousquet/tromblon primitif, move arbalète légère/de poing, full lourde ; fermer uniquement le sélecteur Reload, préserver Attack et options | Implémenté pour familles reconnues ; validation UI en jeu |
| FR-006 | Migration compatible sans perte | Copier schema 1 valide des acteurs monde/tokens synthétiques, conserver source, destination existante, stock et actions ; idempotent, GM autorisé | Implémenté et simulé |
| FR-007 | Long feu identifiable par catégorie native, ammo firearm ou seuil positif, indépendamment du nom | Test avec gunBullet, catégorie seule ou seuil natif seul : d20 1 déclenche si seuil 1 ; d20 2 clair ; arcs/arbalètes/frondes ordinaires exclus ; aucun flag manuel requis | Implémenté v0.5.6 ; demande confirmée, test réel en attente |
| FR-008 | Dé naturel, seuil, casse et origine | Ne jamais utiliser le total ; seuil configuré, +4 brisée ou +2 explicite pour Gun Training ; premier long feu brise et marque l'origine ; carte FR/EN persistante | Implémenté ; vérifier chemins et modificateurs natifs |
| FR-009 | Explosion primitive et dégâts | Second long feu si déjà brisée primitive -> marque explosion et bloque ; pas d'explosion évoluée ; Item conservé, HP 0 non magique, HP magique conservés ; jet natif une fois si vérifié, Réflexes DD12, boutons dégâts complets/moitié, pas de dégâts auto sans décision | Implémenté partiellement ; zone et résolution sauvegarde manuelles |
| FR-010 | Consommation externe, indépendante du tir | Préflight synchrone sans écriture ; slot + stock exact (abondant inchangé), permissions, clé unique, répétition même clé/count sans débit ; refus vide/explosé/ambigu ; compensation ou réconciliation | Implémenté expérimental ; limites interclients |
| FR-011 | Défense de contact selon catégorie et portée | Primitive contact 1 incrément/max 5 ; évoluée contact 5/max 10 ; au-delà contact CA normale ; hors max, données absentes ou scatter indéterminé -> manual ; aucune pénalité doublée | Implémenté avec provider PF1AE conditionnel |
| FR-012 | Exception temporaire de défense | Préparation exacte ActionUse/index avant dé, une attaque sans fuite, respect portée max et Contact natif, annulation/expiration, aucune ressource consommée | Implémenté expérimental ; timing réel à vérifier |
| FR-013 | Pas de classe spécifique dans PF1FR | Aucun calcul d'audace, talent, prérequis de capacité ; APIs génériques, appelant gère validation et effets | Architecture acceptée |
| FR-014 | Support des Script Calls natifs | Exemples complets par catégorie Utilisation/Après Utilisation/Basculer ; ne pas promettre annulation retroactive ; identifier ActionUse exacte | APIs partiellement intégrées, script concret à valider |
| FR-015 | Économie d'action et spécialités | Dons Rechargement rapide, cartouches alchimiques, chargeurs répétition/armes atypiques : respecter règles PF1, ne pas inventer de temps | Reporté dans historique ; pas d'automatisation complète |
| FR-016 | Réparation spécifique long feu / Quick Clear | Distinguer flag origine de bris ordinaire ; effet de capacité via script, pas réparer une explosion avec un flag mal ciblé | Préparation par flags/API, automatisation non établie |

## Contraintes non fonctionnelles

| ID | Exigence / critère |
| --- | --- |
| NF-001 | Foundry VTT 13, cible 13.351, PF1 11.11 ; libWrapper requis. Pas de dépendance à PF1AE pour reload lorsque PF1AE est absent ; bloquer ancien moteur concurrent. |
| NF-002 | Conserver API et flags publiés, scripts existants, hooks legacy ; changement incompatible documenté et migration/validation explicites. |
| NF-003 | Ne pas inventer Roll, ammo, distance, cible, phase native, catégorie ou formule ; inconnu -> refus/diagnostic quand nécessaire. Le défaut 1/early de v0.5.6 est une exception de classification documentée à examiner, pas une valeur universelle PF1. |
| NF-004 | Localisation français/anglais, UI dans sidebar sous Solidité/Hardness, étiquettes natives Reload, notices long feu persistantes ; respecter confidentialité du rollMode et échappement HTML. |
| NF-005 | Opérations locales sérialisées, aucune promesse d'atomicité multiclient ; idempotence externalOps limitée à 32 clés, réconciliation signalée. Aucune cible de latence chiffrée établie ; éviter scans répétés et hooks dupliqués, mesurer avant optimisation. |
| NF-006 | Tests de régression et test réel ciblé avant de qualifier stable ; preuves distinctes. Maintenir les données sources, pas de suppression irréversible automatique d'Item. |
| NF-007 | Publication distribuable : module.json et ZIP versionnés cohérents, release, contrôle CI et package ; documentation-only sans changement de version logicielle, à signaler. |
| NF-008 | Protocole AGENTS, mémoire versionnée, liens relatifs, sécurité Git, protection secrets/données locales, pas de modifications hors sujet. |
| NF-009 | Fournir script intégral prêt à copier-coller quand demandé, avec contexte/phase et limites. |
| NF-010 | Préserver le comportement PF1 natif (déduction, options, actions offensives, application dégâts/sauvegardes) et le périmètre du module. |

Le seuil par défaut de 1 lorsqu'aucune valeur positive n'est trouvée et la classification early par défaut sont les décisions d'implémentation de v0.5.6 (ADR-009), et non une exigence utilisateur distincte. Un retour sur une arme atypique doit être traité comme une vérification de règle, pas une raison de généraliser sans preuve.
