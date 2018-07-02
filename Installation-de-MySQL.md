### Présentation
**MySQL** est le Système de Gestion de Base de Données qui permet de gérer la base de données relationnel pour l'application (le port par défaut est le port **3306**)

#### Télécharger les paquets MySQL (sous Windows installer WAMP)
`sudo apt-get install mysql-server mysql-client`
#### On définit l'utilisateur ROOT de MySQL
![](https://github.com/MGuillaumeF/smart_selling/blob/master/Ressources/Images/mysql/1.PNG)

#### On lance mysql avec l'utilisateur root crée pendant l'installation
`sudo mysql -p`

#### On créer la base de données pour l'application
``CREATE DATABASE `smart_selling`;``

#### On créer un utilisateur pour l'application pour ne pas limiter les prévilèges accordés
`CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';`

#### On lui donne les droits sur toutes les tables la base de données
`GRANT ALL ON smart_selling.* TO 'username'@'localhost';`
