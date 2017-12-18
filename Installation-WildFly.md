Pour cette installation il est préférable de passer en mode superuser  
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
`./wildfly/bin/standalone.sh`

## Ajout d'un utilisateur
`./wildfly/bin/add-user.sh `

_Le serveur est accessible à l'adresse : http://127.0.0.1:9990_