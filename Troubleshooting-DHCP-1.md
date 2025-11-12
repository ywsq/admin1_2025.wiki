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

Je teste la connectivité au serveur DHCP:

<img width="598" height="90" alt="image" src="https://github.com/user-attachments/assets/e0cc338c-5852-4d6a-92f2-d307374560a8" />

Je teste la connectivité au serveur DNS:

<img width="591" height="88" alt="image" src="https://github.com/user-attachments/assets/96f73f2d-89e0-4bc0-ad60-236f39be26a0" />

Je teste la connectivité au routeur:

<img width="627" height="88" alt="image" src="https://github.com/user-attachments/assets/f56fbd66-7deb-42b5-9382-9d59b47596c6" />

Je teste la sortie vers Internet par 8.8.8.8 : 

<img width="580" height="91" alt="image" src="https://github.com/user-attachments/assets/d52820f4-2bc7-48e7-b7f4-bf2b625f5a6c" />

Je teste avec le nom de domaine:

<img width="592" height="43" alt="image" src="https://github.com/user-attachments/assets/82d68563-7b11-4239-8bd3-b69752d95840" />

Depuis le routeur, il ne sait pas comment atteindre 8.8.8.8, donc il renvoie Destination Net Unreachable au client. Pour moi, soit il n’a pas de route par défaut, soit son interface vers Internet n’est pas fonctionnelle. 

J'ai vu que je n'avais plus internet sur ma VM:
<img width="877" height="811" alt="image" src="https://github.com/user-attachments/assets/c56cafdb-fbe7-438f-b079-ad3f81907bfa" />

Apparemment c'est un problème indépendant du labo et le fait que je n'ai pas de réseau pourrait causer ce problème de sortie vers internet. Je vais essayer de résoudre ce problème.

<img width="869" height="488" alt="image" src="https://github.com/user-attachments/assets/4d0957d9-9a0f-4e03-a2d9-f9907a47d94a" />

Je suis allé dans les paramètres réseaux de la VM, je vois que la NAT est activé et qu'il utilise l'IP de l'hôte. Aussi le statut de l'appareil est __connected__ et __connected at power on__.

J'ai éteint la VM et je l'ai redémarré, je suis ensuite allé dans le terminal et j'ai tapé la commande __ip a__ pour voir si il y a bien une adresse IP.

<img width="816" height="485" alt="image" src="https://github.com/user-attachments/assets/e4cfa22d-e420-4571-9c0d-434b36a282ba" />

Je vois que ENS33 est en state DOWN et qu'elle n'a aucune adresse IP. virbr0 et docker0 sont des points virtuels et ne donnent pas d'accès vers l'extérieur. Donc aucune interface n'est réellement connectée au réseau de VMWare.

Je vérifie également si j'ai ma table de routage avec __ip route__:

<img width="786" height="61" alt="image" src="https://github.com/user-attachments/assets/e508226d-c978-4af5-9262-b4f636bbc8fb" />

Il y a deux interfaces linkdown et elles ne servent pas pour aller sur internet. Donc, je vois que je n'ai aucune route par défaut.

je vérifie le status de ENS33 avec la commande __nmcli device status__:

<img width="555" height="128" alt="image" src="https://github.com/user-attachments/assets/06830182-c84d-4845-a871-7afacbe80437" />

Je vois que ENS33 est en state indisponible, la carte existe mais elle n’a aucune connexion active dessus. Cela peut signifier qu'il manque un profil, je vais donc en créer un avec la commande suivante : 
``sudo nmcli con add type ethernet ifname ens33 con-name ens33-dhcp ipv4.method auto``

Cette commande crée une connexion de type Ethernet, attachée à l’interface ens33, qui obtiendra son adresse IPv4 en DHCP.

<img width="810" height="148" alt="image" src="https://github.com/user-attachments/assets/e1078fd8-c4f8-4bfc-9cff-b4cb0dcda41a" />

J'ai entré la commande deux fois, c'est pour ça qu'il affiche qu'une autre connexion avec le nom "ens33-dhcp" existe.

Ensuite je l'active avec la commande ``sudo nmcli con up ens33-dhcp``:

<img width="810" height="63" alt="image" src="https://github.com/user-attachments/assets/c59f719c-cb1c-47aa-913e-f20b81723e33" />

<img width="524" height="131" alt="image" src="https://github.com/user-attachments/assets/413734c6-9e86-4c61-9e9e-3383507c4d68" />

L'interface ENS33 est toujours indisponible.


# Liste des outils

Les outils et commandes utilisés pour diagnostiquer le problème sont les suivants :

__ip a et ip route__ : vérification de la configuration IP et de la passerelle par défaut.

__cat /etc/resolv.conf__ : vérification du serveur DNS configuré sur le client.

__ping 192.168.0.X__ : vérification de la connectivité locale.

__ping 8.8.8.8__ et __ping www.google.com__ : vérification de la sortie vers internet par IP et nom de domaine.