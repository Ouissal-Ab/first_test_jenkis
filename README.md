# TP Jenkins : CI/CD Spring Boot + Docker

## Objectif

Automatiser la compilation et le déploiement d'une application Spring Boot avec Jenkins, Docker et un webhook GitHub.

## Captures d'écran

### 1. Application en ligne
![Application](screenshots/Image1.png)

L'application Spring Boot répond sur `http://localhost:8585`, avec le message d'origine.

### 2. Build #5
![Build 5](screenshots/Image2.png)

Build lancé manuellement et réussi, à partir de la branche `main` du dépôt GitHub.

### 3. Pipeline Console
![Pipeline Console](screenshots/Image3.png)

Graphe du pipeline : Git Clone, Build, Create Docker Image et Run sont réussis.

### 4. Stage View avant le webhook
![Stage View avant](screenshots/Image4.png)

Historique des premiers builds : les #2, #3 et #4 ont échoué, le #5 a réussi.

### 5. Stage View après le webhook
![Stage View après](screenshots/Image5.png)

Les builds #6 et #7 ont été lancés automatiquement après un `push` sur GitHub.

### 6. Webhook GitHub
![Webhook](screenshots/Image6.png)

GitHub a bien envoyé un `ping` et deux `push` à Jenkins, tous réussis.

## Conclusion

Un `push` sur GitHub déclenche automatiquement le pipeline Jenkins, sans action manuelle.