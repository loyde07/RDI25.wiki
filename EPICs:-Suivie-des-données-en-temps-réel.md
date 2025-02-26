L’EPIC « suivi en temps réels des données transmises par le robot » permet à un utilisateur d’observer et de visualiser en direct les données relevées par le robot d’inspection lors de ses déplacements. Cela inclut donc la génération de manière synthétique de l’environnement prêt à être exploré, l’affichage en temps réel des relevés de température et d’humidité des différents endroits de la pièce, la cartographie progressive des zones inspectées avec une mise à jour dynamique et la visualisation des obstacles détectés et de leur esquive par le robot par le biais d’une caméra intégrée dans le robot. 

## Interface utilisateur interactive pour la visualisation des données

Une interface web  sera développée, permettant aux utilisateurs de visualiser et d’accéder en temps réel aux données transmises par le robot d’inspection, en fonction de leurs besoins et préférences. Cette interface offrira les options suivantes :

*  	Personnalisation des types de données affichées : L'utilisateur pourra choisir les informations spécifiques à suivre, telles que la température, l'humidité, les anomalies détectées, les obstacles rencontrés, ou encore la trajectoire suivie par le robot, selon les priorités de l’inspection.

*  	Affichage dynamique sur une carte interactive : Une carte interactive mettra en évidence le parcours effectué par le robot, tout en montrant en temps réel les zones encore à explorer. Cette carte se mettra à jour en continu pour une visualisation actuelle de la progression de l’inspection.

* 	Vue immersive du trajet du robot via caméra embarquée : L'utilisateur pourra visionner en direct le trajet du robot à travers sa caméra intégrée, offrant ainsi une perspective en temps réel de ce que le robot "voit" dans son environnement.
 
* 	Système d’alertes en temps réel : L'interface intègrera un système d’alertes (des notifications) pour informer immédiatement l'utilisateur des anomalies rencontrées par le robot, telles que des obstacles, des variations de température anormales ou d'autres éléments. 

## Processus  d’observation en temps réel du robot

Le processus d'observation en temps réel offre à l'utilisateur la possibilité d’accéder aux informations affichées et de choisir la manière dont il souhaite suivre l'inspection. Ce processus se déroulerait probablement en trois étapes principales :

### Visualisation directe du robot dans la pièce

Dès que l'utilisateur se connecte à l'interface, il peut suivre en temps réel les déplacements du robot. L'environnement est représenté à travers une carte interactive. Par défaut, l'interface affiche le parcours du robot ainsi que la création progressive de la carte de la pièce en la  mettant à jour dynamiquement au fur et à mesure de sa progression, sans nécessiter de filtrage préalable. Cette vue initiale permet à l'utilisateur de suivre les actions du robot, son itinéraire et ses déplacements sans avoir à choisir d'options spécifiques au début.

### Personnalisation de l'observation
À tout moment, l'utilisateur peut choisir de filtrer les informations qu'il souhaite observer. Cela inclut la possibilité de voir uniquement certains types de données, comme les températures relevées dans la pièce, les niveaux d'humidité, ou encore les obstacles détectés par le robot.. En parallèle, l'utilisateur peut activer la caméra embarquée du robot pour voir ce qu'il perçoit à travers ses yeux, en visualisant l'environnement sous le même angle que le robot.

L'interface permet également de personnaliser la visualisation des données en fonction des zones d'intérêt, en cliquant directement sur celles-ci, afin que l'utilisateur puisse se concentrer sur les informations les plus pertinentes en fonction de ses besoins spécifiques durant l'inspection.
Par exemple, si l'utilisateur souhaite observer la température d'une zone spécifique, il peut appuyer sur l'endroit correspondant sur la carte pour voir les données de température pour cette zone, tout en continuant à suivre le robot en mouvement. Il peut choisir de voir uniquement la trajectoire du robot ou bien les images en direct capturées par la caméra du robot, lui offrant ainsi une vue immersive de ce que le robot observe dans la pièce.

### Suivi et ajustement des actions du robot
L'utilisateur peut ensuite observer l'évolution en temps réel du robot ainsi que les des données relevé et être informé des éventuelles anomalies ou obstacles. Par exemple, si une anomalie est détectée ou si un obstacle est sur le chemin du robot, l'utilisateur recevra une notification en temps réel. Il pourra également voir les ajustements de trajectoire faites par le robot ou lancer une action corrective, comme modifier son trajet si celui-ci rencontre une difficulté ou doit changer de direction.

## Conclusion  

Cet EPIC permet à l'utilisateur de suivre les déplacements du robot et d'accéder aux données collectées en direct via une interface web interactive. L'utilisateur peut personnaliser l'affichage des informations et visualiser la progression du robot en temps réel, avec une vue immersive grâce à la caméra embarquée. Un système d'alertes en temps réel et des outils de navigation offrent un contrôle complet et une interaction dynamique avec le robot pendant l'inspection.
