## Installation de Java
`sudo apt-get install openjdk-8-jre`

_Pour le reste de cette installation il est préférable de passer en mode superuser_  
`sudo su`  
## Placement pour l'installation
`cd /opt/`

## Téléchargement de WildFly 10
`wget http://download.jboss.org/wildfly/10.0.0.Final/wildfly-10.0.0.Final.tar.gz`

## Installation de WildFly
##### Création du dossier de destination
`mkdir wildfly`
##### Affectation des droits du dossier
`chmod -R 755 wildfly`
##### Décompression de l'archive
`tar -xvzf wildfly-10.0.0.Final.tar.gz`
##### Déplacement de l'extraction
`mv wildfly-10.0.0.Final wildfly`

## Lancement du serveur
`./wildfly/wildfly-10.0.0.Final/bin/standalone.sh`

## Ajout d'un utilisateur
`./wildfly/wildfly-10.0.0.Final/bin/add-user.sh `

- Choisir a) pour Management User pour créer un utilisateur Admin
- Choisir le nom du compte
- Choisir le mot de passe (écrire oui quand le script demande confirmation)
- Laisser la liste vide pour la définition des groupes
- Confirmer la bonne saisie de l'utilisateur


_Le serveur est accessible à l'adresse : http://127.0.0.1:9990 et http://127.0.0.1:9990/console pour la partie admin_