Dans Linux, les permissions sont la cle du controle des acces au fichiers et dossiers. C'est permissions sont assigner au utilisateurs et aux groupes, comme des cles serais distribuer a certaines personnes ou certains groupe de personnes. Chaque utilisateurs peut faire partie de plusieurs groupe et faire partie de groupe avec des acces different, leurs permettant de realiser certaines actions specifique sur des fichiers et/ou dossiers.

Chaque fichier ou dossier a un createur ( utilisateur ) et est associer a un groupe. Les permissions de ce fichier sont diffini par et le createur et le groupe, en determinant qu'elle action de ```lire```, ```ecrire``` et ```executer``` sont permissent.
Quand tu cree un fichier ou dossier, il devient automatiquement "le tien" et est associer au group que tu possede.

Par essence, les permission de Linux agissent comme une liste de regle et cle qui dictent qui peut avoir access ou modifier certaines ressources, assurant la securiter et une collaboration adequoite a travers le systeme.

Afin de rentrer dans un dossier, l'utilisateur doit posseder les droit ```d'execution```. Sans cette permission, l'utilisateur ne pourras voir/entrer dans le dossier.
Il est important de comprendre que la permission d'execution, permet seulement de cacher le contenu du dossier, mais egalement de l'empecher d'y acceder.
Pour executer une fichier dans un dossier, l'utilisateur a besoin d'avoir la permission d'execution correspondant au fichier. Pour modifier le contenu du dossier, l'utilisateur a besoin de la permission d'ecriture du dossier.

```bash
ls -l /etc/passwd

- rwx rw- r--   1 root root 1641 May  4 23:42 /etc/passwd
- --- --- ---   |  |    |    |   |__________|
|  |   |   |    |  |    |    |        |_ Date
|  |   |   |    |  |    |    |__________ File Size
|  |   |   |    |  |    |_______________ Group
|  |   |   |    |  |____________________ User
|  |   |   |    |_______________________ Number of hard links
|  |   |   |_ Permission of others (read)
|  |   |_____ Permissions of the group (read, write)
|  |_________ Permissions of the owner (read, write, execute)
|____________ File type (- = File, d = Directory, l = Link, ... )
```

# Changer des permissions

Il est possible de changer les permissions sur Linux avec la commande ```chmod```, les permissions du group de references ( ```u``` -> owner, ```g``` -> group, ```o``` -> other, ```a``` -> a) et ```+``` ou ```-``` pour ajouter ou supprimer la permission voulu.
Dans l'exemple suivant, partout du principe que nous avons un fichier ```shell``` et on veux changer ses permissions pour que ce scripts soit posseder par un utilisateur, le rendre non-executable et donner les permission de lecture et d'ecriture a tous les utilisateurs.


Il est possible de donner la permission de lecture a tous les utilisateur:

```bash
chmod a+r shell && ls -l shell

-rwxr-xr--   1 cry0l1t3 htbteam 0 May  4 22:12 shell
```


Mais egalement en utilisant des valeurs d'octet:

```bash
chmod 754 shell && ls -l shell

-rwxr-xr--   1 cry0l1t3 htbteam 0 May  4 22:12 shell
```


Prenons le temps de voir toutes les representation associer avec les octets pour mieux comprendre comment les assignation de permissions sont calculer.

```
Binary Notation:                4 2 1  |  4 2 1  |  4 2 1
----------------------------------------------------------
Binary Representation:          1 1 1  |  1 0 1  |  1 0 0
----------------------------------------------------------
Octal Value:                      7    |    5    |    4
----------------------------------------------------------
Permission Representation:      r w x  |  r - x  |  r - -
```

Si nous additionnons le sets de bits depuis les valeurs assigner dans la **representation binaire** depuis la **noration binaire**, nous avons la **valeur octal**. La **representation de permission** represente le set de bits dans la **representation binaire** en utilisant les 3 caracters, ce qui permet de plus facilement reconnaitre les permissions.

# Changer  le proprietaire

Pour changer le proprietaire et/ou le groupe assigner au fichier ou au dossier, nous pouvons utiliser la command chwon.

```bash
chown <user>:<group> <file/directory>
```

Exemple:

```bash
chown root:root shell && ls -l shell
```


# SUID & SGID

En plus des permission standard des utilisateurs et groupes, Linux permet de configurer des permissions special sur les fichier avec le **Set User ID** ( ```SID``` ) et **Set Group ID** (```SGID```) bit. C'est bits fonctione comme un passe d'acces temporaire, accordant au utilisateurs de lancer certain programme avec des privileges d'un autre utlisateur ou groupe. Par exeple, l'administrateur peut utiliser le **SUID** ou le **SGID** pour donner une elevation de privilege aux utilisateurs pour des applications specifique, permettant de realiser des taches avec les permissions necessaires, meme pour les utilisateurs qui normalement ne les ont pas.

La presence de ces permissions est indiquer par un **s** a la place du **x** habituel dans les permissions du fichier. Quand un programme avec le bit **SUID** ou **SGID**  est executer, il le lance avec les permissions du createur ou du groupe du fichier, plutot que celui de l'utilisateur. Ca peut etre utile pour certaines tache systeme, mais aussi introduire de potentiel risques de securite si c'est pas utiliser prudament.

# Sticky Bit

Un bit static dans Linux est comme un cadenat sur les fichiers dans les espaces partager. Quand il est assiger a un dossier, le bit static ajouter une couche de securite, assurant que seulement certain individus puissent modifier ou supprimer des fichiers, memem si les autres ont acces au dossiers.

Cette fonctionnaliter est speciallement utils dans les environnement partager, comme des dossiers publiques, quand plusieurs utilisateurs sont en train de travailler enssemble. En assignant un bit static a un dossier, vous assurez que les fichiers importants ne seront pas accidentellement ou malicieusement alterner par quelqu'un qui ne devrait pas avoir l'autorisation de le faire, ajoutant un important mur de securiter a des espaces de collaboration.

```bash
drw-rw-r-t 3 cry0l1t3 cry0l1t3   4096 Jan 12 12:30 scripts
drw-rw-r-T 3 cry0l1t3 cry0l1t3   4096 Jan 12 12:32 reports
```

Dans cette exemple, on voit que les deux dossiers ont un bit static. Seulement, le dossier ```reports``` a une ```T``` en majuscule, et le dossier scripts en a un en mminuscule ```t```.

Si le bit static est en majuscule (```T```), cela veut dire que les autres utilisateurs n'ont pas la permissions d'execution, et donc n'ont pas la capaciter de voir le contenu du dossier ni meme de lancer quelqu'onque programeme depuis celui ci.
Le bit static en minuscule (```t```) est un bit static sur la permission d'execution qui a ete donnee.
