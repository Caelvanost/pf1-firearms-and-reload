# Registre des décisions (ADR)

Les dates ci-dessous sont celles des releases/commits lorsque disponibles (UTC, voir [CHANGELOG](../CHANGELOG.md) et [AUDIT](AUDIT.md)), pas nécessairement la date de la discussion d'origine. Le statut « acceptée » signifie décision utilisateur explicite ou architecture effectivement adoptée et documentée ; il ne signifie pas validation en jeu. Lorsqu'une motivation antérieure n'est pas documentée, elle est laissée inconnue. Ne pas supprimer un ADR remplacé.

## ADR-001 — Extraction et propriétaire unique du chargement
- Date : au plus tard 2026-11-12 (v0.1.x). Statut : acceptée.
- Contexte/problème : extraction de PF1AE v1.24.5 ; risque de deux moteurs pour la même action.
- Décision : PF1FR gère les armes, PF1AE l'automatisation générique ; contrôle rlAllowed et adapter PF1AE. Le module activé fonctionne sans paramètre reloadEnabled.
- Justification : éviter deux déductions/écritures ; conserver un seul propriétaire de la responsabilité. Alternative rejetée : laisser les deux reload-core actifs ou fabriquer reloadDelegated. Le choix d'extraction est documenté, les débats initiaux ne sont pas accessibles.
- Conséquences : module autonome ; ancienne installation PF1AE incompatible bloquée ; événements historiques relayés.
- Références : [README](../README.md), [reload-core.js](../scripts/reload-core.js), [ownership.test](../tests/ownership.test.mjs).

## ADR-002 — Modèle B et migration non destructive
- Date : au plus tard 2026-11-12. Statut : acceptée.
- Contexte : armes et piles déjà présentes dans le monde ; quantités PF1 natives.
- Décision : slots réservés, retrait physique au tir par PF1, pas au Reload ; copier schema 1 du namespace historique sans écraser ni effacer. Retenir Item et IDs réels, propriété et contrôle de cohérence.
- Justification : empêcher la double consommation, permettre rollback et migration sans perte. Alternative rejetée : supprimer les flags anciens ou débiter au chargement et au tir.
- Conséquences : lock local nécessaire, dette de concurrence distribuée. Réconciliation sur divergence, pas de remboursement arbitraire.
- Références : [migration.js](../scripts/migration.js), [reload-core.js](../scripts/reload-core.js), [TESTING](TESTING.md).

