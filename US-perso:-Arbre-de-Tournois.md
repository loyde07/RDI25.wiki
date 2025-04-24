# US Story

En tant que visiteur ou joueur, je souhaite visualiser l’arbre du tournoi afin de suivre la progression de la compétition et connaître les prochains matchs.

# Valeur du client

Permettre aux spectateurs et joueurs de consulter visuellement les affrontements du tournoi et suivre l'évolution des résultats, ce qui rend le site plus dynamique, transparent et engageant.

# Description

Permet l'affichage dynamique d'un arbre de tournoi généré automatiquement, où les équipes sont placées aléatoirement en première phase. Ce bracket s'affichera dans une page publique du site, sans intéraction possible pour les visiteurs. Il affichera les matchs en cours et passés en fonction des données de la DB (équipe, score, gagnants).

Lorsque le visiteur cliquera sur le bouton tournois il verra l'arbre des tournois complet, les équipes placées dans chaque match, les scores et le gagnant s'il y a .

# Visuelle

<img width="535" alt="image" src="https://github.com/user-attachments/assets/9c797e17-fc5f-4498-8d9d-833fdeb1e37b" />


# Critère d'acceptation (scénario)

Scénario 1 --> Affichage de l'arbre:

* Étant un visiteur
* Quand je vais sur /tournament
* Alors je vois les équipes placées dans l’arbre du tournoi
* Et les matchs sont créés en paire (2 équipes par match)
* Et le nom de chaque équipe est visible

Scénario 2 --> Résultat visible
      
* Quand un gagnant est défini via l’interface admin
* Ce gagnant est affiché de manière visuelle dans l’arbre (ex : couleur différente, surlignage)

Scénario 3 -->  Cas d'erreur

* Si un nombre impair d’équipes est inscrit
* Le tournois ne peux commencer 




   

