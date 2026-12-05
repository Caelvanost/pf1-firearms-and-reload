# Index documentaire

Commencer par [AGENTS.md](../AGENTS.md), puis [STATUS.md](STATUS.md) et [HANDOVER.md](HANDOVER.md). La mémoire pérenne réside dans ces fichiers, pas dans un compte ChatGPT ou un cache Codex. L'index décrit la source de référence pour chaque question ; ne pas recopier une spécification entière dans le statut.

| Document | Rôle / quand le lire |
| --- | --- |
| [README](../README.md) | Installation, usage, présentation et historique utilisateur |
| [MEMORY](MEMORY.md) | Contexte, exigences personnelles, leçons durables et origine des connaissances ; à la reprise |
| [ARCHITECTURE](ARCHITECTURE.md) | Composants, données, API, événements ; avant de modifier le moteur |
| [DECISIONS](DECISIONS.md) | ADR et alternatives ; avant de modifier un contrat ou de choisir une approche |
| [ROADMAP](ROADMAP.md) | Priorités, travaux demandés/proposés/reportés ; planification |
| [STATUS](STATUS.md) | Instantané de reprise et preuve de validation |
| [KNOWN_ISSUES](KNOWN_ISSUES.md) | Reproductions, incidents résolus et risques ouverts ; débogage |
| [REQUIREMENTS](REQUIREMENTS.md) | Comportement attendu et critères d'acceptation ; conception/tests |
| [CONVENTIONS](CONVENTIONS.md) | Style, i18n, versions, sécurité documentaire ; contributions |
| [DEVELOPMENT](DEVELOPMENT.md) | Environnement, Git, installation, publication et diagnostic |
| [TESTING](TESTING.md) | Couverture, scénarios manuels, seuils de publication |
| [HANDOVER](HANDOVER.md) | Guide opérationnel de reprise sans historique |
| [AUDIT](AUDIT.md) | Inventaire et sources de l'audit initial ; divergences et limites d'accès |
| [CHANGELOG](../CHANGELOG.md) | Chronologie des changements, y compris les versions non publiées signalées |
| [FIREARM-DEFENSE](FIREARM-DEFENSE.md) | Contrat de résolution de défense et intégration PF1AE ; contient aussi la phase historique v0.4.0 |
| [ACTIONUSE-DEFENSE-OVERRIDES](ACTIONUSE-DEFENSE-OVERRIDES.md) | Exceptions par ActionUse/index, API, exemple de Script Call et ordre des hooks |
| [EXTERNAL-AMMO-API](EXTERNAL-AMMO-API.md) | Préflight, consommation externe, annulation et exemple complet de Script Call |

## Fiabilité

Le code et le manifeste versionnés décrivent l'implémentation ; REQUIREMENTS décrit le comportement attendu. DECISIONS fixe les choix documentés et KNOWN_ISSUES recense les écarts. Une phrase historique anglaise ne doit pas annuler un comportement plus récent. En cas de contradiction, vérifier le code au commit concerné et enregistrer l'écart, sans corriger silencieusement les exigences. STATUS et HANDOVER sont datés, pas des preuves d'un état distant futur.

Les trois guides techniques anglais historiques sont préservés intégralement. Ils restent utiles pour leurs API et exemples, mais les limitations anciennes sont contextualisées dans AUDIT et STATUS. Les identifiants et noms d'API ne sont pas traduits.
