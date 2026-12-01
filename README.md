# claude-mods

Catalogue de mods Claude Code : chaque mod vit dans son propre dépôt, cette marketplace les liste.

| Mod | Dépôt | Rôle |
|---|---|---|
| routine | [TristanEvano/routine](https://github.com/TristanEvano/routine) | Un panneau à côté de la conversation : la merge request GitLab de la session, son ticket Jira, les issues Sentry liées, et la vue « Mes travaux ». |
| docker-wrapper | [TristanEvano/docker-wrapper](https://github.com/TristanEvano/docker-wrapper) | Une ligne au-dessus du prompt : l'état des services docker compose du projet, avec un bouton pour démarrer ceux qui sont arrêtés. |
| session-manager | [TristanEvano/session-manager](https://github.com/TristanEvano/session-manager) | Une ligne au-dessus du prompt : tour, vitesse, coût, temps restant du cache et remplissage du contexte, avec un picto pour piloter le keep-warm de cache-tax. |

## Installation

Dépôts privés : votre compte GitHub doit avoir accès à la marketplace et au dépôt de chaque mod installé.

```bash
claude plugin marketplace add https://github.com/TristanEvano/claude-mods
claude plugin install routine@claude-mods --scope user
claude plugin install docker-wrapper@claude-mods --scope user
claude plugin install session-manager@claude-mods --scope user
```

Mise à jour :

```bash
claude plugin marketplace update claude-mods
claude plugin update routine@claude-mods --scope user
```

## Ajouter un mod

Créer son dépôt, puis ajouter une entrée dans `.claude-plugin/marketplace.json` :

```json
{ "name": "<mod>", "source": { "source": "github", "repo": "TristanEvano/<mod>" }, "description": "…" }
```
