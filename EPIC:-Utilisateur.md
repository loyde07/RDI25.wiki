# Description de l'EPIC

L'EPIC consiste à permettre à un **utilisateur** non connecté de créer un compte sur la plateforme via un formulaire d'inscription, en stockant ses informations de manière sécurisée dans la base de données, avec association à une école existante. Cette fonctionnalité est le point d’entrée essentiel pour accéder aux autres services tel que l'inscription ou l'adhésion à une team sur la plateforme.
Cet EPIC vise à implémenter le processus complet d'inscription d’un utilisateur . Il comprend la création d’un formulaire React, la communication avec une API Express, le traitement des données en backend avec gestion des fichiers, et l’enregistrement sécurisé de l’utilisateur dans MongoDB. L’utilisateur pourra ainsi accéder à son espace personnel, avec un profil associé à une école et une team, et modifier ses informations par la suite.

## Page d'inscription

C'est un formulaire contenant plusieurs champs qui sont les suivants:
- le nom : NOM du nouvel utilisateur connecté
- le prénom : PRENOM du nouvel utilisateur connecté
- l'email: EMAIL qui doit être unique, servant à l'authentification de l'utilisateur concerné.
- le mot de passe: MOT DE PASSE exigeant de respecter les règles conventionnelles d'introduction d'un mot de passe à savoir : 
  - contenir une majuscule
  - posséder au moins un chiffre
  - posséder au moins un caractère spécial
  - posséder au moins 8 caractère
  d'autant plus que le mot de passe sera lui chiffrer dans la base de données

Une fois les informations entrées et valides, un bouton de confirmation vous redirige vers la page du compte nouvellement crée

## Page de connexion

Permet à un utilisateur possédant déjà un compte de venir entrée ses informations afin d'accéder aux services de la platform. Elle comprend les champs `email` et `mot de passe` permettant d'identifier l'utilisateur connecté. Tout comme pour la page d'inscription un bouton **se connecter** pour redirigé l'utilisateur vers sa page de compte.

## Page du compte 

La page où un utilisateur connecté peut voire toutes ses informations de compte (le nom, le prénom et l'email), elle offre également la possibilité à un utilisateur de modifier son profil sous forme d'un formulaire avec les champs similaire en changeant les valeurs tantôt cité en plus du mot de passe. Le joueur peut également importer un logo qui remplacera l'image par défaut.  


  

 

