Grace au lignes de commandes, il est possible simplement d'avoir des informations sur le systeme couramment utiliser.

| Commande | Description                                                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| whoami   | Affiche le nom de l'utilisateur courant                                                                                             |
| id       | Retourne l'identiter de l'utilisateur                                                                                               |
| hostname | affiche le nom du systeme courant                                                                                                   |
| uname    | Affiche les informations basic sur le systeme d'exploitation, comme son nom et des informations hardware                            |
| pwd      | Retourne le chemin du dossier courant                                                                                               |
| ifconfig | La commande ifconfig est utiliser pour assigner ou voir les adresses de connection et/ou pour configurer ses adresses de connection |
| ip       | La commande ip permet d'afficher et de manipuler le routage, les periferique resaux, les interfaces et les tunnels                  |
| netstat  | Affiche le status du reseaux                                                                                                        |
| ss       | Une autre commande pour investiguer les [[Hardware\|Sockets]]                                                                       |
| who      | Affiche qui est connecter                                                                                                           |
| env      | Affiche les variable d'environement ou permet d'en assigner une                                                                     |
| lsblk    | Liste les appareil de stockage                                                                                                      |
| lsusb    | Liste les appareil USB                                                                                                              |
| lsof     | Liste les fichiers ouverts                                                                                                          |
| lspci    | Affiche les appareil [[Hardware\|PCI]]                                                                                              |

## Read files informations
```bash
hostname@username[~]$ ls -l

total 32
drwxr-xr-x 2 cry0l1t3 htbacademy 4096 Nov 13 17:37 Desktop
drwxr-xr-x 2 cry0l1t3 htbacademy 4096 Nov 13 17:34 Documents
drwxr-xr-x 3 cry0l1t3 htbacademy 4096 Nov 15 03:26 Downloads
drwxr-xr-x 2 cry0l1t3 htbacademy 4096 Nov 13 17:34 Music
drwxr-xr-x 2 cry0l1t3 htbacademy 4096 Nov 13 17:34 Pictures
drwxr-xr-x 2 cry0l1t3 htbacademy 4096 Nov 13 17:34 Public
drwxr-xr-x 2 cry0l1t3 htbacademy 4096 Nov 13 17:34 Templates
drwxr-xr-x 2 cry0l1t3 htbacademy 4096 Nov 13 17:34 Videos
```

| Content      | Description                                                                              |
| ------------ | ---------------------------------------------------------------------------------------- |
| drwxr-xr-x   | Type es permissions du fichier                                                           |
| 2            | Nombre de lien "dur" du fichier/dossier                                                  |
| cry0l1t3     | Nom du createur du fichier                                                               |
| htbacademy   | Groupe du createur du fichier                                                            |
| 4096         | Taille du fichier ou nombre de bloc utiliser pour sauvegarder les information du dossier |
| Nov 13 17:37 | Date et heure de la derniere modification du fichier                                     |
| Desktop      | Nom du fichier/dossier                                                                   |
