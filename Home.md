# Description

# Client

Candriam Investors Group est un gérant d’actifs multi-spécialiste mondial faisant partie du groupe New York Life et présent dans plusieurs villes du monde comme Bruxelles, Paris, Luxembourg, Rome, Berlin, Londres, New York, Dubai, et bien d’autres.

## Besoin
 
Leurs gros projets sont généralement gérés par un outil professionnel. Mon client voudrait une application light pour pouvoir gérer les plus petits projets, ainsi que d’autres activités.  L’application de gestion de projet en version light permettrait à chaque utilisateur d’encoder son propre consommé ou le consommé d’un ou plusieurs membres de la sous-équipe sur les projets ou activités créés dans l’outil et de pouvoir extraire les résultats en Excel par période/ personne/ équipe/ projet/ programme /tâche /type et statut de projet.

## Projet

A.	En termes de quantité <br>
1. 	Utilisateurs : ils ont plus ou moins 15 utilisateurs dont 10 sont des ‘time writers’ simples (donc avec un accès limité à l’encodage de leur consommé) et 5 sont des project/resource managers. Il faut également un profil Admin pour tout pouvoir gérer (comme un project manager + les paramètres et la DB). <br>
2. 	Projets : +/- 40 projets actifs <br><br>
B.	Type d’application <br>
Le type est un utilitaire sous forme de plateforme collaborative.
Forme : Pas de client lourd, donc une application web serait idéale. La base de données pourrait se trouver sur un serveur de Candriam accessible par tous les utilisateurs de l’outil. <br><br>
C.	Périmètre <br>
Une seule langue : Anglais <br>
Liste de tous les projets, tâches des projets, programmes regroupant des projets, utilisateurs et équipes projet.
Les statistiques et reportings seront faits en Excel sur base des extraits à la demande fournis par l’outil (Nice to Have : possibilité de sauvegarder une liste de critères dans un profil ou globalement). <br>


### Gestion des accès :

Simple et rapide : pas de gestion de mots de passes. Tout utilisateur de Chrome est reconnu (ou non) selon l’identifiant utilisé sous Chrome (dans le réseau Candriam) si possible ou dans un cookie. Et s’il est présent dans la DB, un type d’accès lui est assigné. <br>
1 écran principal = les feuilles de temps pour les ‘time writers’ et la liste des projets/activités pour les autres types d’utilisateurs. <br>
1 menu avec les accès aux différents écrans. <br>
1 écran de visualisation par table avec un bandeau de recherche (filtre) escamotable au-dessus de la liste et une possibilité de modification des données directement dans la table (gestion visuelles des modifications + sauvegarde). Accès : selon le type d’utilisateur. <br>

### Liste des ‘écrans de listes’ (contenus des tables) : <br>
* 	Ressources (avec flag ‘utilisateur’ ou ‘non-utilisateur’ de l’outil) <br>
* 	Programmes (regroupement de projets (relation n-n) <br>
* 	Projets <br>
* 	Tâches <br>
* 	Consommé <br>
(Nice to have : calendrier de congé par pays  affichage différent de congés dans les feuilles de temps) <br>


## Les écrans de saisie :

* 	Feuilles de temps (sous forme de tableau par ressource et par semaine des tâches assignées et actives) avec possibilité pour les profils spécifiques (admin) de bloquer des périodes dans le passé ou le futur – Accès : Tous <br>
* 	Création d’une ressource – Accès : Admin <br>
* 	Création d’un projet – Accès : PM et Admin <br>
* 	Création des tâches du projet – Accès : PM et Admin) <br>
* 	Création des programmes (regroupant les projets) – Accès : PM et Admin) <br>
* 	Périodes d’activité (pour les feuilles de temps) – Accès : Admin <br>


## Contraintes

Le client me demande une application légère qui doit pourvoir tourner avec une base de données light.

