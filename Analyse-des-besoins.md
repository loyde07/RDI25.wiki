# Résumé coaching 2a

```diff
+ Dans le wiki, le contexte du projet est présenté : présentation du client, son domaine d'activité, son métier,…
+ Dans le wiki, le besoin du client est bien décrit
+ L'objectif / la valeur ajoutée du projet pour le client est correctement identifiée dans le wiki. L'intérêt de ce projet est mis en avant.
+ Il est expliqué également comment il se débrouille actuellement.
+ Les alternatives existantes sont présentées  et comparées. 
+ Les contraintes sont listées dans le wiki

+ Des contacts réguliers ont été pris avec le client.
+ Les contacts avec le client et les décisions discutées sont décrits dans le wiki.
+ Le client a testé le site et donné son feedback, qui a été pris en compte.
```

# 1. Description du Client

 
## 1.1 Présentation du client 
**Nom de l’entreprise**: TechInspect Solutions

**Domaine d’activité** : Inspection automatisée et supervision industrielle

**Description**
TechInspect Solutions est une entreprise spécialisée dans le développement de solutions robotiques pour l’inspection et la supervision d’environnements industriels. Ses clients incluent des sociétés dans l’aérospatiale, l’énergie, la logistique et les infrastructures critiques.

**Besoins du client**
L’entreprise cherche à déployer un robot d’inspection autonome capable de cartographier, analyser et surveiller les installations en temps réel. L’objectif est de réduire les interventions humaines dans les zones difficiles d’accès et d’améliorer la maintenance prédictive grâce à des données collectées en continu.


## 1.2 Contacts avec le client

### 1.2.1 Organisation des interactions avec le client

### 1.2.2 Compte-rendu de tous les contacts avec le client
 
_[prises de notes importantes, à mettre sur le wiki, même si brouillonnes, sous quelque forme que ce soit]_


| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|   12/02      |       Présentation initiale du projet, besoins du client (robot autonome pour inspection, suivi des données en temps réel).      |Intéressé par l'approche MERN + Firebase, insiste sur la robustesse de la cartographie et la latence minimale.
|     19/02         |     Démo de l’interface maquette (contrôle du robot, statistiques, carte interactive). Discussion sur l’architecture technique.                |               Apprécie l’ergonomie du dashboard, demande une meilleure visualisation des données du capteur en temps réel.     | 
|              |                       |                    |


# 2. Description du Projet

## 2.1 Contexte


Dans le secteur industriel, l'inspection et la supervision des infrastructures sont essentielles pour assurer la sécurité et la maintenance des installations. Actuellement, ces opérations sont majoritairement réalisées manuellement, ce qui peut être coûteux, chronophage et risqué pour les opérateurs travaillant dans des environnements dangereux (usines, entrepôts, tunnels, centrales électriques).
L’objectif de ce projet est de concevoir un robot d’inspection autonome et connecté, capable de cartographier son environnement et de collecter des données en temps réel, tout en étant contrôlable via une interface web interactive.

## 2.2. Description du besoin 

Problème actuel
 Méthodes d’inspection manuelles → Temps et coûts élevés.
 Risque humain → Interventions dans des environnements dangereux.
 Absence de données en temps réel → Décalage entre l'inspection et l'analyse.
 Pas de cartographie numérique → Difficulté à analyser les espaces inspectés.
 Besoins du client
 Automatiser les inspections pour réduire les risques et les coûts.
 Avoir un système connecté et en temps réel pour la surveillance.
 Générer une cartographie dynamique du site inspecté.
 Collecter et analyser les données via une interface web ergonomique.


## 2.3. Solution imaginée avec le client 

Contrôle du robot → Sélection du mode (Autonome / Itinéraire préprogrammé / Télécommandé).
Cartographie interactive → Création d’une carte dynamique du site inspecté.
Surveillance des données capteurs → Température, distance, obstacles détectés.
 Historique & Rapports → Archivage et export des inspections précédentes.
 Maquettes prévues
 Interface web de contrôle du robot.
 Carte dynamique affichant l’environnement cartographié.
 Tableau de bord avec statistiques en temps réel


## 2.4. Objectif / valeur ajoutée du projet pour le client 
Automatisation & Sécurité → Réduction des risques humains.
 Inspection en temps réel → Données accessibles immédiatement.
 Cartographie dynamique → Suivi précis des infrastructures.
 Optimisation des coûts → Réduction des interventions manuelles.
Le projet permet donc d’améliorer la gestion des infrastructures industrielles en optimisant la surveillance et l’analyse des inspections.


## 2.5. Contraintes 

Budget limité → Solutions open-source privilégiées.
Utilisation obligatoire d’un Raspberry Pi Pico W.


## 2.6. Alternatives existantes
 

Inspection manuelle | Facile à mettre en place | Risque humain, temps élevé, coûts élevés
-- | -- | --
Drones d’inspection | Autonomie aérienne, vision élargie | Coût très élevé, durée de vol limitée
Robot autonome sur roues (Projet actuel) | Sécurisé, temps réel, cartographie interactive | Nécessite des capteurs et de l’IA pour éviter les   obstacles


## 2.7. Objectifs long terme de ce projet 

Évolutivité → Ajouter plus de capteurs (caméra thermique, capteur de gaz).
 Maintenance → Documentation et mises à jour logicielles prévues.
 Optimisation IA → Améliorer la reconnaissance des environnements et l’autonomie du robot.
 Portabilité → Adapter la solution pour d’autres secteurs (agriculture, médical, sécurité).

## 2.8. Présentation des principes de conception UI et du Design

_[Explication de l'ergonomie de votre interface utilisateur, en référence aux principes vus au cours théorique, Contraintes/choix du client, maquettes du site, polices/palettes choisies, ...]_ 

