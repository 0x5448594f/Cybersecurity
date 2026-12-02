Dans Linux, les permissions sont la cle du controle des acces au fichiers et dossiers. C'est permissions sont assigner au utilisateurs et aux groupes, comme des cles serais distribuer a certaines personnes ou certains groupe de personnes. Chaque utilisateurs peut faire partie de plusieurs groupe et faire partie de groupe avec des acces different, leurs permettant de realiser certaines actions specifique sur des fichiers et/ou dossiers.

Chaque fichier ou dossier a un createur ( utilisateur ) et est associer a un groupe. Les permissions de ce fichier sont diffini par et le createur et le groupe, en determinant qu'elle action de ```lire```, ```ecrire``` et ```executer``` sont permissent.
Quand tu cree un fichier ou dossier, il devient automatiquement "le tien" et est associer au group que tu possede.

Par essence, les permission de Linux agissent comme une liste de regle et cle qui dictent qui peut avoir access ou modifier certaines ressources, assurant la securiter et une collaboration adequoite a travers le systeme.

Afin de rentrer dans un dossier, l'utilisateur doit posseder les droit ```d'execution```. Sans cette permission, l'utilisateur ne pourras voir/entrer dans le dossier.
Il est important de comprendre que la permission d'execution, permet seulement de cacher le contenu du dossier, mais egalement de l'empecher d'y acceder.
Pour executer une fichier dans un dossier, l'utilisateur a besoin d'avoir la permission d'execution correspondant au fichier. Pour modifier le contenu du dossier, l'utilisateur a besoin de la permission d'ecriture du dossier.

```bash
cry0l1t3@htb[/htb]$ ls -l /etc/passwd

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

## Changer des permissions
Il est possible de changer les permissions sur Linux avec la commande ```chmod```, les permissions du group de references ( ```u``` -> owner, ```g``` -> group, ```o``` -> other, ```a``` -> a) et ```+``` ou ```-``` pour ajouter ou supprimer la permission voulu.
Dans l'exemple suivant, partout du principe que nous avons un fichier ```shell``` et on veux changer ses permissions pour que ce scripts soit posseder par un utilisateur, le rendre non-executable et donner les permission de lecture et d'ecriture a tous les utilisateurs.