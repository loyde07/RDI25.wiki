# Rapport test unitaire | Epic Register

Intervenant: **Ali Diallo**, **Alhssanesanee Diallo**, **Hassan Diallo** et **Boubacar**

## Outil de test

- **Vitest**
- **jsdom**
- **React Testing Library**

Les tests ont été réalisé à l'aide de **Vitest**, un framwork de test  adapté aux projets en Vite. J'utilise la configuration **jsdom** pour simuler le DOM, ce qui permet de tester des composants React comme s'ils étaient exécutés dans une vraie page web

Pour l'écriture des tests, la librairie `React Testing Library`, pour créer de l'interaction réalise. La configuration de couverture génère un dossier `./coverage` dans lequel se trouve un rapport sur le **coverage** des page testé

## Rapport  de tests
### 1. Nombre de tests exécutés

Au total, **112 tests unitaires** ont été exécutés avec succès sur trois fichier de test:
- [LoginPage.test.jsx](https://github.com/loyde07/RDI25/blob/tests/register/web_frontend/src/pages/LoginPage.test.jsx) : 6 tests    
- [LoginPage.test.jsx](https://github.com/loyde07/RDI25/blob/tests/register/web_frontend/src/pages/SignUpPage.test.jsx) : 21 tests
- [EditProfilePage.jsx](https://github.com/loyde07/RDI25/blob/tests/register/web_frontend/src/pages/EditProfile.test.jsx) : 85 tests

Tout les tets sont passés sans échec **112/112**

### 2. code coverage

## Coverage des pages testé
![image](https://github.com/user-attachments/assets/f3b51294-8eb2-457a-8ae0-1ccc16774535)
![image](https://github.com/user-attachments/assets/44f3e427-2443-4096-9f50-185abb52420e)
![image](https://github.com/user-attachments/assets/3fd70109-0ca7-4bc2-ae36-9e375e829e33)

## explications

- Les tests couvrent quasi 100% de la page démontrant bien le fait que chaque cas de figure à été simuler et parcoure bien la totalité des situation dans lequel la page peut être amené à se trouvé. Le pourcentage manquant est la même pour chacune des pages testé à savoir le cas où l'envoie s'est bien déroulé mais qu'il y a eue une **erreur coté serveur**. ce qui va au delà des cas de tests réalisé ici.


![image](https://github.com/user-attachments/assets/9ead1964-1a12-4a67-83b0-5a54cfee75b2)


- A savoir aussi que chacun des trois fichier passent par une validation avant envoie vers la base de données, fichier qui valide si les valeurs entrées dans le formulaires sont conforment aux conventions qui leurs sont propres.

![image](https://github.com/user-attachments/assets/bfa63197-892c-44b1-bf2c-52e500d450e4)

- Les tests couvrent également l'utilisation complètes des composant qui sont utilisé dans les pages pour les pages, par exemples celle-ci concerne la personnalisation d'input pour les champs des formulaires. les fichier  grisé sort du domaine qui couvrent l'épic et sont plus général donc non testé.

![image](https://github.com/user-attachments/assets/2344c051-aa85-4744-b151-f776ad337073)

## Tableau des tests

### Test Pour la page de connexion

| Cas testé                                         | Entrée                                                              | Comportement attendu                                                                 | Type      |
|--------------------------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------------------------------|------------------|
| Rendu initial                                    | Aucun                                                              | Les champs email, mot de passe et le bouton de connexion sont présents              | Test de rendu    |
| Email vide                                       | Mot de passe : `Password123!`                                      | Affichage du message "Veuillez remplir tous les champs"                             | error |
| Email invalide                                   | Email : `invalidemail`, Mot de passe : `Password123!`              | Affichage du message "Veuillez entrer une adresse email valide"                     | error |
| Mot de passe vide                                | Email : `user@mail.com`                                            | Affichage du message "Veuillez remplir tous les champs"                             | error |
| Connexion avec champs valides                    | Email : `user@mail.com`, Mot de passe : `Password123!`             | La fonction `login` est appelée avec les bons arguments                             | succes |
| Mauvais mot de passe              | Email : `user@mail.com`, Mot de passe : `WrongPassword`            | Affichage du message d’erreur "Identifiants incorrects"                             | error |

### Tests pour la page d'inscription

| Cas testé | Entrée | Sorties | Type (success/error) |
|-----------|--------|---------|----------------------|
| Affichage des champs de formulaire | - | Tous les champs (Nom, Prénom, Pseudo, Email, Mot de passe, École, Niveau) et bouton "S'inscrire" sont affichés | Test de rendu|
| Nom trop court | Nom = "D" | "Le nom doit contenir au moins 2 caractères" | Error |
| Prénom avec trait d'union valide | Prénom = "Jean-Luc" | `mockSignup` est appelé | Success |
| Prénom trop court | Prénom = "J" | "Le prénom doit contenir au moins 2 caractères" | Error |
| Pseudo trop court (2 caractères) | Pseudo = "jo" | "Le pseudo doit contenir entre 3 et 20 caractères" | Error |
| Pseudo trop long (21 caractères) | Pseudo = "a".repeat(21) | "Le pseudo doit contenir entre 3 et 20 caractères" | Error |
| Pseudo uniquement numérique | Pseudo = "123456" | "Le pseudo ne peut pas être uniquement composé de chiffres" | Error |
| Pseudo avec caractères invalides | Pseudo = "john@doe" | "Le pseudo ne peut contenir que lettres, chiffres, tirets et underscores" | Error |
| Champs vides | Tous champs vides | "Veuillez remplir tous les champs" | Error |
| Email invalide | Email = "invalidemail" | "Veuillez entrer une adresse email valide" | Error |
| Email avec sous-domaine valide | Email = "john@sub.domain.com" | `mockSignup` est appelé | Success |
| Mot de passe trop court (3 caractères) | Mot de passe = "123" | "Le mot de passe doit contenir au moins 6 caractères" | Error |
| Mot de passe sans majuscule | Mot de passe = "password123!" | "Le mot de passe doit contenir au moins une majuscule" | Error |
| Mot de passe sans chiffre | Mot de passe = "Password!" | "Le mot de passe doit contenir au moins un chiffre" | Error |
| Mot de passe sans caractère spécial | Mot de passe = "Password123" | "Le mot de passe doit contenir au moins un caractère spécial" | Error |
| Mot de passe identique au pseudo | Pseudo = "John_12", Mot de passe = "John_12" | "Le mot de passe ne doit pas être identique au pseudo ou à l'email" | Error |
| Mot de passe identique à l'email | Email = "john@example.com", Mot de passe = "john@example.com" | "Le mot de passe ne doit pas être identique au pseudo ou à l'email" | Error |
| Mot de passe avec espaces | Mot de passe = "Pass word123!" | "Le mot de passe ne doit pas contenir d'espaces" | Error |
| Mot de passe trop long (>20 caractères) | Mot de passe = "Passwwwwwwwwwwwwwwwwwwwwwwwwwwwwwword123!" | "Le mot de passe ne doit pas dépasser 20 caractères" | Error |
| École non sélectionnée | École non choisie | "Veuillez remplir tous les champs" | Error |
| Niveau non sélectionné | Niveau non choisi | "Veuillez remplir tous les champs" | Error |
| Erreur backend (email déjà utilisé) | - | "Adresse email déjà utilisée" | Error |
| Bouton désactivé pendant le chargement | `isLoading` = true | Bouton désactivé et loader affiché | Success |


### Tests pour la page de modification de profil

Voici le tableau récapitulatif des tests unitaires pour le fichier `EditProfilePage` :

| Cas testé | Entrée | Sorties | Type (success/error) |
|-----------|--------|---------|----------------------|
| Affichage des données utilisateur | - | Tous les champs pré-remplis avec les données utilisateur (Nom, Prénom, Pseudo, École, Niveau) et bouton "Enregistrer" | Test de rendu|
| Test noms valides (23 cas) | Ex: "Jean", "Jean-Pierre", "Lévesque" | `mockUpdateUser` appelé | Success |
| Test noms invalides (23 cas) | Ex: "D", "O'Connor", "Smith!", "👑Martin" | Messages d'erreur spécifiques ("Nom invalide", "2 caractères min", etc.) | Error |
| Test prénoms valides (20 cas) | Ex: "Alice", "Jean-Pierre", "Léa" | `mockUpdateUser` appelé | Success |
| Test prénoms invalides (20 cas) | Ex: "A", "O'Connor", "Robert2" | Messages d'erreur spécifiques ("Prénom invalide", "2 caractères min", etc.) | Error |
| Test pseudos valides (22 cas) | Ex: "_Jean_", "Xx_Jean_xX", "jean-dupont" | `mockUpdateUser` appelé | Success |
| Test pseudos invalides (22 cas) | Ex: "J3@n", "42", "👑Jean", "jéan" | - | Error |
| Affichage des écoles | - | 4 options visibles (EPHEC, ULB, UCL, VUB) | Success |
| Sélection d'école | École = "ULB" | `mockUpdateUser` appelé avec ecole_id: "456" | Success |
| Affichage des niveaux | - | 24 options visibles (Iron 1 à Immortal 3) | Success |
| Sélection de niveau | Niveau = "3" (Bronze 1) | `mockUpdateUser` appelé avec niveau: "3" | Success |
| Tests mots de passe valides (6 cas) | Ex: "Abcdef1!", "A1!abc", "MøtDeP@ss1!" | `mockUpdateUser` appelé | Success |
| Tests mots de passe invalides (11 cas) | Ex: "", "Ab1!", "abcdef1!", "jean42" | Messages d'erreur spécifiques ("6 caractères min", "majuscule requise", etc.) | Error |
| Annulation modification | Modification puis clic sur icône "ban" | Valeur réinitialisée, pas d'appel à `mockUpdateUser` | Success |

### Détails des cas de test(parce que c'était trop long à écrire monsieur svp 1€ :( ):

**Noms (23 cas) :**
- Valides : Noms avec traits d'union, espaces, accents (ex: "Jean-Pierre", "Müller")
- Invalides : Trop courts, caractères spéciaux, emojis (ex: "D", "Smith!", "👑Martin")

**Prénoms (20 cas) :**
- Valides : Similaires aux noms (ex: "Jean-Luc", "Chloë")
- Invalides : Identiques aux noms (ex: "A", "Robert2")

**Pseudos (22 cas) :**
- Valides : Underscores, tirets, combinaisons lettres/chiffres (ex: "_Jean_", "Jean42")
- Invalides : Caractères spéciaux (@,.), emojis, uniquement chiffres (ex: "J3@n", "42")

**Mots de passe (17 cas) :**
- Valides : Respectant toutes les règles (6-20 chars, maj+min+chiffre+spécial)
- Invalides : Manque une règle (ex: "Ab1!" trop court, "abcdef1!" sans majuscule)
