# claude-mods

Catalogue de mods Claude Code : chaque mod vit dans son propre dépôt, cette marketplace les liste.

| Mod | Dépôt | Rôle |
|---|---|---|
| routine | [TristanEvano/routine](https://github.com/TristanEvano/routine) | Un panneau à côté de la conversation : la merge request GitLab de la session, son ticket Jira, les issues Sentry liées, et la vue « Mes travaux ». |
| docker-wrapper | [TristanEvano/docker-wrapper](https://github.com/TristanEvano/docker-wrapper) | Une ligne au-dessus du prompt : l'état des services docker compose du projet, avec un bouton pour démarrer ceux qui sont arrêtés. |
| session-manager | [TristanEvano/session-manager](https://github.com/TristanEvano/session-manager) | Une ligne au-dessus du prompt : tour, vitesse, coût, temps restant du cache et remplissage du contexte, avec un picto pour piloter le keep-warm de cache-tax. |
| ez-flow | [TristanEvano/ez-flow](https://github.com/TristanEvano/ez-flow) | Un panneau qui mène un hotfix ou une release gitflow de bout en bout : tag, merges, MR, changelogs, tickets Jira, une étape par bouton. |

## Installation

Dépôts privés : votre compte GitHub doit avoir accès à la marketplace et au dépôt de chaque mod installé.

```bash
claude plugin marketplace add https://github.com/TristanEvano/claude-mods
claude plugin install routine@claude-mods --scope user
claude plugin install docker-wrapper@claude-mods --scope user
claude plugin install session-manager@claude-mods --scope user
claude plugin install ez-flow@claude-mods --scope user
```

Mise à jour :

```bash
claude plugin marketplace update claude-mods
claude plugin update routine@claude-mods --scope user
```

Les options d'un mod se règlent avec `/plugin configure <mod>@claude-mods` (ou `--config CLE=VALEUR` à
l'installation). Une désinstallation efface ces options : les repasser à la réinstallation.

## Dépannage

**`Failed to clone repository` à l'installation ou à la mise à jour.** Claude Code peut télécharger les dépôts en SSH
(`git@github.com:…`). Sans clé SSH enregistrée sur votre compte GitHub, le téléchargement échoue, parfois après un
long blocage. Faites passer git par HTTPS pour GitHub, avec les accès de `gh` :

```bash
gh auth login
gh auth setup-git
git config --global url."https://github.com/".insteadOf git@github.com:
```

Puis relancez l'installation. Si une commande reste bloquée sur `Installing plugin…`, arrêtez-la (Ctrl+C) avant de
relancer.

**`Repository not found` ou accès refusé.** Les dépôts sont privés : votre compte GitHub doit être invité sur la
marketplace et sur le dépôt de chaque mod installé.

**Un mod installé ne s'affiche pas.** Les mods se chargent au démarrage : redémarrez Claude Code (ou `/reload-plugins`).

## Ajouter un mod

Créer son dépôt, puis ajouter une entrée dans `.claude-plugin/marketplace.json` :

```json
{ "name": "<mod>", "source": { "source": "github", "repo": "TristanEvano/<mod>" }, "description": "…" }
```
