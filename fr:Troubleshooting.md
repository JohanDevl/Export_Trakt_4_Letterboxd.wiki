# Dépannage

Ce guide vous aide à résoudre les problèmes courants que vous pourriez rencontrer lors de l'utilisation d'Export Trakt 4 Letterboxd.

## Problèmes d'authentification Trakt

### Erreur : "Invalid API key"

**Problème** : Le Client ID (API key) fourni n'est pas valide.

**Solution** :

1. Vérifiez que vous avez correctement copié votre Client ID depuis [https://trakt.tv/oauth/applications](https://trakt.tv/oauth/applications)
2. Réexécutez `./setup_trakt.sh` pour reconfigurer l'authentification

### Erreur : "Invalid OAuth code"

**Problème** : Le code d'autorisation fourni n'est pas valide ou a expiré.

**Solution** :

1. Assurez-vous de copier le code exactement comme il apparaît dans l'URL
2. Les codes d'autorisation expirent rapidement, alors agissez vite après avoir obtenu le code
3. Réexécutez `./setup_trakt.sh` pour obtenir un nouveau code

### Erreur : "Unauthorized" ou "401 Unauthorized"

**Problème** : Le token d'accès a expiré ou n'est plus valide.

**Solution** :

1. Réexécutez `./setup_trakt.sh` pour obtenir un nouveau token d'accès
2. Vérifiez que votre application Trakt a les autorisations nécessaires

## Problèmes Docker

### Le conteneur s'arrête immédiatement

**Problème** : Le conteneur Docker démarre puis s'arrête immédiatement.

**Solution** :

1. Vérifiez les logs du conteneur : `docker logs trakt-export`
2. Assurez-vous que les volumes sont correctement montés
3. Vérifiez les permissions des répertoires montés

### Erreur : "config file not found"

**Problème** : Le fichier de configuration n'est pas trouvé dans le conteneur.

**Solution** :

1. Vérifiez que le volume `./config:/app/config` est correctement monté
2. Exécutez `docker exec -it trakt-export ls -la /app/config` pour vérifier le contenu
3. Si le fichier n'existe pas, exécutez `docker exec -it trakt-export ./setup_trakt.sh` pour le créer

### Les tâches cron ne s'exécutent pas

**Problème** : Les exportations automatiques configurées avec cron ne s'exécutent pas.

**Solution** :

1. Vérifiez que la variable `CRON_SCHEDULE` est correctement définie
2. Vérifiez les logs du conteneur : `docker logs trakt-export | grep cron`
3. Vérifiez le fichier journal cron : `docker exec -it trakt-export cat /app/logs/cron_export.log`
4. Redémarrez le conteneur : `docker restart trakt-export`

## Problèmes d'exportation

### Aucune donnée n'est exportée

**Problème** : Le script s'exécute mais aucune donnée n'est exportée.

**Solution** :

1. Vérifiez que votre profil Trakt est public
2. Assurez-vous que vous avez des films notés ou regardés sur Trakt
3. Vérifiez les logs pour des erreurs : `cat ./logs/[DATE]-Export_Trakt.txt`
4. Réexécutez avec l'option `initial` : `./Export_Trakt_4_Letterboxd.sh initial`

### Erreur : "jq: command not found"

**Problème** : L'outil `jq` n'est pas installé sur votre système.

**Solution** :

1. Installez `jq` :
   - Sur Ubuntu/Debian : `sudo apt-get install jq`
   - Sur macOS avec Homebrew : `brew install jq`
   - Sur Windows avec Chocolatey : `choco install jq`
2. Ou utilisez Docker qui inclut déjà `jq`

### Erreur : "curl: command not found"

**Problème** : L'outil `curl` n'est pas installé sur votre système.

**Solution** :

1. Installez `curl` :
   - Sur Ubuntu/Debian : `sudo apt-get install curl`
   - Sur macOS avec Homebrew : `brew install curl`
   - Sur Windows avec Chocolatey : `choco install curl`
2. Ou utilisez Docker qui inclut déjà `curl`

## Problèmes d'importation Letterboxd

### Erreur lors de l'importation dans Letterboxd

**Problème** : Letterboxd signale une erreur lors de l'importation du fichier CSV.

**Solution** :

1. Vérifiez que le fichier CSV a été correctement généré : `cat ./copy/letterboxd_import.csv`
2. Assurez-vous que le fichier contient des données et est au format attendu
3. Réexécutez l'exportation avec l'option `complete` : `./Export_Trakt_4_Letterboxd.sh complete`
4. Si le problème persiste, vérifiez les [exigences d'importation de Letterboxd](https://letterboxd.com/about/importing-data/)

## Autres problèmes

Si vous rencontrez d'autres problèmes non listés ici, vous pouvez :

1. Vérifier les logs détaillés dans le répertoire `./logs/`
2. Ouvrir une issue sur [GitHub](https://github.com/JohanDevl/Export_Trakt_4_Letterboxd/issues)
3. Consulter les [discussions GitHub](https://github.com/JohanDevl/Export_Trakt_4_Letterboxd/discussions) pour voir si d'autres utilisateurs ont rencontré le même problème
