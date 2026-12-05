# Conventions

## Code

- JavaScript ESM (type module). Les tests de migration/ownership/defense sont en .mjs et le harnais historique reload-core en .cjs/VM. Pas de dépendances npm supplémentaires ni build implicite. Ne pas introduire TypeScript, bundler ou réorganisation complète sans raison.
- Noms techniques anglais ; dans le cœur, fonctions préfixées rl (rlCheck, rlConfigure…), constantes RL_ et namespace PF1FR. Le module defense exporte des factories camelCase. Suivre le style du fichier touché (les styles de mise en forme diffèrent déjà entre les modules). Ne pas reformater sans nécessité.
- Identifier documents par UUID/Item ID/ActionUse natif, pas par libellé traduit. Les noms ne sont que des replis documentés. Valider les valeurs, permissions, états manquants et cas ambigus ; éviter les effets globaux.
- Commenter les invariants et raisons liées au natif, pas simplement répéter le code. Éviter les commentaires obsolètes ; préciser version/source quand une hypothèse dépend de PF1.
- Erreurs : diagnostic structuré reason/status, refus explicite ou erreur selon contrat ; ne pas masquer l'échec d'une écriture ni garantir une annulation rétroactive. Logs préfixés [PF1FR][Reload], [PF1FR][Misfire], [PF1FR][Defense], [PF1FR][Migration] selon contexte. Ne pas publier des IDs/acteurs privés dans les docs.
- Utiliser libWrapper pour méthodes natives ; préférer hooks documentés et portée d'instance. Respecter les hooks compatibilité et ne pas doubler une action/consommation.
- UI : conserver widget sous Solidité/Hardness, logique native pour les actions ; traduire labels, notifications, cartes FR/EN (lang/PF1FR.*), échapper texte utilisateur dans HTML. Les identifiants techniques, nom d'action générée Reload et manifeste description restent anglais. Ne pas ouvrir/fermer d'interface sans lien avec la demande.
- Pas de déduction de résultat du d20 à partir du total ; tests négatifs et preuve de phase native. Voir [ARCHITECTURE](ARCHITECTURE.md).

## Documentation et scripts

Doc de référence en français ; anciens textes anglais conservés et explicitement historiques. Identifiants FR-/NF-, ADR-, KI-, RM- stables, liens relatifs entre fichiers ; citer commit, symbole, test ou demande. Distinguer fait observé, exigence, proposition, test CI, test live et état obsolète. STATUS/HANDOVER doivent être datés ; MEMORY n'est pas un journal brut. Ne pas y recopier de données privées ou tout ~/.codex. Lors d'un script modifié, fournir le code complet et sa section PF1 (Utilisation, Après Utilisation, Basculer), contexte et limites.

## Git, versions et release

Conventions historiques observées : branches feature/…, fix/…, docs/… ; commits fix:, feat:, test:, docs:, release(vX.Y.Z): (pas de linter imposé). Choix recommandé : changement ciblé et atomique, tests dédiés, PR avec description et référence KI/FR/ADR. Vérifier autorisation conformément à [AGENTS](../AGENTS.md). Pas de force-push, reset destructeur, réécriture, suppression de branche non intégrée ou écrasement des fichiers locaux. Nettoyer les branches fusionnées inutiles avec accès/autorisation ; si outil incapable, le dire. Ne pas manipuler la branche d'un autre travail sans nécessité.

La version publiée est celle de module.json ; utiliser x.y.z cohérent avec l'historique v0.x expérimental. Pour une évolution distribuable, mettre à jour manifest/download, changelog et GitHub Release avec ZIP nommé exactement pf1-firearms-and-reload-vX.Y.Z.zip ; vérifier l'asset publié. Documentation seule : entrée Non publié dans changelog, pas de bump logiciel ni de remplacement d'asset. Le mécanisme CI actuel peut remplacer un asset existant (KI-011), donc éviter déclenchement de release à version identique. Ne jamais stocker GH_TOKEN ou fichiers d'authentification ; suivre .gitignore mais relire git diff, les règles d'exclusion ne protègent pas un fichier déjà suivi.
