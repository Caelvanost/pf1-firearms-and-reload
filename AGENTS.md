# AGENTS — PF1 Firearms & Reload

Module Foundry VTT dédié au chargement, aux munitions, aux longs feux, aux explosions et à la sélection de défense des armes à feu de Pathfinder 1re édition. Le moteur générique PF1 Automation Engine (PF1AE) reste distinct ; PF1FR ne gère pas les ressources de classe.

## Début de session (obligatoire)

1. Lire ce fichier, [STATUS](docs/STATUS.md), [HANDOVER](docs/HANDOVER.md), puis [INDEX](docs/INDEX.md).
2. Lire les sections pertinentes de [MEMORY](docs/MEMORY.md), [REQUIREMENTS](docs/REQUIREMENTS.md), [DECISIONS](docs/DECISIONS.md), [ARCHITECTURE](docs/ARCHITECTURE.md) et [KNOWN_ISSUES](docs/KNOWN_ISSUES.md).
3. Vérifier `git status --short --branch`, `git diff`, `git diff --cached`, `git log -8 --oneline` et la branche distante ; relever les fichiers non suivis. Si seul GitHub est accessible, le dire : aucun état local ne peut être déduit de GitHub.
4. Identifier les contraintes, décisions existantes et risques avant toute modification. Ne pas traiter une proposition comme une décision acceptée.

## Règles impératives

- Pathfinder **1e**, Foundry **13** (manifeste vérifié 13.351), système **PF1 11.11**. Vérifier les règles dans L'Art de la guerre / Manuel des joueurs ou Pathfinder-FR et les API dans la version exacte du système ; ne pas substituer PF2 ni une autre version de Foundry.
- Conserver le modèle B : le chargement réserve, PF1 consomme une seule fois au tir ; les capacités externes passent par les API PF1FR. Ne pas réintroduire le moteur PF1AE concurrent.
- Utiliser libWrapper pour les interceptions des méthodes natives ; préserver les actions et dialogues hors périmètre. Ne pas deviner d20, cibles, identité d'ActionUse ou données destructrices.
- Préserver les données existantes, flags historiques, actions manuelles, API et compatibilité des hooks. Pas de changement de comportement hors demande. Pas de refactorisation source uniquement pour organiser la documentation.
- Pour toute macro/Script Call modifiée, fournir le script **complet**, prêt à copier-coller, avec sa catégorie PF1. Les scripts restent génériques ; coûts d'audace et validation des capacités relèvent de l'appelant.
- Traductions FR/EN, identifiants techniques en anglais, description du manifeste en anglais ; documentation de référence en français. Préserver la documentation historique anglaise.
- Ne pas réécrire Git, faire de push forcé, écraser les modifications locales, effacer des branches contenant un travail non intégré ni publier de secrets/données personnelles. Ne jamais copier aveuglément ~/.codex, données Foundry, fichiers d'authentification ou conversations privées.
- Pas de commit/push sans autorisation explicite, sauf consigne permanente contraire applicable. L'autorisation permanente existante couvre la publication des modules sur les dépôts nommés du projet ; ne pas l'étendre à un autre compte/dépôt ni à des opérations destructrices. Vérifier son périmètre en cas de doute. Nettoyer les branches de développement effectivement intégrées et inutilisées lorsque l'accès et l'autorisation le permettent ; sinon signaler le blocage.
- Toute mise à jour distribuable du module : version et URL de ZIP cohérentes dans module.json, tests, release GitHub installable. Une modification uniquement documentaire ne justifie pas à elle seule une nouvelle version du logiciel ni le remplacement d'un ZIP existant ; signaler cette distinction.

## Commandes

Node.js 22 (CI), npm, Git ; aucun paquet npm déclaré ni transpilation. Exécuter depuis la racine :

    npm test
    git diff --check
    git status --short --branch

La procédure d'installation Foundry, de création du ZIP et de publication est dans [DEVELOPMENT](docs/DEVELOPMENT.md). Les tests Node sont simulés : voir [TESTING](docs/TESTING.md). Ne jamais déclarer validé un scénario non exécuté dans Foundry.

## Pendant et fin de session (obligatoire)

Respecter les décisions validées ; documenter les nouveaux choix, erreurs significatives et solutions ; évaluer les régressions ; justifier toute reprise d'une approche rejetée. Avant de conclure :

1. Examiner le diff et vérifier les changements ; exécuter les tests pertinents si possible et consigner résultats/limites.
2. Actualiser [STATUS](docs/STATUS.md) et [HANDOVER](docs/HANDOVER.md) systématiquement.
3. Actualiser [MEMORY](docs/MEMORY.md) pour les connaissances durables, [DECISIONS](docs/DECISIONS.md) pour un choix important et [KNOWN_ISSUES](docs/KNOWN_ISSUES.md) pour chaque problème identifié/résolu.
4. Actualiser [ROADMAP](docs/ROADMAP.md) si les priorités évoluent et les spécifications/architecture/conventions/tests affectés.
5. Mettre à jour [CHANGELOG](CHANGELOG.md) quand pertinent. Vérifier les liens relatifs, la cohérence des versions, les données privées et les fichiers générés.
6. Fournir un bilan précis : fichiers, comportements, tests exécutés et non exécutés, état Git/release, décisions et blocages.

La documentation fait partie du développement. Ne pas y inventer de mémoire : distinguer code observé, test simulé, test en jeu, demande, décision, hypothèse et proposition. Les sources et le périmètre initial sont dans [AUDIT](docs/AUDIT.md).
