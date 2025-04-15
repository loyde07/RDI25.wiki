# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Présentation et justification du serveur choisi : Le serveur choisi est une VPS OVH fournie par l'école. Ce serveur est une solution adaptée car elle permet de gérer plusieurs conteneurs Docker pour les différents services (frontend, backend, base de données, etc.). Il dispose de ressources suffisantes pour héberger le site et gérer les requêtes des utilisateurs, avec une bonne capacité de scalabilité pour s'adapter aux besoins du tournoi.

Configuration matérielle : La VPS possède un processeur performant, une quantité suffisante de RAM et un espace disque évolutif, ce qui permet d'assurer un hébergement stable pour l'ensemble des services.

Prix : La VPS OVH est un choix économique dans ce cas, car elle est fournie par l'école, permettant de limiter les coûts pour le projet. Si des services supplémentaires sont nécessaires (comme une plus grande capacité de stockage ou de RAM), des options de mise à niveau sont disponibles.

Garanties fournies par le fournisseur : OVH offre une garantie de disponibilité, une sécurité élevée et des options de gestion et de maintenance du serveur. Leur support technique est accessible en cas de besoin.

## 2. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Le fournisseur choisi est OVH, une entreprise reconnue pour la qualité de ses services d'hébergement. La VPS fournie par OVH dispose de ressources suffisantes pour héberger plusieurs services, tout en étant à un prix abordable pour les étudiants. Les garanties d'OVH incluent une disponibilité stable et des mises à jour régulières pour assurer la sécurité des serveurs.

## 3. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

Schéma et explication de la méthodologie de déploiement du code sur le serveur : Le déploiement du code se fait à partir d'un dépôt Git, où le code source est mis à jour régulièrement. Le processus de déploiement se fait manuellement pour l'instant, avec des mises à jour effectuées à chaque modification importante du code. Les étapes du déploiement incluent :

- Mise à jour du code source depuis le dépôt Git sur la VPS.

- Reconstruction des conteneurs Docker nécessaires (frontend, backend, MongoDB).

- Test de l'application pour s'assurer que tout fonctionne correctement.

- Mise à jour des services en ligne avec la nouvelle version.

Outils utilisés :

 -Git pour le versioning du code.

- Docker pour la gestion des conteneurs.

- Nginx pour gérer le serveur web.

- Certbot pour générer des certificats SSL pour la sécurité.

Automatisation : Actuellement, il n'y a pas d'automatisation en place. Le processus de déploiement est manuel, mais une automatisation pourrait être mise en place à l'avenir avec des outils comme Jenkins ou GitLab CI/CD.
## 4. Automatisation (CI/CD)

CI/CD (Continuous Integration/Continuous Deployment) : Pour l'instant, aucune automatisation n'est mise en place. Cependant, à l'avenir, il serait pertinent d'intégrer des outils d'intégration et de déploiement continu (CI/CD) pour automatiser le processus de mise à jour du code et le déploiement des nouvelles versions sur la VPS. Des outils comme Jenkins, GitLab CI ou GitHub Actions pourraient être utilisés pour gérer les tests, la construction et le déploiement du code de manière automatisée. Cela permettrait de réduire les erreurs humaines et d'assurer une mise à jour continue et fluide du projet.
