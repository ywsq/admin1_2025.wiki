# Rapport de Troubleshooting DNS Situation 1

````
Auteur : Yassa Wasiq
Date : 9 Janvier 2026
Usage des IAGs : Une IAG a été utilisée pour la correction orthographique et à la reformulation. Un compte-rendu de cet usage (prompts + réponses) est fourni en fin de rapport.
````

# 1. Bug report

Le directeur a signalé une impossibilité d’accéder aux services de l’entreprise (intranet) ainsi qu’à Internet depuis le poste client direction. L’objectif consistait à identifier l’origine de la panne puis à la corriger.

# 2. Collecte des symptômes

## 2.1 Configuration IP et DHCP

Commande : ``ip a``

Résultat : Le client reçoit bien une adresse IP via DHCP (192.168.0.10).

<img width="805" height="288" alt="image" src="https://github.com/user-attachments/assets/746dac2b-5134-489d-8682-a256a54dc10c" />

Déduction : Le problème ne vient pas d'une absence d'adresse IP sur le poste direction ou du fonctionnement du serveur DHCP.

## 2.2 Vérification de la connectivité

Commande : ``ping 192.168.0.254`` ``ping 8.8.8.8``

Résultat : Le ping vers la passerelle (192.168.0.254) et vers Internet (8.8.8.8) fonctionne correctement.

<img width="642" height="393" alt="image" src="https://github.com/user-attachments/assets/706098c1-db11-4ca3-b925-fb8bb9c23046" />

Déduction : La connectivité IP et le routage vers internet fonctionnent correctement, la panne n'est probablement pas dû au réseau.

## 2.3 Résolution DNS internet

Commande : ``dig www.google.com``

Résultat : La commande dig www.google.com échoue avec un statut REFUSED.

<img width="730" height="448" alt="image" src="https://github.com/user-attachments/assets/8ad33801-fe99-410a-8945-92c85877e4ee" />

Déduction : le serveur DNS répond mais refuse de traiter la requête ce qui pourrait être une restriction côté serveur plutôt qu'un problème de connectivité.

Commande : ``ping www.google.com``

Résultat : Temporary failure in name resolution

<img width="603" height="40" alt="image" src="https://github.com/user-attachments/assets/83396235-a138-4d8d-a1b1-941aca013aa2" />

Déduction : l’échec est cohérent avec l'absence de résolution DNS, le ping ne peut pas traduire le FQDN en adresse IP.

## 2.4 Résolution DNS interne

Commande : ``dig www.woodytoys.lab``

Résultat : La commande dig www.woodytoys.lab échoue.

<img width="719" height="450" alt="image" src="https://github.com/user-attachments/assets/58e836d9-58f8-4bdb-88f6-2bd2f965c5aa" />

Déduction : le problème concerne aussi la résolution de www.woodytoys.lab.

## 2.5 Confirmation de la connectivité

Commande : ping 8.8.8.8

Résultat : Succès.

<img width="546" height="110" alt="image" src="https://github.com/user-attachments/assets/5c467d1b-9e04-4695-b6a5-314566459646" />

Déduction : J'ai d'abord isolé le problème. Le câblage, le switch, le routeur et le NAT fonctionnent.

## 2.6 Trace Wireshark

Machine : direction

Résultat : Il y a bien un échange entre le poste direction et le serveur : 

* Direction envoi une requête DNS de type A pour www.google.com vers le resolver (192.168.0.2).

* Le resolver renvoie REFUSED.

<img width="1169" height="266" alt="image" src="https://github.com/user-attachments/assets/3d5391aa-e5ac-4c24-84bd-2351a8ce80a8" />

Déduction : Il ne s'agit par d'un problème de connectivité car la direction peut échanger avec le resolver, mais REFUSED montre que le serveur refuse la requête. Il se pourrait que direction ne soit pas autorisé a faire de requête.

## 2.7 Logs sur le resolver

Machine : resolver

Commande : ``ping www.google.com`` (depuis direction)

Résultat : Je regard les logs depuis le resolver et je vois que le serveur reçoit bien les requêtes A et AAAA pour www.google.com provenant de 192.168.0.10 (direction) mais il les rejettent. ``denied (allow-query-cache did not match)``

<img width="1093" height="312" alt="image" src="https://github.com/user-attachments/assets/753c2314-c4be-4801-a179-d4fd3083ee0e" />

