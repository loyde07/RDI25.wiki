## US215 En tant que joueur inscrit, je veux pouvoir créer ma team ou en rejoindre une existante afin de participer à des match.

### Valeur du client
 
Permet aux joueurs de s’organiser avant un tournoi :

- Créer leur propre équipe (flexibilité, autonomie)

- Rejoindre une équipe déjà existante (rapidité, entraide)

- Préparer la participation aux tournois (condition préalable)

Cela renforce l’engagement, la préparation des compétitions et donne vie à l’écosystème eSport de la plateforme.



### Description textuelle

[analyse US](https://github.com/loyde07/RDI25/issues/14)

Description textuelle claire et complète
Cette fonctionnalité permet à un joueur authentifié de :

- Créer une équipe s’il n’en a pas encore :

    - Il renseigne un nom d’équipe (unique), un logo (optionnel), et devient automatiquement membre (et éventuellement capitaine).

- Rejoindre une équipe existante, affichée dans une liste si elle est ouverte et non complète.

Une équipe ne peut contenir que 5 joueurs maximum.

L’objectif est de permettre aux joueurs de se constituer en équipes avant le début d’un tournoi, condition préalable à leur participation aux matchs (US liée).

 **Début de la fonctionnalité** :
Le joueur est connecté à son compte et ne fait partie d'aucune équipe.

 **Fin attendue** :
Le joueur est désormais lié à une équipe (soit en tant que créateur, soit en tant que membre),

L'équipe est mise à jour dans la base, et visible dans le profil du joueur.


### Maquette
une description textuelle claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
les US sont bien découpées. Une US devrait porter sur un (et un seul) ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
la référence aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
les critères d'acceptation clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)
Fournir également (probablement dans le gestionnaire de tâches) avant d'implémenter :

une découpe en tâches techniques avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, ...
la complexité/durée estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté