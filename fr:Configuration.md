# Configuration

Ce guide explique comment configurer Export Trakt 4 Letterboxd pour l'utiliser avec votre compte Trakt.tv.

## Configuration de l'API Trakt

### 1. Créer une application Trakt

1. Connectez-vous à votre compte Trakt.tv
2. Accédez à [https://trakt.tv/oauth/applications](https://trakt.tv/oauth/applications)
3. Cliquez sur "New Application"
4. Remplissez les informations requises :
   - **Name** : Un nom pour votre application (ex: "Export Trakt 4 Letterboxd")
   - **Redirect URI** : `urn:ietf:wg:oauth:2.0:oob`
   - **Description** : Une description de votre application
5. Cochez les cases pour les autorisations nécessaires (au minimum : `movies`, `ratings`, `history`)
6. Cliquez sur "Save App"
7. Notez votre **Client ID** et **Client Secret** qui seront utilisés dans l'étape suivante

### 2. Configurer l'authentification

Exécutez le script de configuration :

```bash
./setup_trakt.sh
```

Le script vous demandera :

1. Votre Client ID
2. Votre Client Secret
3. Votre nom d'utilisateur Trakt
4. Vous guidera pour obtenir un code d'autorisation

Une fois terminé, un fichier `.config.cfg` sera créé avec vos informations d'authentification.

## Structure du fichier de configuration

Le fichier `.config.cfg` contient les sections suivantes :

### Configuration de l'API Trakt

```
API_KEY="votre_client_id"
API_SECRET="votre_client_secret"
API_URL="https://api.trakt.tv"
ACCESS_TOKEN="token_généré"
REFRESH_TOKEN="token_de_rafraîchissement"
REDIRECT_URI="urn:ietf:wg:oauth:2.0:oob"
USERNAME="votre_nom_utilisateur_trakt"
```

### Chemins des répertoires

```
BACKUP_DIR="./backup/$(date +"%Y-%m-%d_%H-%M-%S")_trakt-backup"
DOSLOG="./logs"
DOSCOPY="./copy"
BRAIN_OPS="./brain_ops"
DATE=$(date +%Y%m%d_%H%M)
LOG="${DOSLOG}/${DATE}-Export_Trakt.txt"
```

### Paramètres d'affichage

```
RED='\033[0;31m'
GREEN='\033[0;32m'
NC='\033[0m'
BOLD='\033[1m'
SAISPAS='\e[1;33;41m'
```

## Configuration avec Docker

Si vous utilisez Docker, le fichier de configuration doit être placé dans le répertoire `config/` qui est monté comme volume dans le conteneur.

Pour plus d'informations sur la configuration avec Docker, consultez la page [fr:Docker](fr:Docker).

## Vérification de la configuration

Pour vérifier que votre configuration est correcte, exécutez :

```bash
./Export_Trakt_4_Letterboxd.sh
```

Si tout est correctement configuré, le script devrait s'exécuter sans erreur et commencer à exporter vos données.
