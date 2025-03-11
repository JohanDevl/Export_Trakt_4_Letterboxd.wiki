# Installation

Ce guide vous explique comment installer Export Trakt 4 Letterboxd sur votre système.

## Prérequis

Avant d'installer l'outil, assurez-vous d'avoir :

- Un compte Trakt.tv
- Une application Trakt.tv (Client ID et Client Secret)
- Les outils suivants installés sur votre système :
  - `jq`
  - `curl`

## Installation locale

1. Clonez le dépôt :

   ```bash
   git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
   cd Export_Trakt_4_Letterboxd
   ```

2. Assurez-vous que les scripts sont exécutables :

   ```bash
   chmod +x Export_Trakt_4_Letterboxd.sh setup_trakt.sh
   ```

3. Configurez l'authentification Trakt :

   ```bash
   ./setup_trakt.sh
   ```

   Suivez les instructions à l'écran pour configurer votre API Trakt.

4. Vérifiez l'installation :

   ```bash
   ./Export_Trakt_4_Letterboxd.sh
   ```

## Installation avec Docker

### Utilisation de Docker Compose (recommandé)

1. Clonez le dépôt :

   ```bash
   git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
   cd Export_Trakt_4_Letterboxd
   ```

2. Démarrez le conteneur :

   ```bash
   docker compose up -d
   ```

3. Configurez l'authentification Trakt :

   ```bash
   docker compose exec trakt-export ./setup_trakt.sh
   ```

4. Exécutez l'exportation :

   ```bash
   docker compose exec trakt-export ./Export_Trakt_4_Letterboxd.sh
   ```

### Utilisation de l'image précompilée

Vous pouvez également utiliser l'image Docker précompilée :

```bash
docker pull ghcr.io/johandevl/export_trakt_4_letterboxd:latest
```

Pour plus de détails sur l'utilisation de Docker, consultez la page [fr:Docker](fr:Docker).

## Vérification de l'installation

Après l'installation, vous devriez pouvoir exécuter le script principal :

```bash
./Export_Trakt_4_Letterboxd.sh
```

Si tout est correctement configuré, le script commencera à exporter vos données Trakt.tv.
