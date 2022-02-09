# Sécurité Serveur

## Identification des risques :

### Une attaque DDoS :

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

![Une représentation de l'attaque DDoS](https://www.ovh.com/fr/files/IlluZombie.png)

**Solution :**

_1. Mise en place de  pare-feux pour des attaques d'application sophistiquée_ <br>
_2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer._

### Une attaque (Brute Force) sur le mot de passe :

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.
Cette méthode est en général considérée comme la plus simple concevable. Elle permet de casser tout mot de passe en un temps fini indépendamment de la protection utilisée, mais le temps augmente avec la longueur du mot de passe. 

**Solution :** 

_1. La meilleure des solutions est de ne plus utiliser de mot de passe, mais l'authentification par clé_ <br>
_2. Utilisation de mots de passe robustes_ <br>
_3. Utiliser la plus grande gamme de symboles et de caractères possibles_ <br>
_4. Éviter l’emploi de mots communs_ <br>
_5. Limitation temporelle des connexions(Fail2Ban)_ 

### Attaque sur un port non-utilisé :

Durant la configuration du Serveur nous utilisons différents services qui nécessitent l'utilisation de ports spécifiques pour leurs utilisations.
Les ports qui n'ont pas utilités devront être fermés afin d'éviter des attaques sur ces ports non-utiliser.

**Solutions :**

_1. Vérifier quelle sont les ports ouverts de notre Serveur (netstat -taupe |grep LISTEN)_ <br>
_2. N'utiliser que les ports nécessaires aux services_
_3. Sureveiller des ports spécifique avec des outils comme fail2ban_

### Usurpation d'identité  :

L'usurpation d'identité est un type de cyberattaque qui emploie de diverses manières la falsification d'identité (spoof).
C'est pour cela que nous utilisons toute connexion à notre serveur en SSH pour notre confidentialité, intégrité et authentification.

**Solutions :**

_1. Connexion SSH au Serveur (Obligatoire)_ <br>
_2. Désactiver l’authentification par mot de passe_ <br>
_3. Protéger votre clé privée par une passphrase._


## Mise en place sur le Serveur

### Mise à jours de paquets du serveur : 

Avant de modifier notre serveur, nous effectuons des mises à jour des différents paquets pour des raisons de sécurité. Des paquets obsolètes peuvent contenir des potentielles failles de sécurité, c’est pourquoi il est important de tenir régulièrement son serveur à jour.<br>

* Il faut avant tout mettre à jour la liste des paquets avec la commande :  **sudo apt-get update** .<br>
* Il faut ensuite mettre les paquets à jour avec la commande sudo **apt-get upgrade** .

### Création et droits des utilisateurs

Nous ne pouvons travailler avec l'utilisateur **root** par mesure de sécurité donc nous devons crée un nouvel utilisateur qui à un certains nombre de droits et désactiver la connexion en tant de **root**.

###  Modification du port SSH

L’une des premières actions à effectuer sur le serveur est de configurer les services SSH , Il est d´efini sur le port 22 par d´efaut pour SSH. Par conséquent, les tentatives de piratage de serveurs par des robots cibleront ces ports. La modification de ce paramètre A l’aide d’un autre port est une mesure simple pour renforcer la protection du serveur contre les attaques automatisées.<br>
Nous avons mis 



A faire

### Authentification par clé

Nous utilisons tous une passphrase avec clé SSH afin de nous connecter au Serveur. Voici les détails afin de créer une clé SSH :

_ Windows_





