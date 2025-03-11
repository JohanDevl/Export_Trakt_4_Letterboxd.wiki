# Cron Jobs

Ce guide explique comment configurer des tâches cron pour automatiser les exportations de Trakt vers Letterboxd.

## Qu'est-ce que Cron ?

Cron est un planificateur de tâches basé sur le temps dans les systèmes d'exploitation de type Unix. Il permet d'exécuter des commandes ou des scripts automatiquement à des moments spécifiés.

## Configuration avec Docker

L'une des principales fonctionnalités de l'image Docker est la prise en charge intégrée des tâches cron. Vous pouvez configurer une tâche cron simplement en définissant des variables d'environnement.

### Variables d'environnement

- **CRON_SCHEDULE** : Définit la planification cron (quand l'exportation sera exécutée)
- **EXPORT_OPTION** : Définit l'option d'exportation à utiliser (`normal`, `initial`, ou `complete`)

### Exemples de planification cron

- **Tous les jours à 4h00** : `0 4 * * *`
- **Tous les lundis à 3h30** : `30 3 * * 1`
- **Toutes les heures** : `0 * * * *`
- **Tous les dimanches à 23h00** : `0 23 * * 0`
- **Le premier jour de chaque mois à 2h00** : `0 2 1 * *`

### Configuration avec Docker Compose

Dans votre fichier `.env` :

```
CRON_SCHEDULE=0 4 * * *
EXPORT_OPTION=normal
```

Ou directement dans le fichier `docker-compose.yml` :

```yaml
services:
  trakt-export:
    image: ghcr.io/johandevl/export_trakt_4_letterboxd:latest
    environment:
      - CRON_SCHEDULE=0 4 * * *
      - EXPORT_OPTION=normal
    # ...
```

### Configuration avec Docker Run

```bash
docker run -d \
  --name trakt-export \
  -e CRON_SCHEDULE="0 4 * * *" \
  -e EXPORT_OPTION="normal" \
  # ... autres options ...
  ghcr.io/johandevl/export_trakt_4_letterboxd:latest
```

## Vérification des logs cron

Les logs des tâches cron sont écrits dans deux endroits :

1. **Logs du conteneur** : Messages de début et de fin avec des emojis
2. **Fichier journal dédié** : `/app/logs/cron_export.log` contient les logs détaillés

### Afficher les logs du conteneur

```bash
docker logs trakt-export
```

### Afficher les logs cron spécifiques

```bash
docker exec -it trakt-export cat /app/logs/cron_export.log
```

## Exécution manuelle

Vous pouvez toujours exécuter le script manuellement, même si une tâche cron est configurée :

```bash
docker exec -it trakt-export ./Export_Trakt_4_Letterboxd.sh [option]
```

## Modification de la planification cron

Pour modifier la planification cron, vous pouvez :

1. Modifier le fichier `.env` ou `docker-compose.yml`
2. Redémarrer le conteneur :

```bash
docker compose down
docker compose up -d
```

Ou avec Docker directement :

```bash
docker stop trakt-export
docker rm trakt-export
# Puis recréer le conteneur avec la nouvelle planification
```

## Désactivation des tâches cron

Pour désactiver les tâches cron, supprimez la variable d'environnement `CRON_SCHEDULE` et redémarrez le conteneur.