Déduction : Les refus que je vois dans les logs collent avec celle de la trace wireshark. Le problème ne vient pas de la connectivité ou du poste direction mais du fait que le resolver considère que 192.168.0.10 n'est pas autorisé a interroger le cache DNS, ce qui empêche de bénéficier de la résolution récursive qui est nécessaire.

## 3. Identification et description du problème

## 3.1 Résolution internet

Les symptômes sont cohérents les uns avec les autres. le poste direction possède une configuration IP valide et une connectivité IP fonctionnelle vers Internet, les tests DNS échouent avec REFUSED, et les logs du resolver confirment un rejet des requêtes provenant de 192.168.0.10 via le message ``allow-query-cache did not match`` ce qui implique que l’hôte n’est pas inclus dans l’ensemble des clients autorisés à utiliser le cache DNS et donc à bénéficier de la résolution récursive.

``/etc/bind/named.conf`` Une erreur de frappe (192.168.1.0) pourrait être la principale raison du fait que les clients ne peuvent pas ``ping www.google.com`` .

<img width="499" height="652" alt="image" src="https://github.com/user-attachments/assets/477b96eb-4cb4-47c0-913a-3668b2c755af" />

## 3.2 Résolution interne

La résolution interne est défaillante. Le test ``dig www.woodytoys.lab`` retourne ``recursion requested but not available`` et le démarrage manuel ``named -g`` montre un conflit de port ``address in use``. La commande ``ps aux`` montre la présence d’un processus named résiduel (PID 638). Ce qui signifie que le SOA ne répond pas correctement aux requêtes de zone interne car le processus résiduel (PID 638) empêche le fonctionnement du service.

L'exécution de ``named -g`` a révélé l'erreur : ``creating TCP socket: address in use``.

<img width="813" height="811" alt="image" src="https://github.com/user-attachments/assets/f62631c9-6758-4396-a123-ed40afd14d1a" />

``ps aux`` montre un processus actif (PID 638).

<img width="808" height="159" alt="image" src="https://github.com/user-attachments/assets/1d1cfa31-d28e-4780-a0cf-d6543eb899d4" />

Déduction : Un processus named résiduel ou mal arrêté occupait le port 53 sans traiter les requêtes, empêchant le redémarrage propre du service.

# 4. Proposition de solution
## 4.1 Resolver (192.168.0.2)

Je dois rétablir le bon fonctionnement du resolver en autorisant la récursion, et donc l'accès au cache pour le réseau 192.168.0.0/24, en corrigeant l'erreur de sous-réseau.

Configuration appliquée :
# 4. Implémentation de la solution

## 4.1 Correction sur le Resolver (/etc/bind/named.conf)

La configuration BIND a été modifiée pour autoriser les requêtes récursives provenant du réseau local.

Machine : resolver ( fichier /etc/bind/named.conf)

Configuration : 

````
options {
        directory "/var/cache/bind";
        
        // Ajout de l'autorisation de récursion pour le LAN
        allow-recursion { 127.0.0.1; 192.168.0.0/24; };

        dnssec-validation auto;
        listen-on-v6 { any; };
};
````

<img width="429" height="131" alt="image" src="https://github.com/user-attachments/assets/d126ec44-7331-4110-9870-b49c166d96b3" />


## 4.2 Correction sur le SOA (Gestion de processus)

je vais supprimer le processus named bloquant (PID 638) afin de permettre au service du SOA de démarrer et d’écouter correctement sur le port 53.

Commande : 
````
kill -9 638
service named start
````

<img width="808" height="159" alt="image" src="https://github.com/user-attachments/assets/59527eff-4713-4b66-86f5-d54844bdee5e" />

Le processus a été terminé manuellement via un signal SIGKILL (-9), suivi d'un redémarrage propre du service.

# 5. Vérification finale

J'ai effectué les tests finaux depuis le client direction.

1. Test Internet :

<img width="720" height="588" alt="image" src="https://github.com/user-attachments/assets/ad3f58df-3ade-4ebe-a683-04d4d62e921a" />

2. Test Intranet :

<img width="724" height="476" alt="image" src="https://github.com/user-attachments/assets/63286eb2-aa1b-4d10-bab6-0763f163bd0a" />

# 6. Conclusion

La cause de la panne est due à deux dysfonctionnement : une erreur de politique sur le resolver empêchant le client d’exploiter la résolution récursive (refus confirmé par Wireshark et logs), et un service interne indisponible sur le SOA en raison d’un processus named résiduel occupant le port 53. les corrections appliquées sur ces deux points ont permis de restaurer la résolution DNS externe et interne, et donc l’accès complet aux services.