## ADR-003 — Actions et UI natives ciblées, sans monkey patch de prototype
- Date : v0.1.x–v0.2.x (2026-11-12), complétée v0.4.3 (2026-11-14). Statut : acceptée.
- Problème : popups Reload, chemins PF1 d'ItemAction et ActionSelector ; alerte libWrapper.
- Décision : action non offensive native Reload, reconnaître Recharger existant, créer via tableau Action.create, skipDialog seulement pour rechargement identifié, fermeture du sélecteur ciblé. libWrapper WRAPPER/MIXED pour méthodes natives ; wrappers d'instance ActionUse ciblés.
- Alternative insuffisante/remplacée : wrapper Item.use seul puis modèle Action seul (problèmes observés dans README historique) ; affectation directe prototype.use rejetée après alerte. Ne pas fermer toutes les fenêtres.
- Conséquences : préserver rollMode/actions manuelles/attaque ordinaire ; spécialités à déterminer séparément. Pas de remplacement général des dialogues PF1.
- Références : [CHANGELOG](../CHANGELOG.md) v0.1.1–0.2.7 et 0.4.3, [PR #7](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/7), [PR #10](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/10), [PR #11](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/11), [PR #12](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/12), [PR #22](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/22), [reload-core.js](../scripts/reload-core.js).

## ADR-004 — Long feu naturel, état brisé et explosion non destructive
- Date : 2026-11-12, v0.3.0–0.3.5. Statut : acceptée ; la restriction initiale de reconnaissance est remplacée par ADR-009.
- Problème : un total modifié et un jet naturel ne sont pas équivalents ; la réparation doit distinguer l'origine de casse. En jeu v0.3.0 le repli chatAttacks renvoyait unresolved sur une arme double canon ([PR #14](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/14)).
- Décision : pf1AttackRoll évalué et d20 actif ; flag misfire distinct de system.broken ; +4 au seuil brisé (+2 configuré explicitement), nouvelle casse d'arme primitive déclenche explosion. Garder l'Item, bloquer tir/reload, mettre HP à 0 pour non magique, conserver HP magique. Carte avec jet natif si disponible et choix GM de sauvegarde/dégâts.
- Alternatives rejetées : déduire le d20 du total, supprimer physiquement l'Item, inventer formule/zone, appliquer des dégâts sans décision explicite. Pas d'inférence de Gun Training par classe.
- Conséquences : données incertaines -> unresolved ; scatter groupé et déduction de zone restent non résolus ; réparation de capacité externe.
- Références : [CHANGELOG](../CHANGELOG.md), [reload-core.js](../scripts/reload-core.js).

## ADR-005 — Défense : recommander, ne pas remplacer PF1AE
- Date : 2026-11-14, v0.4.0 et v0.4.1. Statut : acceptée ; phase standalone seule remplacée par intégration facultative.
- Contexte : PF1AE 1.24.6 n'exposait pas de provider ; 1.25.0 l'expose.
- Décision : moteur standalone et provider optionnel priorité 100, réutiliser les mesures/conversions PF1AE, laisser la comparaison CA, les pénalités et les jets au moteur générique. early 1/5, advanced 5/10 (contact/max). Inconnu ou hors portée : manual dans le provider, pas de faux hit.
- Alternatives rejetées : changer ItemAction.touch de manière persistante, doubler la pénalité, inventer cibles/distance. Les discussions initiales ne sont pas disponibles ; raisons tirées du guide technique.
- Conséquences : Contact explicite reste prioritaire ; absence de PF1AE n'empêche pas reload/long feu.
- Références : [FIREARM-DEFENSE](FIREARM-DEFENSE.md), [defense.js](../scripts/defense.js).

## ADR-006 — Exceptions de défense par ActionUse/index
- Date : 2026-11-14, v0.4.2. Statut : acceptée.
- Problème : identité stable avant génération d'une carte ; exceptions d'une seule attaque, y compris multi-canons.
- Décision : WeakMap ActionUse + attackIndex, contexte exact ; préparation avant jet, libération après résolution de l'index, annulation et expiration 120 s. L'API ancienne basée sur un ID de message/attaque reste compatible mais n'est pas recommandée en pré-roll.
- Alternatives rejetées pour le pré-roll : générer un faux ID, choisir arbitrairement une ActionUse ambiguë, changer le checkbox Contact. Les ressources et prérequis sont hors PF1FR.
- Conséquences : registre local non persistant au F5, pas d'override si index/cible douteux ou hors portée ; le timing réel doit être testé.
- Références : [ACTIONUSE-DEFENSE-OVERRIDES](ACTIONUSE-DEFENSE-OVERRIDES.md), [defense.js](../scripts/defense.js).

## ADR-007 — Consommation externe et sécurité transactionnelle pragmatique
- Date : 2026-11-15, v0.5.0. Statut : acceptée (contrat expérimental).
- Problème : une capacité non offensive doit consommer une chambre et la cartouche réelle sans déclencher un tir.
- Décision : canConsumeAmmo sans écriture, consumeAmmo avec clé d'idempotence (32 clés), verrous locaux arme/pile, stock d'abord puis chambre, compensation vérifiée ou flag de réconciliation. Annulation seulement via le hook synchrone pf1PreActionUse avant sa traversée.
- Alternatives rejetées : utiliser weapon.use pour une capacité, faire une deuxième consommation native, supposer return false d'un Script Call suffisant ou prétendre une atomicité interclients. Un arbitre GM unique est une proposition, pas une architecture déjà acceptée.
- Conséquences : API générique, pas d'audace ; ambiguïtés et écritures non vérifiables refusées ; tests réels multiclients nécessaires.
- Références : [EXTERNAL-AMMO-API](EXTERNAL-AMMO-API.md), [reload-core.js](../scripts/reload-core.js), [CHANGELOG](../CHANGELOG.md).

## ADR-008 — Configuration manuelle indépendante du nom/capacité inférée
- Date : commits 2026-11-29, v0.5.3 (non publiée) et v0.5.4 (publiée). Statut : acceptée.
- Problème : une arme atypique dont la capacité n'est pas inférable ne doit pas perdre son type de munition connu.
- Décision : conserver ammoType même si auto-inférence échoue ; priorité à system.ammo.capacity si entier valide, puis description/nom ; saisir capacité manuellement. Auto-initialisation exige action compatible et stock, ne charge pas automatiquement.
- Alternative rejetée : refuser toute configuration en l'absence de nom/capacité reconnus, ou inventer un type d'ammo.
- Conséquences : la création automatique d'action reste conservatrice ; v0.5.4 répare seulement l'erreur de portée lexicale des tests v0.5.3.
- Références : [00941ca](https://github.com/Caelvanost/pf1-firearms-and-reload/commit/00941ca41acd44fb565217ee82838f6eadae7c9c), [b2938cb](https://github.com/Caelvanost/pf1-firearms-and-reload/commit/b2938cb8cfb07e3ee24d7bd903725515e872ab9d), [CHANGELOG](../CHANGELOG.md).

## ADR-009 — Reconnaissance indépendante du long feu (v0.5.5 -> v0.5.6)
- Date : 2026-11-29. Statut : acceptée pour les trois critères utilisateur ; défaut 1 et early par défaut sont choix d'implémentation à confirmer en cas de cas atypique.
- Contexte : v0.5.5 ajoute les métadonnées/flag, les formes « Long feu de 1 » et cartes persistantes. Le diagnostic Test montre pourtant profile:null, lastMisfire:null, lastReload authorized et reloadState.ammoType gunBullet.
- Décision : catégorie native **ou** balles firearm spécifiques **ou** champ de long feu natif positif suffisent. Flag other exclut, flag seuil explicite prioritaire ; valeur native/description sinon. Si preuve structurelle sans valeur positive, défaut 1 ; ancien nom seul sans seuil demeure inconnu. Associer le Roll à l'ActionUse même hors suivi de chambres.
- Alternatives remplacées : filtre par nom/catégorie seuls et couplage strict RL_SHOTS ; forcer le nom ou les flags manuels pour chaque arme serait un contournement, pas le correctif demandé.
- Conséquences : test Test sans modification de l'objet ; arcs/arbalètes/frondes ordinaires exclus ; risque de catégorie early par défaut pour arme advanced atypique et divergence avec classificateurs de défense/reload à vérifier. Pas de preuve de test après installation.
- Références : [PR #26](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/26), [PR #27](https://github.com/Caelvanost/pf1-firearms-and-reload/pull/27), [c3351e5](https://github.com/Caelvanost/pf1-firearms-and-reload/commit/c3351e50e658719ba2943c848a729ca5c38a722a), [f1a8bc9](https://github.com/Caelvanost/pf1-firearms-and-reload/commit/f1a8bc9759e80ca76917d3ce8144de5a9be76eef).

## ADR-010 — Mémoire versionnée, aucune refonte source imposée
- Date : 2026-12-06. Statut : acceptée (demande de restructuration documentaire).
- Contexte : dépendance à des comptes/assistants et à un historique inaccessible lors d'une reprise.
- Décision : AGENTS à la racine, index, exigences, ADR, mémoire durable, état/passation, audit et guides spécialisés ; doc en français, conserver historiques anglais et identifiants. Procédure début/fin de session obligatoire, preuve de tests, secret exclu.
- Alternative rejetée : stocker des exports bruts de conversations/~/.codex, inventer la mémoire manquante, réorganiser le code sans nécessité. Aucune version logicielle modifiée pour ce chantier exclusivement documentaire.
- Conséquences : le dépôt seul donne le contexte connu ; compléter après chaque retour de jeu. L'autorisation Git doit être vérifiée et les limites locales déclarées.
- Références : [AGENTS](../AGENTS.md), [INDEX](INDEX.md), [AUDIT](AUDIT.md).
