Yassa Wasiq

12/11/2025

# Bug Report


# Collecte des symptômes

## Objectif

Comprendre pourquoi les postes direction et atelier n’ont plus Internet, en partant de l’hypothèse que quelque chose a été cassé sur le serveur DHCP

### Vérifier la configuration reçue de DHCP

Sur le client ****direction****, j'ai effectué les commandes suivantes pour vérifier qu'il ait bien reçu une IP du serveur DHCP.

__ip a__

<img width="565" height="287" alt="image" src="https://github.com/user-attachments/assets/f0434f57-82cd-4298-a48a-a7cb84ac4697" />

DHCP ne fournit pas seulement une adresse IP, il envoie aussi des options, notamment le default gateway, le dns server, le nom de domaine. On peut retrouver cela dans la table de routage et dans les fichiers de configurations.

On peut vérifier la table de routage du client grâce à la commande __ip route__.

<img width="652" height="69" alt="image" src="https://github.com/user-attachments/assets/6c22b99d-e2b1-45a0-8e2f-6f6e0841ae44" />

On peut voir sur la capture que la route par défaut est bien présente et c'est 192.168.0.254, ce qui correspond au routeur du réseau. le réseau local est bien 192.168.0.0/24 et l'IP est 192.168.0.11.

Donc avec __ip route__, on voit que l’option DHCP router est correcte et que le problème ne vient pas du routage par défaut.

On peut vérifier les options DNS du client grâce aux fichiers de configuration. Les options sont écrites par le client dans le fichier __/etc/resolv.conf__. C'est dans ce fichier que l'on peut voir à quel serveur DNS envoyer les requêtes.

j'ai effectué la commande cat __/etc/resolv.conf__

<img width="412" height="64" alt="image" src="https://github.com/user-attachments/assets/70420515-32fe-4931-9ebb-a0a8cef19242" />

On peut voir sur la capture que le serveur DNS configuré pour le client est 192.168.0.1

Mais d'après le schéma réseau, on peut voir que l'IP 192.168.0.1 correspond au serveur DHCP.
Sur base de ça, je pourrais dire que le serveur DHCP fournit comme nameserver 192.168.0.1, alors que le vrai serveur DNS est 192.168.0.2. Le client envoit donc ses requêtes DNS au mauvais, d’où l’impression que l’Internet ne fonctionne plus. Sans regarder les configs du serveurs DHCP, j'ai déjà une piste de quelle ligne modifier dans le fichier de configuration DHCP.

Je vérifié également si la connectivité dans le réseau est correcte, ça pourrait aussi être une cause.

Je teste la connecivité au serveur DHCP

<img width="598" height="90" alt="image" src="https://github.com/user-attachments/assets/e0cc338c-5852-4d6a-92f2-d307374560a8" />

Je teste la connecivité au serveur DNS

<img width="591" height="88" alt="image" src="https://github.com/user-attachments/assets/96f73f2d-89e0-4bc0-ad60-236f39be26a0" />

<img width="627" height="88" alt="image" src="https://github.com/user-attachments/assets/f56fbd66-7deb-42b5-9382-9d59b47596c6" />


# Liste des outils

Les outils et commandes utilisés pour diagnostiquer le problème sont les suivants :

__ip a et ip route__ : vérification de la configuration IP et de la passerelle par défaut.

__cat /etc/resolv.conf__ : vérification du serveur DNS configuré sur le client.