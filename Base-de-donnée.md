#Base de Donnée

Tout d’abord, MySQL est un système de gestion de base de données relationnelles. Nous avions besoin du relationnel pour la structure de notre base de données. En effet, j'ai besoin de faire des liens entre les différentes tables (ex: pour lier les utilisateurs et les projet).

De plus, Node.js possède des packages qui permettent d'utiliser facilement MySQL avec une API.

Comme indiqué plus haut, il existe aussi des bases de données non relationnel souvent appelé NoSQL comme MongoDB. Les données y sont enregistré sous forme d'une paire clé-document, les documents correspondant aux données enregistrées sous certains langage comme le JSON. La base de donnée n'ayant pas une structure aussi strict que celle d'une base de donnée relationnel cela la rend plus flexible au changement.

J'ai aussi pensé à PostgreSQL qui est reconnu pour être meilleur que sql dans bien des aspects mais connaissant mieux Mysql j'ai décidé de choisir celle-ci