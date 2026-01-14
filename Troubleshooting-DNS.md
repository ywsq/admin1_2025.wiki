# Rapport de Troubleshooting DNS Situation 1

Auteur : Yassa Wasiq
* Date : 9 Janvier 2026
* Usage des IAGs : Une IAG a été utilisée pour la correction orthographique et à la reformulation. Un compte-rendu de cet usage (prompts + réponses) est fourni en fin de rapport.
* Exercice 1
* [Première soumission](https://github.com/ywsq/admin1_2025/wiki/Troubleshooting-DNS/a9661228545e5fc5b566426ef7b0074a1444cd34)  (27 novembre 2025)


# 1. Bug report

* Depuis le poste client direction, l’utilisateur signale une indisponibilité simultanée de l’intranet (www.woodytoys.lab) et de l’accès Internet par nom de domaine (exemple, www.google.com). La connectivité IP est fonctionnelle (ping vers la passerelle et vers une IP publique 8.8.8.8), mais toute résolution DNS échoue : ``dig www.google.com`` retourne REFUSED et ``ping www.google.com`` renvoie une erreur de résolution. Le poste direction utilise le resolver interne 192.168.0.2 comme serveur DNS. 

* Reproduction : depuis le poste client direction, exécuter ``ping 192.168.0.254``, puis ``ping 8.8.8.8``, puis ``dig www.google.com`` et ``ping www.google.com`` (résolution DNS internet), puis ``dig www.woodytoys.lab`` et ``ping www.woodytoys.lab`` (résolution DNS intranet).

* Observation : la connectivité IP est fonctionnelle (ping vers 192.168.0.254 et 8.8.8.8 réussi), mais la résolution DNS échoue : ``dig www.google.com`` retourne ``REFUSED``, ``ping www.google.com`` affiche une erreur de résolution, et la résolution de ``www.woodytoys.lab`` échoue également.

* Attendu : Le poste direction doit pouvoir résoudre et joindre les noms Internet (www.google.com) via résolution DNS récursive et
les noms intranet (www.woodytoys.lab) via la zone interne.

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

Déduction : La connectivité IP et le routage vers internet fonctionnent correctement, la panne n'est probablement pas due au réseau.

## 2.3 Résolution DNS internet

Commande : ``dig www.google.com``

Résultat : La commande dig www.google.com échoue avec un statut REFUSED.

<img width="730" height="448" alt="image" src="https://github.com/user-attachments/assets/8ad33801-fe99-410a-8945-92c85877e4ee" />

Déduction : Le serveur DNS répond mais refuse de traiter la requête ce qui pourrait être une restriction côté serveur plutôt qu'un problème de connectivité.

Commande : ``ping www.google.com``

Résultat : Temporary failure in name resolution

<img width="603" height="40" alt="image" src="https://github.com/user-attachments/assets/83396235-a138-4d8d-a1b1-941aca013aa2" />

Déduction : L’échec est cohérent avec l'absence de résolution DNS, le ping ne peut pas traduire le FQDN en adresse IP.

## 2.4 Résolution DNS interne

Commande : ``dig www.woodytoys.lab``

Résultat : La commande dig www.woodytoys.lab échoue.

<img width="719" height="450" alt="image" src="https://github.com/user-attachments/assets/58e836d9-58f8-4bdb-88f6-2bd2f965c5aa" />

Déduction : Le problème concerne aussi la résolution de www.woodytoys.lab.

## 2.5 Confirmation de la connectivité

Commande : ping 8.8.8.8

Résultat : Succès.

<img width="546" height="110" alt="image" src="https://github.com/user-attachments/assets/5c467d1b-9e04-4695-b6a5-314566459646" />

Déduction : J'ai d'abord isolé le problème. Le câblage, le switch, le routeur et le NAT fonctionnent.

## 2.6 Trace Wireshark

Machine : direction

Résultat : Il y a bien un échange entre le poste direction et le serveur : 

* Direction envoie une requête DNS de type A pour www.google.com vers le resolver (192.168.0.2).

* Le resolver renvoie REFUSED.

<img width="1169" height="266" alt="image" src="https://github.com/user-attachments/assets/3d5391aa-e5ac-4c24-84bd-2351a8ce80a8" />

Déduction : Il ne s'agit pas d'un problème de connectivité car la direction peut échanger avec le resolver, mais REFUSED montre que le serveur refuse la requête. Il se pourrait que direction ne soit pas autorisé à faire de requêtes.

## 2.7 Netstat sur resolver

Machine : resolver

Commande : ``netstat -ntplu``

Résultat : le processus ``named`` écoute sur le port 53 en UDP et en TCP.

<img width="972" height="329" alt="image" src="https://github.com/user-attachments/assets/1e66eee8-ca9a-42ef-bdb1-94ead12e5352" />

Déduction : le service DNS est bien démarré et joignable. Le dysfonctionnement observé (REFUSED) ne vient donc pas d’un problème d’écoute du port 53, mais d’un refus de traitement.

## 2.8 Logs sur le resolver

Machine : resolver

Commande : ``ping www.google.com`` (depuis direction)

Résultat : Je consulte les logs depuis le resolver et je vois que le serveur reçoit bien les requêtes A et AAAA pour www.google.com provenant de 192.168.0.10 (direction) mais il les rejette. ``denied (allow-query-cache did not match)``

<img width="1093" height="312" alt="image" src="https://github.com/user-attachments/assets/753c2314-c4be-4801-a179-d4fd3083ee0e" />

Déduction : Les refus observés dans les logs sont cohérents avec la trace Wireshark. Le problème ne vient pas de la connectivité ou du poste direction. Le resolver considère que 192.168.0.10 n'est pas autorisé à interroger le cache DNS, ce qui empêche de bénéficier de la résolution récursive qui est nécessaire.

## 3. Identification et description du problème

## 3.1 Résolution internet

Les symptômes sont cohérents les uns avec les autres. Le poste direction possède une configuration IP valide et une connectivité IP fonctionnelle vers Internet, les tests DNS échouent avec REFUSED, et les logs du resolver confirment un rejet des requêtes provenant de 192.168.0.10 via le message ``allow-query-cache did not match``, ce qui implique que l’hôte n’est pas inclus dans l’ensemble des clients autorisés à utiliser le cache DNS et donc à bénéficier de la résolution récursive.

``/etc/bind/named.conf`` Une erreur de sous-réseau (192.168.1.0/24 au lieu de 192.168.0.0/24) excluait le poste 192.168.0.10 des clients autorisés, ce qui explique le REFUSED et ``allow-query-cache did not match``.

<img width="499" height="652" alt="image" src="https://github.com/user-attachments/assets/477b96eb-4cb4-47c0-913a-3668b2c755af" />

## 3.2 Résolution interne

Après correction du resolver, l’accès Internet a été rétabli, mais la résolution interne de ``www.woodytoys.lab`` échouait toujours depuis le poste Direction. Une vérification sur le SOA a montré que le service DNS n’était pas joignable.

Sur le SOA, l'exécution manuelle ``named -g`` affiche ``creating TCP socket: address in use``, ce qui indique que le port 53 est déjà occupé. ``ps aux`` confirme la présence d’une instance named active (PID 638).

<img width="813" height="811" alt="image" src="https://github.com/user-attachments/assets/f62631c9-6758-4396-a123-ed40afd14d1a" />

``ps aux`` montre un processus actif (PID 638).

<img width="808" height="159" alt="image" src="https://github.com/user-attachments/assets/1d1cfa31-d28e-4780-a0cf-d6543eb899d4" />

Déduction : une instance ``named`` occupait déjà le port 53, empêchant le démarrage propre du service DNS sur le SOA et rendant la zone interne indisponible.

# 4. Proposition de solution
## 4.1 Resolver (192.168.0.2)

Je dois rétablir le bon fonctionnement du resolver en autorisant la récursion, et donc l'accès au cache pour le réseau 192.168.0.0/24, en corrigeant l'erreur de sous-réseau. 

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

Je vais supprimer le processus named bloquant (PID 638) afin de permettre au service DNS du SOA de démarrer et d’écouter correctement sur le port 53.

Commande : 
````
kill -9 638
service named start
````

<img width="808" height="159" alt="image" src="https://github.com/user-attachments/assets/59527eff-4713-4b66-86f5-d54844bdee5e" />

Le processus a été terminé manuellement via un signal SIGKILL (-9), suivi d'un redémarrage propre du service.

# 5. Validation de la résolution

J'ai effectué les tests finaux depuis le client direction.

## 5.1 Test Internet

Commande : ``dig www.google.com``

Résultat : la résolution de www.google.com aboutit et le serveur DNS ne renvoie plus REFUSED. La présence d’une section ANSWER confirme que le resolver traite désormais les requêtes récursives émises par le poste direction.

<img width="720" height="588" alt="image" src="https://github.com/user-attachments/assets/ad3f58df-3ade-4ebe-a683-04d4d62e921a" />

Déduction : l’accès aux ressources Internet est rétabli sur le plan DNS. La correction du sous-réseau dans la configuration de ``named.conf`` sur le resolver permet au poste Direction d’utiliser la résolution récursive.

## 5.2 Test Intranet

Commande : ``dig www.woodytoys.lab``

Résultat : la résolution de www.woodytoys.lab aboutit avec une section ANSWER, ce qui confirme que la zone interne est à nouveau accessible et que le SOA répond correctement.

<img width="724" height="476" alt="image" src="https://github.com/user-attachments/assets/63286eb2-aa1b-4d10-bab6-0763f163bd0a" />

Déduction : la résolution DNS interne est rétablie. L’intranet est de nouveau joignable depuis le poste direction.

# 6. Conclusion

La cause de la panne est due à deux dysfonctionnements : une erreur de politique sur le resolver empêchant le client d’exploiter la résolution récursive (refus confirmé par Wireshark et logs), et un service interne indisponible sur le SOA en raison d’un processus named résiduel occupant le port 53. Les corrections appliquées sur ces deux points ont permis de restaurer la résolution DNS externe et interne, et donc l’accès complet aux services.

# Usage des IAG
````
Question : Est-ce que je peux le formuler comme suit (déduction sur cache DNS et résolution récursive) ?
Réponse : validation de la cohérence et propose une version plus précise insistant sur la concordance entre REFUSED et allow-query-cache did not match.
````
````
Question : Est-ce que ma phrase est logique et cohérente ?
Réponse : Confirme que la phrase est globalement cohérente et recommande d’éviter les formulations hypothétiques ("peut-être") lorsqu’une preuve de configuration est présente.
````
````
Question : Peux-tu reformuler cette déduction pour qu’elle soit plus précise techniquement et qu’elle évite les formulations hypothétiques, sans ajouter de nouvelles informations :
"Le serveur DNS répond mais refuse de traiter la requête..."
Réponse : Reformulation structurée et plus précise techniquement.
````
````
Question : Peux-tu repérer les répétitions dans mon rapport et me proposer une reformulation.
Réponse : Détection de répétitions dans le rapport et proposition d'une phrase plus fluide et sans redondance.
````
````
Question : Peux-tu reformuler la phrase suivante sur les logs en une phrase plus professionnelle, sans changer l’idée ni ajouter de contenu technique.
Réponse : Correction des fautes et formulation plus concise, précise de l'interprétation et de la rédaction du paragraphe.
````
````
Question : Peux-tu vérifier les transitions entre les sections pour garantir que la lecture soit fluide.
Réponse : Retour sur la structure logique, validation et pistes d'amélioration sur la transition logique entre les sections.
````
````
Question : Peux-tu vérifier que chaque Déduction découle directement du Résultat dans la même sous-section?
Réponse : Vérifie que les phrases ne semblent pas trop affirmatives par rapport aux preuves affichées afin que je les reformule de manière plus prudente.
````