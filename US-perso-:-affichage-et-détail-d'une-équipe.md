US PERSO de Mayala-Luneko Loyde

## Us perso : 

## US-03 — En tant que visiteur, je souhaite pouvoir visualiser différentes équipes afin de consulter rapidement les membres et la composition de chacune.

## Valeur du client 

Cela permet au visiteur d'obtenir rapidement des informations précises sur une équipe comme son nom, son logo, ainsi que la liste complète de ses membres avec leurs prénoms, noms et écoles respectifs. Elle favorise une navigation fluide et ciblée, tout en mettant en avant l'identité de chaque équipe.

 
## Description textuelle 

Cette fonctionnalité permet à un visiteur de consulter les informations d’une équipe sélectionnée (par un clic) dans le carrousel. Lorsqu'un visiteur clique sur le logo d’une équipe dans le carrousel, une section s’affiche avec :

* Le nom complet de l’équipe
* Son logo
Une liste de tous ses membres, incluant pour chacun : 
* le prénom
* le nom
* et l’établissement scolaire (école)

Cette section est affichée sous le carrousel, avec une mise en page. Chaque changement de sélection dans le carrousel met automatiquement à jour les informations affichées. 

**Début de la  fonctionnalité: **
Elle commence au moment où le visiteur clique sur le logo d’une équipe affichée dans le carrousel.
**Fin de la fonctionnalité:**
Elle se termine lorsque le visiteur fini de consulter les détails affichés de l’équipe sélectionnée et peut librement revenir ou changer de sélection via le carrousel

### **Références aux autres US liées**
US-01 : Affichage du carrousel des équipes (prérequis).
US-02 : Navigation dans le carrousel via les flèches directionnelles

## Critères d’acceptation :

- L’utilisateur peut cliquer sur un logo d’équipe visible dans le carrousel.
- Lorsqu’une équipe est sélectionnée, une section s’affiche sous le carrousel.
- La section contient : le nom de l’équipe, son logo, et la liste des membres.
- Chaque membre est listé avec son nom, prénom, et école.
- Le changement de sélection met à jour automatiquement les données affichées.

Petit scénario explicatif :

Le visiteur voit le carrousel avec plusieurs équipes. Il clique sur une équipe qui attire son attention. Automatiquement, les informations de cette équipe apparaissent sous le carrousel. Il peut lire la liste des membres, identifier les écoles représentées. Il clique sur une autre équipe, les infos se mettent à jour instantanément et rebelote. 

## Tâches Techniques: 

**Librairies utilisées : **

* React (front)
* Axios (requêtes API)
* Mongoose (MongoDB)
* Express (serveur)

**Endpoints API : **

GET /teams -> récupération des logos 



 
 