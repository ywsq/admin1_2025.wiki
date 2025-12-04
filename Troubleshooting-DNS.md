Rapport de Troubleshooting DNS

****Auteur :**** Wasiq Yassa

****Usage de l'IA :**** Aide à la reformulation et correction orthographique

****Situation :**** 1

# 1. Description du problème

Le directeur a signalé une impossibilité d'accéder aux services de l'entreprise (intranet) ainsi qu'à Internet.

Symptômes observés depuis le poste client (Direction) :

****Adressage IP :**** Le client reçoit bien une adresse IP via DHCP (192.168.0.10).

<img width="805" height="288" alt="image" src="https://github.com/user-attachments/assets/746dac2b-5134-489d-8682-a256a54dc10c" />

****Connectivité IP :**** Le ping vers la passerelle (192.168.0.254) et vers Internet (8.8.8.8) fonctionne correctement.

<img width="642" height="393" alt="image" src="https://github.com/user-attachments/assets/706098c1-db11-4ca3-b925-fb8bb9c23046" />

****Résolution DNS Internet :**** La commande dig www.google.com échoue avec un statut REFUSED.

<img width="730" height="448" alt="image" src="https://github.com/user-attachments/assets/8ad33801-fe99-410a-8945-92c85877e4ee" />

****Résolution DNS Interne :**** La commande dig www.woodytoys.lab échoue.

<img width="719" height="450" alt="image" src="https://github.com/user-attachments/assets/58e836d9-58f8-4bdb-88f6-2bd2f965c5aa" />

# 2. Analyse et Démarche (Troubleshooting)

## 2.1 Vérification de la connectivité

Nous avons d'abord isolé le problème.

****Commande :**** ping 8.8.8.8

****Résultat :**** Succès.

<img width="546" height="110" alt="image" src="https://github.com/user-attachments/assets/5c467d1b-9e04-4695-b6a5-314566459646" />

****Conclusion :**** Le câblage, le switch, le routeur et le NAT fonctionnent. Le problème se situe au niveau du DNS.

## 2.2 Diagnostic du Resolver (192.168.0.2)

Le client utilise le serveur 192.168.0.2 comme DNS. L'erreur REFUSED indique que le serveur rejette la demande.

****Analyse de configuration :**** Lecture du fichier /etc/bind/named.conf

<img width="810" height="594" alt="image" src="https://github.com/user-attachments/assets/92bb6b06-3406-42f7-81b5-9410205e97d9" />

<img width="499" height="652" alt="image" src="https://github.com/user-attachments/assets/477b96eb-4cb4-47c0-913a-3668b2c755af" />

****Constat :**** Le fichier ``named.conf.options`` ne contenait pas de directive allow-recursion. Par défaut, BIND peut restreindre la récursion au localhost, bloquant ainsi les demandes venant du LAN (192.168.0.0/24). Une erreur de frappe (192.168.1.0) pourrait être la raison du fait que l'on ne puisse pas ping www.google.com .

## 2.3 Diagnostic du SOA (192.168.0.3)

Une fois le Resolver configuré, l'accès Internet a été rétabli, mais l'accès interne (woodytoys.lab) échouait toujours. Le Resolver transférait bien la demande au SOA, mais ce dernier ne répondait pas.

****Test local sur SOA :**** dig @localhost www.woodytoys.lab a retourné connection refused.

<img width="811" height="412" alt="image" src="https://github.com/user-attachments/assets/2b38eb21-3403-4662-bf38-70a02eb18c41" />


****Analyse des logs de démarrage :**** L'exécution manuelle de named -g a révélé l'erreur : ``creating TCP socket: address in use``.

<img width="813" height="811" alt="image" src="https://github.com/user-attachments/assets/f62631c9-6758-4396-a123-ed40afd14d1a" />

****Analyse des processus :**** ``ps aux | grep named`` montrait un processus actif (PID 638).

<img width="808" height="159" alt="image" src="https://github.com/user-attachments/assets/1d1cfa31-d28e-4780-a0cf-d6543eb899d4" />

Conclusion : Un processus named "zombie" ou mal arrêté occupait le port 53 sans traiter les requêtes, empêchant le redémarrage propre du service.

# 3. Hypothèse et Plan de correction

****Problème 1 (Resolver)**** : L'erreur REFUSED obtenue lors du dig indique que le serveur fonctionne mais rejette la demande du client. Cela suggère une restriction d'accès au niveau des ACLs (Access Control Lists) dans la configuration BIND.

****Problème 2 (SOA)**** : L'erreur creating TCP socket: address in use dans les logs indique que le port 53 est déjà occupé, empêchant le service de démarrer correctement. L'analyse des processus (ps) a confirmé la présence d'un processus named résiduel.

## Plan d'action

Sur le Resolver : Vérifier et corriger la directive allow-recursion dans ``/etc/bind/named.conf`` pour autoriser le réseau 192.168.0.0/24.

Sur le SOA : Tuer le processus bloquant (PID 638) manuellement et redémarrer le service.

# 4. Implémentation de la solution

## 4.1 Correction sur le Resolver (/etc/bind/named.conf)

La configuration BIND a été modifiée pour autoriser les requêtes récursives provenant du réseau local.

Fichier modifié : /etc/bind/named.conf

Action : Ajout de l'ACL allow-recursion.

Rectification : Une erreur de saisie dans la définition du réseau (192.168.1.0) a été identifiée et corrigée par le bon sous-réseau (192.168.0.0/24).

<img width="499" height="652" alt="image" src="https://github.com/user-attachments/assets/00a7d413-ce9d-472a-86b5-41a199489d3c" />

````
options {
        directory "/var/cache/bind";
        
        // Ajout de l'autorisation de récursion pour le LAN
        allow-recursion { 127.0.0.1; 192.168.0.0/24; };

        dnssec-validation auto;
        listen-on-v6 { any; };
};
````

## 4.2 Correction sur le SOA (Gestion de processus)

L'intervention a consisté à libérer le port 53 bloqué par un processus zombie pour permettre le redémarrage du service DNS.

****Identification du processus bloquant :**** La commande suivante a confirmé que le PID 638 (instance précédente de named) occupait toujours le port.

``ps aux | grep named``

<img width="808" height="159" alt="image" src="https://github.com/user-attachments/assets/59527eff-4713-4b66-86f5-d54844bdee5e" />

****Arrêt forcé du processus zombie**** : le processus a été terminé manuellement via un signal SIGKILL (-9), suivi d'un redémarrage propre du service.

````
kill -9 638
service named start
````
# 5. Vérification finale

Les tests ont été effectués depuis le client direction.

1. Test Internet :

<img width="720" height="588" alt="image" src="https://github.com/user-attachments/assets/ad3f58df-3ade-4ebe-a683-04d4d62e921a" />

2. Test Intranet :

<img width="724" height="476" alt="image" src="https://github.com/user-attachments/assets/63286eb2-aa1b-4d10-bab6-0763f163bd0a" />

# 6. Conclusion

L'incident a été résolu. La panne résultait de la combinaison d'une restriction de sécurité trop stricte sur le serveur Resolver (bloquant les clients) et d'un plantage sur le serveur SOA (processus fantôme bloquant le port 53). L'intervention a permis de rétablir tous les services.