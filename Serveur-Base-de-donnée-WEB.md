# Serveur Debian10

Le serveur à pour objectif de collecter les donnée utilisateur et de jeux pour l'application. Il a aussi pour but d'héberger un site vitrine du projet.

Le serveur est sous debian10 avec une conf minimal pour une utilisation conceptuel du projet:
* VM hébergé par Vultr à Paris
* 25G SSD en stockage
* 1CPU
* 1GB Memoire
* 1000GB bande passante.
Cette conf peut être amenée à évoluer en fonction du projet.

## Firewall
UFW est installé avec un filtrage des port 80, 443 (web), 22 (ssh) et 27017 (MongoDB) en TCP 

## Base de donnée
La base de donnée implémentée est une MongoDB 4.11 nécessitant un compte admin pour acceder au collections de données.
Cette base de donnée NoSQL Document est choisit pour sa souplesse, sa flexibilité, elle est adapté pour enregistrer des paragraphes de textes associés à des attributs et enfin pour sa gamme importante de librairies pour les languages de developpement.
Une demande doit être effectué auprès des admins pour accèder à cette dernière.
Les comptes utilisateur ont un mot de passe hashé (chiffrage non réversible) pour des questions de sécurités.

Afin de garantir une restitution des données en cas de panne technique, un dump quotidien est effectué automatiquement vers un serveur distant.

## Apache
le package apache2 est installé pour héberger le site vitrine du projet.