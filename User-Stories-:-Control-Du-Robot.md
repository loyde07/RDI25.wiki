### User Story 1 : Sélection du mode d'inspection  
**En tant** qu' opérateur,  
**je veux** pouvoir sélectionner un mode d'inspection pour le robot  
**afin de** l'adapter aux besoins spécifiques de ma mission et aux contraintes de l'environnement.  

**Critères d'acceptation :**  
- L'interface web doit permettre le choix entre trois modes : autonomie totale, suivi d'itinéraire, et contrôle à distance.  
- Chaque mode doit afficher ses options de configuration spécifiques.  
- Le mode sélectionné doit être enregistré et appliqué au robot.  

---

### User story 1.2 : choix de 


### User Story 2 : Inspection en autonomie totale  
**En tant qu'** opérateur,  
**je veux** que le robot puisse réaliser une inspection de manière entièrement autonome  
**afin de** minimiser l'intervention humaine et garantir une couverture complète de la zone définie.  

**Critères d'acceptation :**  
- Le robot doit pouvoir naviguer et éviter les obstacles de manière autonome.  
- Il doit effectuer des analyses de l’environnement (température, humidité, etc.).  
- Une cartographie préalable est requise pour garantir une inspection efficace.  
- L'opérateur doit pouvoir suivre l'avancement de l'inspection via l'interface web.  

---

### User Story 3 : Inspection avec suivi d'itinéraire  
**En tant qu'** opérateur,  
**je veux** définir un itinéraire précis que le robot doit suivre  
**afin de** garantir l’inspection de zones spécifiques selon mes priorités.  

**Critères d'acceptation :**  
- L'Opérateur doit pouvoir tracer un itinéraire sur une carte via l'interface web.  
- Le robot doit suivre l’itinéraire défini en respectant les points de passage.  
- L'Opérateur doit pouvoir ajuster l'itinéraire en fonction des conditions de l’environnement(obstacle sur la trajectoire, empêchant l'accès à la zone).  
- Le robot doit collecter et transmettre des données tout au long de son parcours.  

---

### User Story 4 : Contrôle à distance du robot  
**En tant qu'**opérateur,  
**je veux** pouvoir contrôler le robot à distance via une interface web  
**afin de** réaliser une inspection en temps réel et réagir immédiatement en fonction des données observées.  

**Critères d'acceptation :**  
- L'Operateur doit pouvoir déplacer le robot en temps réel via une interface web.  
- Une vue en direct de l’environnement via caméra et capteurs doit être disponible.  
- L’Operateur doit pouvoir déclencher des actions spécifiques (analyse de substances, mesures précises, etc.).  
- Une faible latence est requise pour assurer une réactivité optimale.  


---

### User Story 5 : Supervision et notifications  
**En tant qu'** opérateur,  
**je veux** recevoir des mises à jour en temps réel sur l'état de l'inspection  
**afin de** suivre la progression et être alerté en cas d'anomalie.  

**Critères d'acceptation :**  
- L’interface web doit afficher en temps réel les données du robot.  
- Des notifications doivent être envoyées en cas de problème détecté.  
- L'operateur doit pouvoir intervenir à distance en cas d’anomalie critique.  
