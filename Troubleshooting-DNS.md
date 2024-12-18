Troubleshooting DNS réalisé le 18/12/2024 par Lamand Cyril 2TL2

# Situation n°1
## Mise en contexte :
"_Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  A vous d'analyser la situation, de collecter les symptômes pour comprendre le problème puis de corriger les configurations._"

## Découverte du problème et premier diagnostic :
Pour commencer je lance les différents service sur mes routeurs et je remarque aucune anomalie à leur lancement.

J'ai effectuer de simples `ping` vers une machine local, `ping 192.168.0.1` qui correspond à l'adresse ip local du serveur `"DHCP"` et un `ping 8.8.8.8` qui est l'adresse ip du serveur dns de chez google et je n'ai eu aucune perte de paquet dans les deux cas.

![image](https://github.com/user-attachments/assets/56aea06e-49de-4cbd-b40f-37dd165cdb4f)

![image](https://github.com/user-attachments/assets/f8044f66-3679-44fc-bd0f-1ccea4bc06fb)

J'ai ensuite essayer le `ping` avec leur nom mais cela n'a pas fonction (`ping dhcp.woodytoys.lab` et `ping www.google.com`).

![image](https://github.com/user-attachments/assets/5e319ec6-67aa-4ff5-a877-e1a15bfa1aac)

![image](https://github.com/user-attachments/assets/c373561b-1239-4278-a177-223d266ea3b5)

On observe directement une erreur liée à la résolution des noms, `Temporary failure in name resolution`. Cela nous permet de savoir que le client est incapable de résoudre les noms de domaines. Ce n'est donc pas un problème de réseau mais bien de server DNS.

## outils de diagnostic :
J'ai ensuite effectué un `ping www.google.com` pendant une capture wireshark dans le but de vérifier si le résolveur recevait bien les requêtes faites par le poste de direction.

![image](https://github.com/user-attachments/assets/55c995fd-5e86-45b1-90e3-6c1ba6f6f929)

On observe que le `ping` est `"refused"` et que le résolveur essayer de plusieurs manières, même en rajoutant .woodytoys.lab. derrière le ping et cherche aussi bien en ipv4 qu'en ipv6 (A et AAAA).

Quand j'ai lancé le résovleur j'ai utilisé la commande `named -g` qui permet de lancer le service en avant plan et donc on peut voir plusieurs information tels que le type du `ping`.

![image](https://github.com/user-attachments/assets/8ac54c4b-612f-4eb5-9f10-8e1cb9e33904)

Le type de ce ping est un `allow-query-cache did not match`.

## Regroupement des informations

Avec toutes les messages d'erreurs qu'on a amassés on peut déduire où se trouve l'erreur dans notre serveur résolveur. On sait qu'on doit regarder dans le named.conf où se trouve la ligne `allow-recursion`.
On va d'abord jeter un oeil à notre théorie avec la commande `grep -A 5 "allow-recursion" /etc/bind/named.conf` qui permet d'afficher seulement quelques lignes d'un fichier à partir d'un mot-clé.

![image](https://github.com/user-attachments/assets/be5a8c40-24c1-4017-b942-8f82252836ab)

On observe bien qu'il y a une erreur au niveau de l'`allow-recursion` car il y a un mauvais réseau encodée (on travail dans le réseau `192.168.0.0 /24` et il est encodé `192.168.1.0 /24`. Ce mauvais réseau encodé fait que notre résolveur refuse nos requêtes

## Solution :
Il suffit d'utiliser un éditeur de fichier tels que `nano` et de mettre le bon réseau.
Il faut bien sûr relancer le service pour appliquer la modification.

![image](https://github.com/user-attachments/assets/91da0591-eb9b-40b3-a69d-0cef7efac1b8)

![image](https://github.com/user-attachments/assets/85696933-e6d1-4cde-8ea0-738d7fad9492)


Quand on lance un `ping` vers `www.google.com` et `dhcp.woodytoys.lab`, il n'y a plus aucun problème de résolution de nom et il n'y pas de perte de paquet.
