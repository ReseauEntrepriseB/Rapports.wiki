# Sécurité des Pare-Feux

* Nous utilisons des pare-feu est un routeur/pare-feu open source basé sur le système d'exploitation FreeBSD.

## Identification des risques :

## Une attaque DDoS :

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

![Une représentation de l'attaque DDoS](https://www.ovh.com/fr/files/IlluZombie.png)

**Solution :**
_1. Pfsens à des outils pour détecter des intrusions (IDS) et de faire de la prévention d’intrusions (IPS). L’IDS va détecter les menaces alors que l’IPS permet de les bloquer comme snort ou Suricata._ <br> 
_2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer , fournis par notre fournisseur de serveur OVH._ <br>

## Une attaque (Brute Force) sur le mot de passe de l'interface d'administration ou connexion SSH:

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.
Cette méthode est en général considérée comme la plus simple concevable. Elle permet de casser tout mot de passe en un temps fini indépendamment de la protection utilisée, mais le temps augmente avec la longueur du mot de passe. 

**Solution :** 

_1. La meilleure des solutions est de ne plus utiliser de mot de passe, mais l'authentification par clé_ <br>
_2. Utilisation de mots de passe robustes_ <br>
_3. Utiliser la plus grande gamme de symboles et de caractères possibles_ <br>
_4. Éviter l’emploi de mots communs_ <br>
_5. Limitation temporelle des connexions_ 
_5. Changement des ports de connexions_ 

## Le firewalking

Le Firewalking est une technique qui permet de déterminer les règles de filtrages de niveau 4 (Transport) sur les équipements (routeurs, Firewall, passerelles) qui acheminent des paquets de niveau 3 (Réseau).
Le principe de cette technique repose sur le champ Ttl (Time To Live) des entêtes IP des paquets. C’est à dire le nombre d’équipement (routeur) que peut traverser le paquet.
C'est de la recoonaissance active qui tente de déterminer quels protocoles de couche 4 un pare-feu spécifique autorisera. le message ICMP_TIME_EXCEEDED  (Internet Control Messaging Protocol)  . Vous voyez, nous ne recevrons ce message que si l'appareil que nous testons (comme un pare-feu) autorise le trafic, puis les paquets dépassent leur valeur TTL de l'autre côté du pare-feu et meurent. D'un autre côté, nous saurons si un pare-feu a bloqué le type de trafic que nous testons si nous ne recevons aucun message.

**Solution :** 

_1. Bloquer les paquets ICMP TTL EXPIRED _



_Sources :_
**Une attaque (Brute Force)**
- https://fr.wikipedia.org/wiki/Attaque_par_force_brute
- https://www.kaspersky.fr/resource-center/definitions/brute-force-attack

**Une attaque DDoS**
- https://www.ovh.com/fr/anti-ddos/principe-anti-ddos.xml
**Le firewalking**
- https://www.kali.org/tools/firewalk/
- https://en.wikipedia.org/wiki/Firewalk_(computing) 
- https://www.frameip.com/firewall/
- https://inetdoc.net/guides/tutoriel-secu/tutoriel.securite.protection.pare-feu.html


## Mise en place sur le Pare-feu :

### Vérifier si le pare-feu est à jours

Toujour garder les pare-feux à jours , dans System/Update/System Update  vérifier si la version du système est la dernière.


### Accès administrateur restreint

Comme tout autre logiciel, Pfsense est livré avec un accès administrateur. Cela donne un contrôle complet sur la configuration, les règles, etc. de Pfsense. Ainsi, un compromis d'accès administrateur peut être fatal.

### Évitez le trafic non chiffré

C'est un fait accepté que le trafic non crypté peut être dangereux. Pour éviter le risque d'avoir une attaque, nous nous assurons que Pfsense prend en charge les fonctionnalités cryptographiques.

De plus, nous activons l'option dans l'interface Web Pfsense avec l'étape suivante.

Allez dans l'interface graphique Web,  Système -> Avancé ->  Divers -> Accélération matérielle cryptographique, nous sélectionnons l'option «Accélération basée sur le processeur AES-NI (aesni)» et enregistrons les modifications.

### Changement des comptes de bases

Pour se connecter à l'interfacce d'admministration , nous devons nous connecter avec un configuration par défaut : 

* Username : admin 
* Password : pfsense

Nous avons tous changer les mots de passes de bases comme les comptes, actuellement nous avons nos propres utilisateurs et mot de passes sur le pare-feu.



###  Utilisation d’un autre port pour l’interface d’administration

Si votre interface pfSense a besoin d’être exposée directement sur internet, une des bonnes pratiques est de modifier le port par défaut interface d’administration. Cette technique permet alors d’éviter une détection de votre interface par un robot.
 
Notre pare-feu n'a plus son interface d'administration sur le port 80 ou 433, nous avons définis un port plus grands.

 
### Activation de la supervision

Pour augmenter le niveau de sécurité, il est préconisé d’activer la supervision. Cette supervision vous permet d’avoir une vision sur l’état de santé de votre installation :

    - Charge CPU
    - Utilisation de la Ram
    - Espace disque disponible
    - Utilisation des interfaces
    - Possibilité de superviser l’état du hardware

### Connexion SSH à la console 

Si j'ai un problème avec mon interface d'administration je dois avoir un moyen de gérer cela en console pour ce faire une connexion SSh est obligation et l'accès à la console est protégé par un mot de passe.




