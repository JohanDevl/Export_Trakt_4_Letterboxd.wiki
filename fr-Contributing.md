# Contribuer au projet

Ce guide explique comment contribuer au projet Export Trakt 4 Letterboxd. Nous apprécions toutes les contributions, qu'il s'agisse de rapports de bugs, de suggestions d'améliorations, de documentation ou de code.

## Comment contribuer

### Signaler un bug

Si vous trouvez un bug, veuillez créer une issue sur GitHub en suivant ces étapes :

1. Vérifiez d'abord si le bug n'a pas déjà été signalé dans les [issues existantes](https://github.com/JohanDevl/Export_Trakt_4_Letterboxd/issues)
2. Créez une [nouvelle issue](https://github.com/JohanDevl/Export_Trakt_4_Letterboxd/issues/new)
3. Utilisez un titre clair et descriptif
4. Décrivez en détail :
   - Les étapes pour reproduire le bug
   - Le comportement attendu et le comportement observé
   - Votre environnement (système d'exploitation, version de Docker, etc.)
   - Les logs pertinents
5. Ajoutez des captures d'écran si nécessaire

### Suggérer une amélioration

Pour suggérer une nouvelle fonctionnalité ou une amélioration :

1. Vérifiez d'abord si l'idée n'a pas déjà été proposée dans les [issues existantes](https://github.com/JohanDevl/Export_Trakt_4_Letterboxd/issues)
2. Créez une [nouvelle issue](https://github.com/JohanDevl/Export_Trakt_4_Letterboxd/issues/new) avec le label "enhancement"
3. Décrivez clairement la fonctionnalité souhaitée
4. Expliquez pourquoi cette fonctionnalité serait utile pour le projet
5. Proposez une implémentation si possible

### Contribuer au code

Pour contribuer directement au code du projet :

1. Forkez le dépôt sur GitHub
2. Clonez votre fork localement
   ```bash
   git clone https://github.com/VOTRE-USERNAME/Export_Trakt_4_Letterboxd.git
   cd Export_Trakt_4_Letterboxd
   ```
3. Créez une branche pour votre fonctionnalité ou correction
   ```bash
   git checkout -b nom-de-votre-branche
   ```
4. Effectuez vos modifications
5. Testez vos modifications
6. Committez vos changements avec des messages clairs
   ```bash
   git commit -m "Description claire de vos modifications"
   ```
7. Poussez votre branche vers votre fork
   ```bash
   git push origin nom-de-votre-branche
   ```
8. Créez une Pull Request depuis votre fork vers le dépôt principal

### Contribuer à la documentation

La documentation est tout aussi importante que le code. Pour améliorer la documentation :

1. Suivez les mêmes étapes que pour contribuer au code
2. Concentrez-vous sur les fichiers dans le répertoire `docs/` et le `README.md`
3. Assurez-vous que vos modifications sont claires, précises et utiles
4. Créez une Pull Request avec vos améliorations

## Bonnes pratiques

### Style de code

- Suivez le style de code existant dans le projet
- Commentez votre code lorsque nécessaire
- Utilisez des noms de variables et de fonctions descriptifs

### Commits

- Utilisez des messages de commit clairs et descriptifs
- Chaque commit doit représenter une modification logique unique
- Référencez les numéros d'issues dans vos messages de commit si applicable

### Pull Requests

- Donnez un titre clair à votre Pull Request
- Décrivez les modifications apportées
- Expliquez comment tester vos modifications
- Mentionnez les issues que votre PR résout avec les mots-clés "Fixes #123" ou "Closes #123"

## Processus de revue

Une fois votre Pull Request soumise :

1. Les mainteneurs du projet examineront votre code
2. Des modifications supplémentaires peuvent être demandées
3. Une fois approuvée, votre PR sera fusionnée dans la branche principale

## Tests

Avant de soumettre une Pull Request, assurez-vous que :

1. Votre code fonctionne comme prévu
2. Vous avez testé les cas limites
3. Pour les modifications Docker, testez que l'image se construit et fonctionne correctement

## Licence

En contribuant à ce projet, vous acceptez que vos contributions soient sous la même licence que le projet (voir le fichier LICENSE).

Merci de contribuer à Export Trakt 4 Letterboxd !
