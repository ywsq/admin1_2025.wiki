# Troubleshooting Mail Situation 1

Auteur : Yassa Wasiq
* Date : 29 décembre 2025
* Usage des IAGs : Une IAG a été utilisée au-delà de la correction orthographique (structuration de la démarche, aide au diagnostic, rédaction). Un compte-rendu de cet usage (prompts + réponses) est fourni en fin de rapport.
* Exercice 1

# Contexte

Le réseau woodytoys.lab (192.168.0.0/24) contient un serveur mail qui est identifié par le FQDN mail.woodytoys.lab à l’adresse 192.168.0.5. Les clients (atelier et directeur) utilisent mutt pour interagir avec leurs boites, via IMAP pour la consultation et un accès SMTP pour l’envoi. L’objectif du troubleshooting est de démontrer, à partir d’indices réseau pourquoi la consultation fonctionne alors que l’envoi échoue.

<img width="731" height="573" alt="image" src="https://github.com/user-attachments/assets/562b1348-2f96-40e7-b1cd-bfd4a59000c3" />

# 1. Bug Report

* Depuis le client atelier (tutu), l’envoi d’un e-mail via mutt vers toto@woodytoys.lab échoue alors que la consultation de mail fonctionne.  
* Reproduction : sur atelier, ouvrir mutt (tutu), rédiger un mail pour toto@woodytoys.lab et l'envoyer.  
* Observation : rejet côté serveur, rejected, access denied.
* Attendu : accepté, message mis en queue puis livré et visible côté directeur.

# 2. Collecte des symptômes

## 2.1 Résolution DNS

Machine : atelier

Commande : ``dig mail.woodytoys.lab A``

Résultat : résolution correcte vers 192.168.0.5, serveur DNS interrogé 192.168.0.2#53, statut NOERROR.

<img width="702" height="475" alt="image" src="https://github.com/user-attachments/assets/a10cc466-26cd-4565-a024-c268183e101d" />

Déduction : l’échec d’envoi ne peut pas être attribué à une erreur de résolution de nom du serveur SMTP et le DNS n'est pas défaillant.

## 2.2 ping

Machine : atelier

Commande : ``ping 192.168.0.5``

Résultat : réponses reçues indiquant que l’hôte est joignable.

<img width="594" height="112" alt="image" src="https://github.com/user-attachments/assets/f850f238-80d6-4e06-84c2-93d40e962562" />

Déduction : le réseau fonctionne correctement entre le client et le serveur. La cause est donc plus probablement liée à un port ou un service.

## 2.3 netstat

Machine : serveur mail

Commande : ``dovecot`` pour démarrer le service IMAP, ``postfix start`` pour démarrer le serveur SMTP et ``netstat -ntplu`` pour voir les ports d'écoute et les services actifs.

Résultat : écoute visible sur ``0.0.0.0:25`` et ``:::25`` avec le processus Postfix. Postfix écoute sur 25 et Dovecot écoute sur 110/143 (IPv4/IPv6).

<img width="779" height="370" alt="image" src="https://github.com/user-attachments/assets/0392465e-dbab-4c1c-931c-401f5a2325af" />

Déduction : Postfix est bien en cours. L’échec d’envoi ne peut donc plus être à cause d'une absence de service. L’état des ports confirme que les services de consultation et d'envoi sont actifs.

## 2.4 Wireshark

J'ai envoyé un mail depuis atelier (tutu) via mutt vers le directeur (toto), j'ai démarré la capture d'une trace wireshark sur la machine atelier, et j'ai observé les échanges sur wireshark.

Machine : atelier

Résultat : après ``MAIL FROM``, la commande ``RCPT TO:<toto@woodytoys.lab>`` est suivie d’un rejet : ``554 5.7.1 <toto@woodytoys.lab>: Recipient address rejected: Access denied``

<img width="808" height="535" alt="image" src="https://github.com/user-attachments/assets/af7d0921-cf85-461e-b879-234ca2f68849" />

<img width="1416" height="307" alt="image" src="https://github.com/user-attachments/assets/8fec555d-4457-4359-91e4-dace47e9496b" />

Déduction : l’échec d’envoi est un rejet SMTP de la part du serveur mail. Le fait que le refus survienne au stade ``RCPT TO`` indique une restriction liée à l’acceptation du destinataire ou à l’autorisation de atelier à envoyer à directeur, ce qui signifie probablement qu'il y a un problème dans les configs postfix (restrictions SMTP, réseaux autorisés, règles d’accès).

## 2.5 logs Postfix

Machine : serveur mail

Commande : ``cat /var/log/postfix.log``

Résultat : 
* ``connect from unknown[192.168.0.11]`` : connexion du client atelier.

* ``NOQUEUE: reject: RCPT from unknown[192.168.0.11]: 554 5.7.1 <toto@woodytoys.lab>: Recipient address rejected: Access denied; from=<tutu@woodytoys.lab> to=<toto@woodytoys.lab> proto=SMTP helo=<atelier>`` : rejet explicite au stade RCPT.

* ``lost connection after RCPT`` puis ``disconnect from `` : la session se termine après le refus.

<img width="784" height="263" alt="image" src="https://github.com/user-attachments/assets/d0bb3917-1f29-470a-b429-c7d16befe853" />

Déduction : Cela confirme que l’échec d’envoi est un rejet par Postfix au stade ``RCPT TO``, par ``NOQUEUE``, ce qui signifie que le message est refusé avant toute mise en file et que la cause est probablement une politique de restriction SMTP.

# 3. Identification et description du problème

