# EPICs : Contrôle du Robot

L’EPIC « Contrôle du robot » donne l’accès aux différentes modes de fonctionnement du robot d’inspection. Ces différents modes lui permettent de faire des inspections en autonomie, suivre un itinéraire ou le contrôler à distance. Une inspection représente le parcours que le robot va effectuer pour collecter une série de données. Ces données sont notamment des coordonnés, et à chacune, le robot mesure la température de l'environnement tout en analysant la présence d'obstacles, tels que des murs, dans sa trajectoire. En fonction des résultats, il ajuste son itinéraire pour éviter toute collision et poursuivre son inspection de manière optimale.

## Modes d'inspection proposés :

### 1. Mode d'autonomie totale :
- **Description** : Le robot fonctionne de manière entièrement autonome, sans intervention humaine directe. Dans ce mode, le robot utilise des algorithmes de navigation et de détection pour cartographier l'environnement, identifier des obstacles et choisir son itinéraire. Dans cette procédure le robot sera donc lancé avec une direction initiale, et à chaque déplacement dans l'espace, aura lieu une analyse pour définir les potentiels obstacles. Les direction disponibles seront mises à jours au fur à mesure pour permettre au robot de longer les murs.

- **Applications pratiques** : Ce mode est particulièrement utile dans les environnements à haut risque, où il est préférable d’éviter la présence humaine. Par exemple, dans les zones industrielles présentant des dangers, comme les usines chimiques, les zones irradiées, ou les zones de maintenance difficiles d'accès.
- **Avantages** : Réduit les risques pour les opérateurs humains, améliore l’efficacité, assure des inspections régulières sans nécessiter de surveillance constante.

### 2. Mode suivi d'itinéraire :
- **Description** : Ce mode permet de programmer un itinéraire spécifique que le robot doit suivre pour effectuer son inspection. L'utilisateur peut définir un chemin prédéfini, avec des points de passage et des zones d'intérêt à inspecter, ou même ajuster les priorités de l'itinéraire en fonction des conditions du moment.
- **Applications pratiques** : Idéal pour des environnements complexes ou nécessitant des déplacements précis à travers des infrastructures complexes, comme des tunnels, des bâtiments de grande taille ou des usines avec des routes de circulation spécifiques.
- **Avantages** : Permet une inspection ciblée avec une traçabilité de l'itinéraire, offrant une garantie de couverture complète et une documentation précise de l’inspection.

### 3. Mode de contrôle à distance via interface web :
- **Description** : Ce mode permet à l'utilisateur de contrôler en temps réel le robot à distance via une interface web. L'utilisateur peut manœuvrer le robot, le faire se déplacer dans des zones spécifiques, et effectuer des ajustements en temps réel, en fonction des résultats obtenus pendant l'inspection. L'interface offre des fonctionnalités telles que la visualisation de l’environnement en temps réel (via des caméras et capteurs du robot), la collecte de données sur les différents paramètres de l'environnement, et la possibilité de déclencher des actions spécifiques (par exemple, des analyses de substances, des tests de température, etc.).
- **Applications pratiques** : Utile pour des inspections en temps réel dans des environnements dynamiques ou dangereux, où une supervision humaine directe est nécessaire pour une prise de décision immédiate. Ce mode est souvent utilisé dans des situations où l’autonomie du robot n'est pas suffisante, ou lorsque des interventions humaines spécifiques sont requises.
- **Avantages** : Permet une grande réactivité en fonction des résultats de l’inspection, une interaction en temps réel avec les données collectées, et la possibilité de réagir instantanément à des anomalies détectées.

## Processus de sélection du mode :
L'utilisateur pourra accéder à un tableau de bord interactif via l'interface web pour sélectionner et configurer le mode d'inspection du robot. Voici comment cette fonctionnalité pourrait se dérouler :

### 1. Interface de sélection du mode :
- L'interface web présente une liste de modes d'inspection disponibles : autonomie, itinéraire pré-défini, ou contrôle à distance. L'utilisateur sélectionne le mode approprié en fonction de la situation.
- Des options de configuration supplémentaires sont proposées selon le mode choisi (par exemple, définir des points d'intérêt pour le mode itinéraire, ou paramétrer les capteurs du robot pour le mode autonome).

### 2. Paramétrage du mode :
- **Autonomie** : L'utilisateur peut définir des zones à inspecter, des priorités d'analyse, ou même des actions spécifiques que le robot doit exécuter.
- **Itinéraire** : L'utilisateur peut dessiner un itinéraire sur une carte virtuelle, ajuster les points de passage, et spécifier des zones particulières à inspecter en priorité.
- **Contrôle à distance** : L'utilisateur dispose de commandes de déplacement et d'action (par exemple, déplacement en avant/arrière, orientation, activation de capteurs spécifiques, etc.), et peut visualiser les résultats de l'inspection en temps réel via des flux vidéo et des mesures de capteurs.

### 3. Exécution et supervision :
- Une fois le mode sélectionné et paramétré, le robot commence l’inspection selon le choix de l'utilisateur. Si un mode autonome est sélectionné, l'utilisateur peut suivre en temps réel les progrès du robot via des mises à jour de son positionnement et de l'état de l'inspection. En mode suivi d'itinéraire ou de contrôle à distance, l'utilisateur peut intervenir directement pour ajuster la trajectoire du robot ou interagir avec les équipements de mesure.
- Des notifications peuvent être envoyées à l’utilisateur pour signaler des anomalies ou des événements importants, permettant une supervision et une prise de décision rapide.
- Sauf pour le mode contrôle à distance, le robot doit effectuer une cartographie du lieu avant d’y tracer un itinéraire ou pour avoir une salle à inspecter, celle-ci doit alors se trouver dans les données du site web.

## Conclusion
La fonctionnalité de choix du mode d'inspection permet une grande flexibilité et une personnalisation des opérations d'inspection en fonction des besoins de l'utilisateur et des conditions spécifiques de l'environnement. Que ce soit pour une inspection autonome, un suivi précis d'un itinéraire, ou une supervision directe via contrôle à distance, cette fonctionnalité garantit que le robot pourra être utilisé de manière optimale dans tous types de situations industrielles, en maximisant l'efficacité, la sécurité et la réactivité.
