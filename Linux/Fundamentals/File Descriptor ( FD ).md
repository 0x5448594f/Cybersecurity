Un **File Descroptor** est pour le systeme d'exploitation une reference, maintenue par le kernel, qui permet de au systeme de gerer les Entree/Sortie( **I/O** ). Il s'apparente a un identifiant unique d'un fichier ouvert ou une autre ressource I/O. Plus precisement, un File Descriptor est une maniere pour le systeme de garder un suivis actif de la connection I/O, comme lire ou ecrire un fichier.

Par defaut, les 3 premier FD dans Linux sont:
1. Ecoute d'echange de donnee
	- ```STDIN - 0```
2. Ecoute de donnee de sortie 
	- ```STDOUT - 1```
3. Ecoute de donne depuis la sortie qui serait lier a une erreur
	- ```STDOUT - 2```


