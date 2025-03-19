# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

* Administrateur :
 
**Rôle** : Responsable technique et gestionnaire du système.

**Missions principales** :

*  	Gérer les utilisateurs et leurs droits d’accès.
*  	Superviser l’état du robot et résoudre les éventuels problèmes techniques.
*  	Configurer et maintenir les serveurs et la base de données.
*  	Analyser les logs et l’historique des inspections.

 **Droits d’accès** :

 Accès total à toutes les fonctionnalités (robot, données, API, gestion des utilisateurs).

 Possibilité de modifier la cartographie et les paramètres d’inspection.

 Gestion des permissions et des mises à jour du système.



* Opérateur terrain : 

**Rôle**: Utilisateur qui contrôle le robot pour effectuer les inspections.

**Missions principales** :

*	Lancer une inspection en mode manuel / itinéraire / autonome.
*	Suivre les données en temps réel et analyser les capteurs.
*	Recevoir des alertes en cas d’anomalie détectée.
*	Modifier les paramètres de navigation et d’exploration.

**Droits d’accès** :
Contrôle du robot et des inspections.

Accès aux données et aux rapports d’inspection.


* Client connecté : 

**Rôle** : Consultation des résultats d’inspection pour la gestion du site.

**Missions principales** :

*	Visualiser l’état des infrastructures et la cartographie interactive.
*	Recevoir des alertes en cas d’anomalie détectée par le robot.
*	Accéder aux rapports d’inspection et statistiques.

**Droits d’accès** :

Accès en lecture seule aux rapports et cartographie.


# 2. EPICs

E01 : [Gestion des parcours du robot](https://github.com/loyde07/RDI25/wiki/EPIC-:-Gestion-du-Parcours-du-Robot)

E02 : [Contrôle du robot](https://github.com/loyde07/RDI25/wiki/EPICs-:-Contr%C3%B4le-du-Robot)

E03 : [Dashboard](https://github.com/loyde07/RDI25/wiki/EPICs-:Dashboard)

E04 : [Suivi des données en temps "réel"](https://github.com/loyde07/RDI25/wiki/EPICs:-Suivie-des-donn%C3%A9es)

# 3. User Stories
US - [Controle du robot](https://github.com/loyde07/RDI25/wiki/User-Stories-:-Control-Du-Robot)

US - [DashBoard](https://github.com/loyde07/RDI25/wiki/User-Stories-:-DashBoard)

US - [Suivie des données](https://github.com/loyde07/RDI25/wiki/User-Stories-:-Suivie-des-donn%C3%A9es-en-temps-r%C3%A9el)


_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté