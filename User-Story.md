### **_-US01.1: Affichage Total_**

En tant que Project Manager, je voudrais pouvoir afficher une liste des projets en cours (ou terminé) de mon entreprise afin de pouvoir gérer correctement le temps et les équipe consacrer aux différents projets.

<details>
<summary> Détail </summary>

Cet affichage sera présent sur la page principale d'un Project Manager/admin, soit sa page d'accueil et détiendra des informations venant de la base de données concernant un listage total des projets en cours dans l'entreprise, les taches, l'équipe qui travaille dessus, le temps total passé sur le projet et les différentes tâches, ainsi que le client à qui est destiné le projet.
Une API get Affichage sera nécessaire pour l'affichage des données 

_Critère d'acceptation :_ <br>

Cette user story sera considérée comme finie quand la page d'accueil possèdera un tableau reprenant toutes les informations demandées contenu dans la base de données.

![](https://github.com/maxicosi/TFE-Gestion-de-Projet/blob/main/TFE%20page%20d'acceuil.png)
</details>

---

### **_-US01.2: Affichage par employé(e)_**

En tant qu'utilisateur, je voudrais pouvoir afficher une liste des projets auxquels je suis assigné afin de pouvoir gérer le temps que j'y consacre. 

<details>
<summary> Détail </summary>

Cet affichage sera présent sur la page principale d'un employé, soit sa page d'accueil et détiendra des informations venant de la base de données concernant un listage total des projets en cours auquel il est assigné, les tâches auxquels il est inscrit, le temps total qu'il a passé à travailler sur un projet ou une tache.
Une API get Affichage by user sera nécessaire pour aller chercher des informations dans la base de données en fonction d'un utilisateur en particulier.

_Critère d'acceptation :_ <br>

Cette user story sera considérée comme finie quand la page d'accueil possèdera un tableau reprenant toutes les informations demandées contenu dans la base de données.

Cette page d'accueil change juste par l'affichage des projets lié à un seul employé (l'affichage du client n'étant pas très importante pour l'employé elle sera probablement retiré pour cette personne). 
![](https://github.com/maxicosi/TFE-Gestion-de-Projet/blob/main/TFE%20page%20d'acceuil.png)

</details>

---

### **_-US02: Connexion_**

En tant qu'utilisateur, je voudrais pouvoir me connecter afin de pouvoir vérifier les projets auquel je suis affilié.

<details>
<summary> Détail </summary>

Cette option va permettre aux utilisateurs de se connecter à un compte sur la base de données et ainsi lui donnée accès à ça que l'utilisateur à le droit de faire.
Un bouton permettra de se faire rediriger vers une page de connexion contenant un formulaire où l'utilisateur pourra entrer un mail et un mot de passe. 
Une fois le formulaire complété, l'API get utilisateur ira vérifier dans la base de données, si le mail et le mot de passe correspondent à une entré de la base de données, l'utilisateur est connecté.


_Critère d'acceptation :_ <br>

Cette user story est considérée comme finie quand un utilisateur pourra se connecter à partir de son mail et de son mot de passe.
Nice to have :  le mot de passe pourrait être crypté 

</details>

---

### **_-US03.1: Tri_**

En tant qu'utilisateur, je voudrais pouvoir trier les projets afin de m'y retrouver plus facilement.

<details>
<summary> Détail </summary>

La fonction de tri permettra à l'utilisateur de trier les informations en fonction du nom du projet, du nom du client, nom des employés, le nom d'une tache ou encore le temps total passé par tâche ou projet.
Le tri sera fait à partir des titres de tableau.

_Critère d'acceptation :_ <br>

Cette user story est considérée comme finie quand un utilisateur pourra trier les informations précédentes à partir du header du tableau d'affichage des projets.

</details>

---

### **_-US03.2: Filtre_**

En tant qu'utilisateur, je voudrais pouvoir filtrer les projets afin de pouvoir chercher des infos précises.

<details>
<summary> Détail </summary>

La fonction permettra à l'utilisateur de filtrer les informations en fonction du nom du projet, du nom du client, nom des employés, le nom d'une tache ou encore le temps total passé par tâche ou projet.
Le filtrage se fera à partir d'un petit emplacement de texte qui permettra, en fonction de ce que l'utilisateur écrit (mot clé ou directement le nom de l'objet qu'on cherche) de chercher une information en particulier.

_Critère d'acceptation :_ <br>

Cette user story est considérée comme finie quand un utilisateur pourra filtrer les informations.

</details>


---

### **_-US04: Ajouter un projet_**

En tant que Project Manager, je voudrais pouvoir rajouter un projet afin de pouvoir marquer le début d'un nouveau projet.

<details>
<summary> Détail </summary>

Pour rajouter un projet l'utilisateur pourra rejoindre une page de formulaire via un bouton "ajouter un projet".
Le formulaire demandera des informations à propos du nom du projet, le nom du client, une description du projet, ainsi que la catégorie dans laquelle se range le projet.

* Une API post Projet sera nécessaire pour envoyer les données dans la base de données.
* Une API get client/catégorie sera nécessaire pour récupérer les informations des clients et catégories existants. 

_Critère d'acceptation :_ <br>

Cette user story est considérée comme finie quand un utilisateur pourra créer un projet.

</details>

---

### **_-US05: Ajouter une tâche à un projet_**

En tant que Project Manager, je voudrais pouvoir rajouter une tache à un projet afin de pouvoir diviser un projet en plusieurs tâches qui permettront de mieux comprendre comment l'aborder. 

<details>
<summary> Détail </summary>

Un bouton permettra de rediriger l'utilisateur vers une page formulaire qui permettra de créer une nouvelle tâche.
Pour la création d'une nouvelle tâche, on aura besoin de savoir sur quel projet elle va porter, on aura aussi besoin d'un nom et d'une description.
L'API post tâche sera nécessaire pour envoyer les informations vers la base de données.

_Critère d'acceptation :_ <br>

Cette user story est considérée comme finie quand un utilisateur pourra créer une tâche.

</details>

---

### **_-US06: Assignation à un projet_**

En tant que Project Manager, je voudrais pouvoir assigner un projet ou une tache à un/plusieurs employé(es) afin de pouvoir attribuer un travail à un(e) employé(e).

<details>
<summary> Détail </summary>

Un Project Manager doit pouvoir décider quel employé travaille sur quoi, c'est pourquoi sur une interface de type formulaire, il pourra choisir un employé, un projet et une tache et l'assigner à un utilisateur.

_Critère d'acceptation :_ <br>

Cette User Story sera considérée comme finie quand un Project Manager pourra assigner un employé à une tâche.

</details>

---

### **_-US07 Ajouter du temps par employé(e)_**

En tant qu'employé(e), je voudrais pouvoir enregistrer le temps que je consacre à un projet afin de pouvoir montrer le travail que j'ai accompli.

<details>
<summary> Détail </summary>

Un employé doit pouvoir montrer qu'il travail auprès de son employeur, c'est pourquoi il doit pouvoir pointer ses heures et les ajouter dans le tableau Work reliant un projet avec un tache et un employé.
Ce sera possible via une interface formulaire dans laquelle il pourra choisir le projet ainsi que la tâche, sur lesquels il a travaillé et seulement s’il y est assigné. L'utilisateur pourra aussi donner la date à laquelle il a travaillé si jamais il ne l'avait pas notifié le jour même.

_Critère d'acceptation :_ <br>

Cette User Story sera considérée comme finie quand un utilisateur pourra envoyer le nombre d'heure qu'il a travaillé par jour.

</details>

---

### **_-US08: Création programme_**

En tant que Project Manager, je voudrais pouvoir créer un programme pour afin de rassembler les projets dans une même branche 

<details>
<summary> Détail </summary>

Le Principe de la page de création de programme est similaire à la création de projet, c'est à dire un formulaire demandant un nom et le projet concerné.
Un programme sera sélectionnable pour pouvoir redonner le même nom ainsi que le même Id pour pouvoir associer un deuxième projet à ce programme. 

_Critère d'acceptation :_ <br>

Cette user story est considérée comme finie quand un utilisateur peut créer un programme et si un programme existant peut être réutiliser pour créer une autre entrée dans la base de données. <br>
Must have : pouvoir directement sélectionner un projet existant depuis le formulaire afin de lier l'Id du projet en question avec l'Id du programme. 

</details>

---


