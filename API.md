# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API
--> Ressources : 
- locaux
- users
- cartes

--> Nommages en camelCase car utilisation de JS

--> Technologies

MongoDB pour une base NoSQL flexible

Express.js pour la gestion des routes et middleware

Node.js pour le backend asynchrone

React pour le frontend (si pertinent à mentionner)

## 2. Documentation de l'API
avec Postman ( bientot Swagger)

GET /api/locals/


POST /api/locals/
{
    "nom": "local 203",
    "tempMoy": "24",
    "carte": "exemple.com/image"
}

PUT /api/locals/:id

DELETE /api/locals/:id


Principes REST 
  - endpoint clairs ex: /api/locals
  - utilisation verbes HTTP : get, post, put, delete
  - réponses JSON
  - status HTTP pour chaque requête

## 3. Outils utilisés pour développer et tester l'API 

curl -X GET http://localhost:5000/locals/
