# Sécurité Serveur

## Mise à jours de paquets du serveur : 

Avant de modifier notre serveur, nous effectuons des mises à jour des différents paquets pour des raisons de sécurité. Des paquets obsolètes peuvent contenir des potentielles failles de sécurité, c’est pourquoi il est important de tenir réguli`erement son serveur à jour.<br>

* Il faut avant tout mettre à jour la liste des paquets avec la commande :  **sudo apt-get update** .<br>
* Il faut ensuite mettre les paquets à jour avec la commande sudo **apt-get upgrade** .

## Création et droits des utilisateurs

Nous ne pouvons travailler avec l'utilisateur **root** par mesure de sécurité donc nous devons crée un nouvel utilisateur qui à un certains nombre de droits et désactiver la connexion en tant de **root**.

##  Modification du port SSH

L’une des premières actions à effectuer sur le serveur est de configurer les services SSH , Il est d´efini sur le port 22 par d´efaut pour SSH. Par conséquent, les tentatives de piratage de serveurs par des robots cibleront ces ports. La modification de ce paramètre A l’aide d’un autre port est une mesure simple pour renforcer la protection du serveur contre les attaques automatisées.<br>
Nous avons mis 