L’élément déterminant provient de la configuration Postfix. Dans le fichier principal de configuration ``main.cf``, je vois ``smtpd_relay_restrictions = permit_mynetworks, reject`` ce qui signifie que seuls les clients appartenant à la variable mynetworks sont autorisés à relayer, tandis que les autres clients se verront refuser. Mais ``mynetworks`` contenait une plage erronée et ne correspondant pas au plan d’adressage du réseau.

<img width="694" height="438" alt="image" src="https://github.com/user-attachments/assets/3c74891e-5f1f-4908-a7e3-c6bcdf5b6a9e" />

Hypothèse : les postes clients n’étaient pas reconnus comme appartenant à ``mynetworks`` à cause de la plage incorrecte ``182.168.0.0/24``. Toute tentative d’envoi était refusée par Postfix ce qui explique le symptôme de consultation OK mais pas d'envoi. La consultation dépendant d’IMAP (dovecot) et non des règles de relai SMTP.

# 4. Proposition de solution

## 4.1 Changements effectués

Fichier modifié : ``/etc/postfix/main.cf``

Changement : correction de la plage ``mynetworks`` afin d'avoir le LAN réel.

Avant : ``mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128``

Après : ``mynetworks = 192.168.0.0/24 127.0.0.0/8 [::1]/128``

Après la modification de ``main.cf``, j’ai appliqué la nouvelle configuration en rechargeant le service Postfix, afin que les changements soient effectivement pris en compte.

## 4.2 Validation de la résolution

Après correction de Postfix mynetworks (remplacement de 182.168.0.0/24 par 192.168.0.0/24), la résolution est validée par une triple preuve cohérente, combinant une preuve côté utilisateur (mutt), une preuve Wireshark et une preuve côté destinataire de la réception du message.

### 4.2.1 Preuve mutt

Machine : atelier (tutu)

Action : envoi d’un message depuis mutt à toto@woodytoys.lab (sujet : YES DONE).

Résultat : mutt affiche ``Mail sent``, indiquant que le client a pu finaliser l’envoi via le serveur SMTP.

<img width="176" height="76" alt="image" src="https://github.com/user-attachments/assets/9f6d0015-fc68-443f-8275-d8b43fec229e" />


Déduction : contrairement à la situation initiale où mutt affichait un échec SMTP (554 5.7.1 Access denied), l’utilisateur a une confirmation d’envoi, ce qui est une première validation.

### 4.2.2 Preuve Wireshark

Machine : atelier

Résultat : 
* établissement TCP complet (SYN / SYN-ACK / ACK)
* banner serveur 220 mail.woodytoys.lab ESMTP Postfix
* MAIL FROM:<tutu@woodytoys.lab> accepté (250 2.1.0 Ok)
* RCPT TO:<toto@woodytoys.lab> accepté (250 2.1.5 Ok)
* DATA puis 354 End data ...
* acceptation finale : 250 2.0.0 Ok: queued as 4EEA7C9024
* clôture de session via QUIT et 221 2.0.0 Bye

<img width="1195" height="461" alt="image" src="https://github.com/user-attachments/assets/0a41bb35-d45e-442e-b09c-e658fc4f893a" />

Déduction : le serveur Postfix ne rejette plus et accepte désormais la commande ``RCPT TO`` puis met le message en file (queue-id 4EEA7C9024), ce qui est la preuve que le problème a été résolu.

### 4.2.3 réception du message côté directeur

Machine : directeur (toto)

Action : consultation via mutt après l’envoi depuis atelier.

Résultat : le message ``YES DONE`` est visible dans la liste des messages.

<img width="385" height="130" alt="image" src="https://github.com/user-attachments/assets/8bf47295-0935-495e-a8b2-0c5c7cb7dac7" />

Déduction : au delà de l’acceptation SMTP, la livraison est réussie puisque le destinataire reçoit et consulte le message.

# Usage des IAGs

````
Question : Dans ma trace, le serveur répond 554 5.7.1 Recipient address rejected: Access denied. Quelles règles Postfix peuvent provoquer un rejet à ce moment précis?
Réponse : le rejet correspond typiquement à des politiques de contrôle appliquées à la validation du destinataire et/ou aux droits de relai (recipient/relay restrictions, access maps, réseaux autorisés), ce qui oriente la recherche vers des paramètres de type mynetworks et restrictions SMTP.
````
````
Question : J’ai un rejet. Est-ce correct de dire que le serveur restreint certaines adresses ou c'est trop spécifique? Propose une formulation plus exacte.
Réponse : formulation plus rigoureuse, indiquant un rejet SMTP applicatif lié à une politique d’autorisation (accès/relai/recipient) plutôt qu’une restriction par adresse non démontrée.
````

````
Question : Que signifie exactement NOQUEUE: reject dans les logs Postfix?
Réponse : NOQUEUE signifie que le message n’a pas été mis en file d’attente (rejet avant queue-id), ce qui confirme un refus à l’entrée lors de la transaction SMTP.
````
````
Question : Est-ce que la formulation de ma déduction est correcte?
Réponse : le raisonnement général a été validé (rejet serveur, pas panne réseau) et il a proposé des ajustements pour mieux relier l’indice à une hypothèse de configuration (politique SMTP).
````
````
Question : Harmonise le style de mon rapport et reformule les passages, sans modifier le contenu technique.
Réponse : reformulation de certains passages en style académique et cohérence de la structure, sans modifier les éléments factuels ni les preuves.
````
````
Question : J’ai un doute : un rejet Recipient address rejected signifie-t-il forcément que l’utilisateur destinataire n’existe pas ?
Réponse : Non, car ce libellé peut recouvrir des causes différentes selon la politique configurée (contrôle d’accès, relai non autorisé, table de restrictions, domaines acceptés, etc.) ...
````