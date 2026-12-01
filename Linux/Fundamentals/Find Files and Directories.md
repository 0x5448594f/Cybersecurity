## Commandes
| Commande | Description                                                                                                                                                                                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| which    | Retourne le chemin du fichier ou lien qui permet d'executer la commande                                                                                                                                                                                             |
| find     | Permet de rechercher des fichiers ou dossier en fonction de filtres differents                                                                                                                                                                                      |
| locate   | Essaye de chercher a travers tous le systeme pour trouver notre fichier ou dossier. Locate est plus rapide que [[Find Files and Directories\|find]] en se basant sur un principe de base de donner local, avec toutes les informations sur les fichiers et dossier. |

### Which
```bash
Usage: which [options] [--] COMMAND [...]
Write the full path of COMMAND(s) to standard output.

  --version, -[vV] Print version and exit successfully.
  --help,          Print this help and exit successfully.
  --skip-dot       Skip directories in PATH that start with a dot.
  --skip-tilde     Skip directories in PATH that start with a tilde.
  --show-dot       Don't expand a dot to current directory in output.
  --show-tilde     Output a tilde for HOME directory for non-root.
  --tty-only       Stop processing options on the right if not on tty.
  --all, -a        Print all matches in PATH, not just the first
  --read-alias, -i Read list of aliases from stdin.
  --skip-alias     Ignore option --read-alias; don't read stdin.
  --read-functions Read shell functions from stdin.
  --skip-functions Ignore option --read-functions; don't read stdin.
```

#### Exemple:
```
which python
```

### Find
```bash
find <location> <options>
```

#### Exemple: 
Cette commande affichera tous les fichier:
 - finissant par **.conf**
 - etant cree par **root**
 - faisant une taille minimum de **20k**
 - etant modifier apres **2020-03-03**
 - et doit executer la commande ls -al pour les affichier
 - si il y a une erreur, alors elle est envoyer dans un fichier poubelle
```bash
find / -type f -name *.conf -user root -size +20k -newermt 2020-03-03 -exec ls -al {} \; 2>/dev/null
```

| Option              | Description                                                                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| -type -f            | Defini la recherche sur des fichiers uniquement                                                                                                 |
| -name *.conf        | Idique que l'element rechercher doit ce terminer par .conf                                                                                      |
| -user root          | Permet de filter tous les fichier par ceux cree par l'utilisateur root                                                                          |
| -size +20k          | Specifie que le fichier doit etre plus large que 20k                                                                                            |
| -newermt 2020-03-03 | Seulement les fichiers plus recent que le 2020-03-03                                                                                            |
| -exec ls -al {} \;  | Cette option permet d'executer des commandes avec la sortie de la commande. Le ```\``` permet d'echaper le ```;``` afin de terminer la commande |
| 2>/dev/null         | Permet d'echapper les erreurs dans un ```device null```                                                                                         |

### Locate

```bash
locate <location>
```

#### Update local database
```bash
sudo updatedb
```

#### Exemple
```bash
locate *.conf
/etc/GeoIP.conf
/etc/NetworkManager/NetworkManager.conf
/etc/UPower/UPower.conf
/etc/adduser.conf
```
