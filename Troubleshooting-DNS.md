Troubleshooting DNS réalisé le 18/12/2024 par Lamand Cyril 2TL2

# Situation n°1
## Mise en contexte :
"_Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  A vous d'analyser la situation, de collecter les symptômes pour comprendre le problème puis de corriger les configurations._"

## Découverte du problème et premier diagnostic :
Pour commencer, je lance les différents services sur mes routeurs et je ne remarque aucune anomalie à leur lancement.

J'ai effectué de simples `ping` vers une machine locale, `ping 192.168.0.1` qui correspond à l'adresse ip local du serveur `"DHCP"` et un `ping 8.8.8.8` qui est l'adresse ip du serveur dns de chez google et je n'ai eu aucune perte de paquets dans les deux cas.

![image](https://github.com/user-attachments/assets/56aea06e-49de-4cbd-b40f-37dd165cdb4f)

![image](https://github.com/user-attachments/assets/f8044f66-3679-44fc-bd0f-1ccea4bc06fb)

J'ai ensuite essayé le `ping` avec leur nom mais cela n'a pas fonctionné (`ping dhcp.woodytoys.lab` et `ping www.google.com`).

![image](https://github.com/user-attachments/assets/5e319ec6-67aa-4ff5-a877-e1a15bfa1aac)

![image](https://github.com/user-attachments/assets/c373561b-1239-4278-a177-223d266ea3b5)

On observe directement une erreur liée à la résolution des noms, `Temporary failure in name resolution`. Cela nous permet de savoir que le client est incapable de résoudre les noms de domaines. Ce n'est donc pas un problème de réseau mais bien de serveur DNS.

## Outils de diagnostic :
J'ai ensuite effectué un `ping www.google.com` pendant une capture wireshark dans le but de vérifier si le résolveur recevait bien les requêtes faites par le poste de direction.

![image](https://github.com/user-attachments/assets/55c995fd-5e86-45b1-90e3-6c1ba6f6f929)

On observe que le `ping` est `"refused"` et que le résolveur essaye de plusieurs manières, même en rajoutant .woodytoys.lab. derrière le ping et cherche aussi bien en ipv4 qu'en ipv6 (A et AAAA).

Quand j'ai lancé le résovleur, j'ai utilisé la commande `named -g` qui permet de lancer le service en avant plan et donc on peut voir plusieurs informations tel que le type du `ping`.

![image](https://github.com/user-attachments/assets/8ac54c4b-612f-4eb5-9f10-8e1cb9e33904)

Le type de ce ping est un `allow-query-cache did not match`.

## Regroupement des informations

Avec tous les messages d'erreurs qu'on a amassé on peut déduire où se trouve l'erreur dans notre serveur résolveur. On sait qu'on doit regarder dans le named.conf où se trouve la ligne `allow-recursion`.
On va d'abord jeter un œil à notre théorie avec la commande `grep -A 5 "allow-recursion" /etc/bind/named.conf` qui permet d'afficher seulement quelques lignes d'un fichier à partir d'un mot-clé.

![image](https://github.com/user-attachments/assets/be5a8c40-24c1-4017-b942-8f82252836ab)

On observe bien qu'il y a une erreur au niveau de l'`allow-recursion` car il y a un mauvais réseau encodé (on travail dans le réseau `192.168.0.0 /24` et il est encodé `192.168.1.0 /24`. Ce mauvais réseau encodé fait que notre résolveur refuse nos requêtes.

## Solution :
Il suffit d'utiliser un éditeur de fichier tel que `nano` et de mettre le bon réseau.
Il faut bien sûr relancer le service pour appliquer la modification.

![image](https://github.com/user-attachments/assets/91da0591-eb9b-40b3-a69d-0cef7efac1b8)

![image](https://github.com/user-attachments/assets/85696933-e6d1-4cde-8ea0-738d7fad9492)


Quand on lance un `ping` vers `www.google.com` et `dhcp.woodytoys.lab`, il n'y a plus aucun problème de résolution de nom et il n'y pas de perte de paquet.

# Situation n°2

## Découverte du problème et premier diagnostic :

Comme dans la situation précédente, je lance tous les services et je teste avec des commandes `ping` depuis un des postes clients vers des adresses locales et publics tels que `8.8.8.8`et `192.168.0.1`.

![image](https://github.com/user-attachments/assets/edf61d37-1644-4eb8-98ab-1787bd68d6f8)

J'essaye ensuite avec des `name serveur` en public et en local donc `ping www.google.com` et ping `dhcp.woodytoys.lab`.

![image](https://github.com/user-attachments/assets/de8b7840-4bf8-4dc4-a28c-cc3bf4b1d39a)

Il n'y a aucun problème pour `ping www.google.com` mais bien pour le dhcp, j'ai donc essayé avec d'autres machines dans le but de voir si c'était seulement le serveur dhcp en local qui avait un problème mais aucun des autres serveurs locaux ne pouvait être `ping`.
![image](https://github.com/user-attachments/assets/b60b4152-8c19-47bb-8179-cb14d9547d01)

Cette fois-ci l'erreur affichée est `Name or service  not know`.

## Outils de diagnostic :

Vu qu'il n'y a pas de problème pour `ping www.google.com` c'est que le problème vient plutôt du SOA je vais donc effectuer une capture entre le résolveur et le SOA.

![image](https://github.com/user-attachments/assets/b9af0013-9c14-4e9a-af63-cf8eb92e1d14)

![image](https://github.com/user-attachments/assets/1af08b23-2b2b-43b7-984d-dc371fbe4364)

Après avoir effectué plusieurs `ping`, un vers le soa et puis vers le mail, on voit qu'il y a un `ICMP Port unreachable`. C'est le SOA (`192.168.0.3`) qui envoi ce message au résolveur (´192.168.0.2`). Le résolveur n'a donc pas reçu ce message soit parce qu'il n'écoute pas sur ce port soit car son port est fermé.

Comme plus haut nous allons profiter du `named -g` pour regarder le type d'erreur le résolveur nous renvoi quand nous avons essayé les différents `ping`.

![image](https://github.com/user-attachments/assets/b7957e4b-eef0-4a94-96b6-40fa1662c81f)

On observe `network unreachable resolving´ ce qui est sûrement à cause d'un problème de connectivité réseau IPv6, le résolveur DNS ne parvient pas à atteindre les serveurs DNS publics.

## Regroupement des informations :
On peut en déduire une mauvaise configuration du SOA car il ne sait pas répondre aux requête du DNS.
Il peut y avoir plusieurs erreurs, soit le résolveur ne sait pas rediriger correctement les requêtes vers le SOA soit il y a une mauvaise gestion de la zone dans le SOA.

Pour vérifier ce défaut de configuration nous allons voir dans le fichier de configuration `/etc/bind/named.conf` du soa.

![393527023-ceec2c42-3ac9-4fd8-93f1-3b127c9b20cc](https://github.com/user-attachments/assets/891f5f2e-0298-4d9a-a693-6e72e4823df9)


## Solution :

Il ne reste plus qu'à modifier le champ `allow-query` en changeant l'adresse `127.0.0.1` en `localhost`. et rajouter l'adresse du soa : `192.168.0.3` dans le `listen-on`.

![393527030-40214347-aa58-45d6-b4cc-696a714bd811](https://github.com/user-attachments/assets/5ae19db7-3a0d-4235-8584-e08975c53cc7)


On relance ensuite le service et le problème de `ping` est réglé.



# Situation n°3
## Découverte du problème et premier diagnostic :
Comme dans les situations précédentes, je lance tous les services et je teste avec des commandes `ping` depuis un des postes clients vers des adresses locales et publics tels que `1.1.1.1` et `192.168.0.1`. J'essaye aussi avec les pings : `www.google.com` `ping mail.woodytoys.lab`et `ping www.woodytoys.lab`.

![image](https://github.com/user-attachments/assets/0595c506-1f0c-464f-8779-9fa02e908557)

![image](https://github.com/user-attachments/assets/59c803da-869e-4236-8193-874ac5014021)




Les `pings mail.woodytoys.lab` et `www.woodytoys.lab` affiche l'erreur `Name or service not known` alors que les autres n'ont eu aucun problème.

## Commande de diagnostic :
Nous allons tester le SOA et le résolveur avec la commande `dig @192.168.0.3 www.woodytoys.lab`.
Nous effectuons les `dig` sur le client et le résolveur pour atteindre le serveur de `www.woodytoys.lab`

![image](https://github.com/user-attachments/assets/80fde413-dd71-4b68-897a-b5e82caed08c)

![image](https://github.com/user-attachments/assets/485ad960-de34-46c3-baa3-0d87b799b012)

![image](https://github.com/user-attachments/assets/78a33184-55fb-475b-be2f-fc63ed0cd6a6)



Le résultat du `dig` est positif, nous avons bien un `QUERY` et une `ANSWER` et on voit aussi le `NOERROR` affiché. Par contre il ne trouve pas le nom de domaine. C'est donc un problème au niveau de notre résolveur car il ne `forward` pas correctement les requêtes.

## Outils de diagnostic :
Nous allons maintenant utiliser wireshark en effectuant une capture sur le résolveur.

![image](https://github.com/user-attachments/assets/59a2b627-ffdf-4268-b184-1c5bf76c0829)


Les réponses des requêtes DNS des adresses IP `192.168.0.11` (poste de direction) et `192.168.0.2` (résolveur) reviennent avec l'erreur : `No such name`. Normalement, le résolveur communique avec le SOA `192.168.0.3` sauf que dans la trace, l'adresse IP de ce dernier n'apparait pas, d'où l'erreur `No such name`. Ces erreurs concernent les requêtes `IPv4 (A)` et `IPv6(AAAA)`. Les adresses IP essayent donc de résoudre les noms mail.woodytoys.lab et www.woodytoys.lab sans y arriver. Cela indique que le serveur DNS ne connaît pas les zones pour woodytoys.lab.

Cette capture nous permet d'identifier un autre problème, en effet la tentative résolution des enregistrements pour mail.woodytoys.lab est ratée. Le serveur DNS cherche des informations en amont mais ne trouve rien. Cela indique une configuration incorrecte de la machine cliente (tentative de résolution d'un domaine erroné) et une absence de configuration DNS correcte pour le domaine woodytoys.lab.


Nous allons aussi regarder dans les logs du résolveur grâce à la mise en avant plan de la commande `named -g` et nous observons l'erreur `network unreachable resolving`. Encore une fois on voit que le résolveur est incapable de trouver les noms de domaines recherchés.

![image](https://github.com/user-attachments/assets/44b12759-e317-4fd5-949b-f1c73f882cc7)

## Regroupement des informations :

La configuration de `named.conf` du résolveur est incomplète. La partie de zone de woodytoys.lab est manquante.

Les zones de woodytoys n'ont pas été configurées et les services www et mail ne sont donc pas accessibles.

![image](https://github.com/user-attachments/assets/77fb5963-dfde-428a-bcd4-5e1f35f7ede7)

## Solution :
Pour régler ce problème, il faut configurer les zones `woodytoys.lab` et `0.168.192.in-addr.arpa` dans `named.conf` dans le résolveur.

![image](https://github.com/user-attachments/assets/745267d0-6892-46eb-b2da-467b91772506)

On relance le service et les pings `www.woodytoys.lab` et `mail.woodytoys.lab` fonctionnent correctement.
