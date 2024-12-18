Troubleshooting web réalisé le 18/12/2024 par Lamand Cyril 2TL2 et Lamand Gaylor 2TL1
# Situation n°1
## Mise en contexte : 

_L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! . Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?_

## Découverte du problème :
Nous commençons par lancer tous les services puis nous allons tester le problème que le client nous a communiqué. Nous allons regarder l'affichage de la page web `blog.woodytoys.lab.` avec la commande : `links http://blog.woodytoys.lab.` depuis le poste directeur, nous allons aussi comparer avec la page principal et effectuer la commande `links http://www.woodytoys.lab.` Nous observons bien que ce sont les deux mêmes pages qui sont affichées.

![image](https://github.com/user-attachments/assets/55d993ca-c40d-44f6-aa37-5bae180966db)
![image](https://github.com/user-attachments/assets/1e0bc602-292b-45b0-a699-11918ace611b)
## Première approche :
### Commande de diagnostic
Nous retournons sur le serveur www et nous allons faire une première commande de diagnostic `netstat -lntu`.

![image](https://github.com/user-attachments/assets/57a41e6d-49bc-47ee-bcf0-836fadc8c5f9)

Cette commande nous permet entre autre de connaître les ports utilisés par le service sur le serveur et nous pouvons donc voir qu'il y a une écoute sur le port 80, qui est le port de base pour une page http mais aussi sur le port 8000.

Nous allons ensuite regarder et comparer quels ports sont utilisés par le service apache avec la commande `apache2ctl -S`.

![image](https://github.com/user-attachments/assets/8698d3b5-1d05-4332-9f73-18d85571b17d)

La commande nous montre bien que la page blog est sur le port 8000 et que la page principale est sur le port 80.

### Application de diagnostic :

Nous allons ensuite faire une capture Wireshark pour vérifier que le trafic quand nous essayons de lancer la page `blog.woodytoys.lab.`

![image](https://github.com/user-attachments/assets/c29f99fb-8ff0-40ac-9cf8-f3264e219029)

Grâce à cette capture nous pouvons voir que le port utilisé pour l'appel de la page blog est le port par défaut donc le port 80 et que la page affichée est la page principale (on la reconnait avec le WWW entre les balises \<h1\>). A part cela nous ne remarquons aucune autre erreur.

Nous allons maintenant forcer l'utilisation du port 8000 en rajoutant le `:8000` à la fin du lien : `links http://blog.woodytoys.lab.:8000`.

![image](https://github.com/user-attachments/assets/161836b2-c5ee-4a3c-b9c8-07dba3d700b6)

Cette fois-ci nous observons la bonne page, la page blog. Nous pouvons donc en déduire qu'il y a une mauvaise redirection au niveau du port 8000 quand on veut accéder à la page blog.

## Vérification du diagnostic :

Nous allons maintenant vérifier notre théorie en allant dans le fichier de conf du blog. Ce fichier se trouve dans le répertoire `/etc/apache2/sites-available/`. Pour ne pas se perdre dans le fichier de configuration nous allons directement regarder la ligne qui nous intéresse avec la commande `grep 'VirtualHost' /etc/apache2/sites-available/blog-woodytoys-lab.conf`.

![image](https://github.com/user-attachments/assets/8cc2dfe4-8865-4c29-b7ed-9ae3faf2c19a)

La ligne VirtualHost permet de définir un port d'écoute pour une page web, et cette ligne confirme bien notre théorie.

## Solution
Une solution simple serait de changer la valeur du port 8000 par 80 qui comme dit plus haut est le port par défaut d'une page http 1.1.
(Nous avons changé la valeur en éditant le fichier avec la commande `nano`).

![image](https://github.com/user-attachments/assets/2a60325d-b230-4a99-a783-b4ea505f1125)


### Résolution du problème
Après le changement de port, la page blog s'affiche correctement sans devoir spécifier un port avec la commande `links`.

![image](https://github.com/user-attachments/assets/71d9aa19-e02e-491f-ac42-6454abc82fab)

# Situation n°2
## Mise en contexte : 

"_L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment.  Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  
Aujourd'hui, le site http://www.woodytoys.lab refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.  
Pouvez-vous résoudre ce problème ?_"

## Découverte du problème :
Comme précédemment nous lançons tous les services des différents serveurs (dhcp, resolveur, soa, www).
Nous allons commencer par tester l'affichage des deux pages avec la commande `links`.

![image](https://github.com/user-attachments/assets/30974ee3-9da1-4afa-8f3f-31aca67a9a64)
![image](https://github.com/user-attachments/assets/96b1f02b-0ee7-4add-a1e1-d3812eba7c59)
![image](https://github.com/user-attachments/assets/f7e6fa99-c3f7-494a-b75f-d072cd3a6b83)

Nous observons bien la situation décrite, mais nous pouvons déjà récupérer un première information, l'erreur 404 quand il n'y a pas la précision du la page index.html. On peut en déduire que la page n'est pas reconnue et le serveur ne connait donc pas cette page.

## Première approche :
### Commande de diagnostic
Nous retournons sur le serveur www et nous allons faire une première commande de diagnostic `netstat -lntu`.

![image](https://github.com/user-attachments/assets/cbaff060-847a-4210-b5ba-dc52f0142daa)

Nous pouvons aussi essayer la commande `apache2ctl -S`.

![image](https://github.com/user-attachments/assets/393555f9-8d1a-4d7c-be37-5da9613d2c88)

Il n'y a rien d'anormal dans le résultat des deux commandes.

### Application de diagnostic :
Il n'y a pas besoin de faire une capture wireshark car nous avons suffisamment d'information pour trouver l'erreur de notre problème.

## Vérification du diagnostic :
Vu que nos deux commandes n'ont rien montré d'anormal, qu'il n'y a aucun problème pour la page blog et que nous sommes confrontés à une erreur 404, nous pouvons nous douter qu'il y a un problème au niveau de la redirection de la page par défaut.
Cette redirection se trouve dans le fichier de config de la page www. Comme plus haut, nous allons vérifier le fichier grâce à la commande grep qui nous permet de filtrer un fichier en affichant seulement les lignes contenant certains mots-clés : `grep 'DirectoryIndex' etc/apache2/sites-available/www-woodytoys-lab.conf`.

![image](https://github.com/user-attachments/assets/917d565d-6afa-481e-8946-6eaa35ec4d33)

Nous observons que la page par défaut est `home.html` mais cela devrait être `index.html`.
Nous allons donc changer cela grâce à la commande `nano` en éditant le fichier.


![image](https://github.com/user-attachments/assets/0b7cf2c3-e810-4082-83ca-427a8016f9a6)


Après avoir relancé le service apache : `service apache2 reload`.

![image](https://github.com/user-attachments/assets/10f37c00-e7a7-4b57-87b1-4a9f82662b18)


On voit que le problème est résolu pour la page www, nous n'avons plus besoin de préciser le `index.html`.

![image](https://github.com/user-attachments/assets/f85ef75a-a318-4fb1-aa3b-5ec480b407af)


