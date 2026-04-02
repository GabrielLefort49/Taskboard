# pipeline CI/CD, Observabilité & Sécurité

## Avant de commencer

### Questions à vous poser :

- Quelles variables d'environnement sont nécessaires au fonctionnement ?
> Pour moi, les variables d'environnement les plus importantes à utilser sont les suivantes: le JWT Token, les informations globales sur la Base de Donnée (Nom, Utilisateur, Mot de passe, Host), l'url de la base donnée et toutes autres valeurs / données privé ou importante.

- Quels services externes l'application requiert-elle ?
> L'application dépend de Postgre SQL et de Docker Desktop.

- Quels scripts sont disponibles dans `package.json` ?
```bash
 "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "jest",
    "test:coverage": "jest --coverage",
    "lint": "eslint src/"
 },
 ```

- Y a-t-il des problèmes évidents de sécurité dans le code existant ?
> Actuellement, je ne constate pas de problème au niveau du code. Seulement le .Env est dans le git commit donc il faudrait l'enlever et mettre plutot un .env.exemple avec des données qui ne serait pas exacte.

## 1 - Gestion des secrets

- Qu'est-ce qu'un secret dans le contexte d'une application web ?
> Dans ce contexte, un « secret » désigne les clés de chiffrement, les clés API, les clés SSH, les jetons, les mots de passe ou les certificats grâce auxquels les éléments disparates de l'infrastructure d'une application se connectent entre eux.

- Pourquoi est-il dangereux de commiter des secrets même dans un dépôt privé ?
> Même dans un dépôt privé, commiter des secrets (mots de passe, clés API, JWT) est dangereux car ils restent dans l’historique Git et peuvent être exposés par erreur, compte compromis ou forks. Les bonnes pratiques consistent à ne jamais les inclure dans le code, à utiliser des fichiers .env ignorés par Git et à gérer les secrets via des variables d’environnement ou un gestionnaire sécurisé.

- Comment détecter si des secrets ont déjà été leakés dans l'historique Git ?
> GitLeaks : outil open-source qui scanne l’historique Git pour repérer les secrets. `gitleaks detect --source ./repo`

- Que se passe-t-il si vous supprimez le fichier `.env` mais que le commit initial est conservé dans l'historique ?
> Si on met le fichier dans le .gitignore et qu'on supprime le fichier avant de le delete il ne pourra être supprimer lors du push. 