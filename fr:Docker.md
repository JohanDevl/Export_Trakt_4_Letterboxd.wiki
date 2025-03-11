# Docker

Ce guide explique comment utiliser Export Trakt 4 Letterboxd avec Docker.

## Avantages de Docker

L'utilisation de Docker présente plusieurs avantages :

- Installation simplifiée (pas besoin d'installer les dépendances manuellement)
- Isolation de l'environnement
- Facilité de mise à jour
- Automatisation des exportations avec cron
- Portabilité entre différents systèmes d'exploitation

## Prérequis

- Docker installé sur votre système
- Docker Compose (recommandé)
- Un compte Trakt.tv et une application Trakt (Client ID et Client Secret)

## Docker Compose (recommandé)

### Installation avec Docker Compose

1. Clonez le dépôt :

   ```bash
   git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
   cd Export_Trakt_4_Letterboxd
   ```

2. Créez un fichier `.env` (optionnel) pour configurer les variables d'environnement :

   ```
   CRON_SCHEDULE=0 4 * * *
   EXPORT_OPTION=normal
   ```

3. Démarrez le conteneur :

   ```bash
   docker compose up -d
   ```

4. Configurez l'authentification Trakt :

   ```bash
   docker compose exec trakt-export ./setup_trakt.sh
   ```

5. Exécutez l'exportation :

   ```bash
   docker compose exec trakt-export ./Export_Trakt_4_Letterboxd.sh
   ```

### Fichier docker-compose.yml

Le fichier `docker-compose.yml` est configuré comme suit :

```yaml
version: "3"

services:
  trakt-export:
    image: ghcr.io/johandevl/export_trakt_4_letterboxd:latest
    container_name: trakt-export
    volumes:
      - ./config:/app/config
      - ./logs:/app/logs
      - ./copy:/app/copy
      - ./brain_ops:/app/brain_ops
      - ./backup:/app/backup
    environment:
      - CRON_SCHEDULE=${CRON_SCHEDULE:-0 4 * * *}
      - EXPORT_OPTION=${EXPORT_OPTION:-normal}
    restart: unless-stopped
```

## Utilisation directe de l'image Docker

Vous pouvez également utiliser l'image Docker directement sans Docker Compose :

```bash
docker run -d \
  --name trakt-export \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/logs:/app/logs \
  -v $(pwd)/copy:/app/copy \
  -v $(pwd)/brain_ops:/app/brain_ops \
  -v $(pwd)/backup:/app/backup \
  -e CRON_SCHEDULE="0 4 * * *" \
  -e EXPORT_OPTION="normal" \
  ghcr.io/johandevl/export_trakt_4_letterboxd:latest
```

## Variables d'environnement

Les variables d'environnement suivantes sont disponibles :

- **CRON_SCHEDULE** : Planification cron pour les exportations automatiques (par défaut : `0 4 * * *`, tous les jours à 4h00)
- **EXPORT_OPTION** : Option d'exportation à utiliser (par défaut : `normal`, autres options : `initial`, `complete`)

## Commandes Docker utiles

### Afficher les logs du conteneur

```bash
docker logs trakt-export
```

### Exécuter une commande dans le conteneur

```bash
docker exec -it trakt-export bash
```

### Exécuter le script d'exportation manuellement

```bash
docker exec -it trakt-export ./Export_Trakt_4_Letterboxd.sh [option]
```

### Arrêter le conteneur

```bash
docker stop trakt-export
```

### Redémarrer le conteneur

```bash
docker restart trakt-export
```

## Structure des volumes

Les volumes suivants sont montés dans le conteneur :

- **`./config:/app/config`** : Contient le fichier de configuration `.config.cfg`
- **`./logs:/app/logs`** : Contient les fichiers journaux
- **`./copy:/app/copy`** : Contient le fichier CSV généré pour Letterboxd
- **`./brain_ops:/app/brain_ops`** : Contient les données brutes exportées de Trakt.tv
- **`./backup:/app/backup`** : Contient les sauvegardes compressées (avec l'option `complete`)

Pour plus d'informations sur l'automatisation avec cron, consultez la page [fr:Cron-Jobs](fr:Cron-Jobs).
