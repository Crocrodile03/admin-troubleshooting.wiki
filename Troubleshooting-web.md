Troubleshooting web réalisé par Cyril et Gaylor Lamand

# Situation n°1
## Mise en contexte : 

_L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! . Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?_

## Découverte du problème :
Nous commençons par lancer tous les services puis nous allons tester le problème que le client nous a communiqué. Nous allons regarder l'affichage de la page web "_blog.woodytoys.lab._" avec la commande : links http://blog.woodytoys.lab. depuis le poste directeur, nous allons aussi comparer avec la page principal et effectuer la commande links http://www.woodytoys.lab. Nous observons bien que ce sont les deux mêmes pages qui sont affichées.

![image](https://github.com/user-attachments/assets/55d993ca-c40d-44f6-aa37-5bae180966db)
![image](https://github.com/user-attachments/assets/1e0bc602-292b-45b0-a699-11918ace611b)
## Première approche :
### Commande de diagnostique
Nous retournons sur le serveur www et nous allons faire une première commande de diagnostique _netstat -lntu_.

![image](https://github.com/user-attachments/assets/57a41e6d-49bc-47ee-bcf0-836fadc8c5f9)

Cette commande nous permet entre autre de connaître les ports utilisés par le service sur le serveur et nous pouvons donc voir qu'il y a une écoute sur le port 80, qui est le port de base pour une page http mais aussi sur le port 8000.

Nous allons ensuite regarder et comparer quels ports sont utilisés par le service apache avec la commande "_apache2ctl -S_".

![image](https://github.com/user-attachments/assets/8698d3b5-1d05-4332-9f73-18d85571b17d)

La commande nous montre bien que la page blog est sur le port 8000 et que la page principale est sur le port 80.

### Application de diagnostique :

Nous allons ensuite faire une capture Wireshark pour vérifier que le trafic quand nous essayons de lancer la page blog.woodytoys.lab.

![image](https://github.com/user-attachments/assets/c29f99fb-8ff0-40ac-9cf8-f3264e219029)

Grâce à cette capture nous pouvons voir que le port utilisé pour l'appel de la page blog est le port par défaut donc le port 80 et que la page affiché est la page page principale (on la reconnait avec le WWW entre les balises \<h1\>). A part cela nous ne remarquons aucune autre erreur.

Nous allons maintenant forcer l'utilisation du port 8000 en le rajoutant le ":8000" a la fin du lien : "links http://blog.woodytoys.lab.:8000"

![image](https://github.com/user-attachments/assets/161836b2-c5ee-4a3c-b9c8-07dba3d700b6)

Cette fois-ci nous observons la bonne page, la page blog. Nous pouvons donc en déduire qu'il y a une mauvaise redirection au niveau du port 8000 quand on veut accéder à la page blog.

## Vérification du diagnostic :

Nous allons maintenant vérifier notre théorie en allant dans le fichier de conf du blog. Ce fichier ce trouve dans le répertoire "/etc/apache2/sites-available/". Pour ne pas se perdre dans le fichier de configuration nous allons directement regarder la ligne qui nous intéresse avec la commande "grep 'VirtualHost' /etc/apache2/sites-available/blog-woodytoys-lab.conf"

![image](https://github.com/user-attachments/assets/8cc2dfe4-8865-4c29-b7ed-9ae3faf2c19a)

La ligne VirtualHost permet de définir un port d'écoute pour une page web, et cette ligne confirme bien notre théorie

## Solution
Une solution simple serait de changer la valeur du port 8000 par 80 qui comme dit plus haut est le port par défaut d'une page http 1.1.
(Nous avons changer la valeur en éditant le fichier avec la commande nano)

![image](https://github.com/user-attachments/assets/2a60325d-b230-4a99-a783-b4ea505f1125)


### Résolution du problème
Après le changement de port, la page blog s'affiche correctement sans devoir spécifier un port avec la commande links

![image](https://github.com/user-attachments/assets/71d9aa19-e02e-491f-ac42-6454abc82fab)
