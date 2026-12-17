# Hello World - AWS SAM

## Présentation

Application serverless en Python développée dans le cadre
de la formation FMS Academy.

Elle expose une API REST avec Amazon API Gateway,
reliée à une fonction AWS Lambda.

## Technologies

- Python 3.12
- AWS SAM CLI
- AWS Lambda
- Amazon API Gateway
- AWS CloudFormation
- Docker
- Git et GitHub

## Fonctionnement

La route GET /hello retourne la réponse JSON suivante :

```json
{"message": "hello everyone!"}
```

## Prérequis

- Python 3.12
- AWS CLI configuré
- AWS SAM CLI
- Docker pour les tests locaux
- Un rôle IAM autorisé pour Lambda

## Déploiement sur AWS

```powershell
sam build
sam deploy --guided
```

La région utilisée est eu-west-3 (Paris).
L'URL de l'API est disponible dans les sorties CloudFormation.

### Endpoint AWS

- Méthode HTTP : GET
- Route : /hello
- URL : https://ru133iat8i.execute-api.eu-west-3.amazonaws.com/Prod/hello

Cet endpoint est disponible tant que la stack AWS est déployée.
Son URL peut changer lors d'un nouveau déploiement.

## Tests locaux

```powershell
sam local invoke HelloWorldFunction
```

Pour démarrer l'API localement :

```powershell
sam local start-api
```

URL : http://127.0.0.1:3000/hello

## Synchronisation avec AWS

```powershell
sam sync --watch
```

Cette commande est réservée au développement.

## Configuration IAM

Le projet utilise un rôle IAM existant fourni
par FMS Academy.

Le fichier samconfig.toml est conservé localement
et exclu du dépôt Git.

## Suppression des ressources AWS

```powershell
sam delete
```

La stack sam-app a été supprimée avec succès à la fin
du tutoriel. L'ancien endpoint AWS n'est donc plus accessible.
L'application peut être redéployée avec AWS SAM.

## Documentation

[Tutoriel officiel AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started-hello-world.html)