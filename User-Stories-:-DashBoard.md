## User Stories – Gestion des accès et permissions par utilisateur
### Admin
* US 1.1 : En tant qu’administrateur, je veux pouvoir créer, modifier et supprimer des comptes utilisateurs afin de gérer les accès à la plateforme.

* US 1.2 : En tant qu’administrateur, je veux pouvoir attribuer des rôles (opérateur, visiteur) avec des permissions spécifiques afin de sécuriser l’accès aux fonctionnalités.

* US 1.3 : En tant qu’administrateur, je veux pouvoir assigner des utilisateurs à des locaux spécifiques afin de restreindre leur accès aux inspections d’un local précis.

* US 1.4 : En tant qu’administrateur, je veux voir l’historique des connexions et des actions des utilisateurs afin d’assurer la traçabilité et la sécurité du système.

### Opérateurs
* US 2.1 : En tant qu’opérateur, je veux pouvoir lancer une inspection sur un local autorisé afin de vérifier son état.

* US 2.2 : En tant qu’opérateur, je veux enregistrer les résultats de l’inspection (température, durée, anomalies détectées, etc.) afin de garder une trace de l’intervention.

* US 2.3 : En tant qu’opérateur, je veux pouvoir consulter l’historique des inspections des locaux auxquels j’ai accès afin d’analyser les précédentes données.

* US 2.4 : En tant qu’opérateur, je veux pouvoir exporter les résultats des inspections que j’ai réalisées afin de les partager avec d’autres parties prenantes.

### Visiteurs
* US 3.1 : En tant que visiteur, je veux pouvoir consulter des informations générales sur le robot d’inspection afin de comprendre son fonctionnement.

* US 3.2 : En tant que visiteur, je veux voir les inspections passées d’un local sans détails techniques (excluant anomalies et données précises) afin d’avoir une vision globale des interventions.

* US 3.3 : En tant que visiteur, je veux voir les graphiques de tendances des inspections (sans données critiques) afin d’observer l’évolution des conditions des locaux.
* US 3.4 : En tant que visiteur, je ne veux pas pouvoir réaliser d’inspection afin de garantir l’intégrité du système.