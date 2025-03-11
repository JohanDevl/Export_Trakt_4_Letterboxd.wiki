# Utilisation

Ce guide explique comment utiliser Export Trakt 4 Letterboxd pour exporter vos données Trakt.tv vers un format compatible avec Letterboxd.

## Options d'exportation

Le script principal `Export_Trakt_4_Letterboxd.sh` accepte différentes options :

```bash
./Export_Trakt_4_Letterboxd.sh [option]
```

Les options disponibles sont :

- **normal** (par défaut) : Exporte les films notés, les épisodes, l'historique et la liste de surveillance
- **initial** : Exporte uniquement les films notés et regardés (recommandé pour la première utilisation)
- **complete** : Exporte toutes les données disponibles et compresse les données Trakt

Exemples :

```bash
# Option par défaut (normal)
./Export_Trakt_4_Letterboxd.sh

# Option initiale (recommandée pour la première utilisation)
./Export_Trakt_4_Letterboxd.sh initial

# Option complète (avec sauvegarde et compression)
./Export_Trakt_4_Letterboxd.sh complete
```

## Fichiers générés

Après l'exécution du script, les fichiers suivants seront générés :

- **`./copy/letterboxd_import.csv`** : Fichier CSV prêt à être importé dans Letterboxd
- **`./logs/[DATE]-Export_Trakt.txt`** : Fichier journal contenant les détails de l'exportation
- **`./brain_ops/`** : Répertoire contenant les données brutes exportées de Trakt.tv

Avec l'option `complete`, des fichiers supplémentaires seront générés :

- **`./backup/[DATE]_trakt-backup.tar.gz`** : Archive compressée des données Trakt

## Importation dans Letterboxd

Une fois que vous avez généré le fichier CSV, vous pouvez l'importer dans Letterboxd :

1. Connectez-vous à votre compte Letterboxd
2. Accédez à [https://letterboxd.com/import/](https://letterboxd.com/import/)
3. Cliquez sur "Choose File" et sélectionnez le fichier `letterboxd_import.csv` généré
4. Cliquez sur "Import"

Letterboxd traitera votre fichier et importera vos données. Cela peut prendre quelques minutes en fonction de la quantité de données.

## Utilisation avec Docker

Si vous utilisez Docker, les commandes sont légèrement différentes :

```bash
# Avec Docker Compose
docker compose exec trakt-export ./Export_Trakt_4_Letterboxd.sh [option]

# Avec Docker directement
docker exec -it trakt-export ./Export_Trakt_4_Letterboxd.sh [option]
```

Pour plus d'informations sur l'utilisation avec Docker, consultez la page [fr:Docker](fr:Docker).

## Automatisation avec Cron

Vous pouvez automatiser les exportations en utilisant cron. Cela est particulièrement facile avec Docker.

Pour plus d'informations sur la configuration des tâches cron, consultez la page [fr:Cron-Jobs](fr:Cron-Jobs).
