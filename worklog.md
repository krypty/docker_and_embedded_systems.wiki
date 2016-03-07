# Projet d'approfondissement - Docker
## Machine utilisée
* Archlinux 64 bits

## Compilation des outils de cross-compilation
paquet manquant: cpio
``` bash
sudo pacman -S cpio
```

## 24.02.2016

* tentative de compilation d'une toolchain ARM avec buildroot mais erreur suivante apparait:
``` bash
/usr/bin/gcc -DHAVE_CONFIG_H -I../ncurses -I. -I/home/gary/workspace/xu3/buildroot/output/host/usr/include -D_GNU_SOURCE -DNDEBUG -I. -I../include -I/home/gary/workspace/xu3/buildroot/output/host/usr/include/ncurses -O2 -I/home/gary/workspace/xu3/buildroot/output/host/usr/include  --param max-inline-insns-single=1200 -fPIC -c ../ncurses/./base/lib_immedok.c -o ../obj_s/lib_immedok.o
In file included from ../ncurses/curses.priv.h:283:0,
                 from ../ncurses/lib_gen.c:19:
_25942.c:835:15: error: expected ‘)’ before ‘int’
../include/curses.h:1594:56: note: in definition of macro ‘mouse_trafo’
 #define mouse_trafo(y,x,to_screen) wmouse_trafo(stdscr,y,x,to_screen)
                                                        ^
/usr/bin/gcc -DHAVE_CONFIG_H -I../ncurses -I. -I/home/gary/workspace/xu3/buildroot/output/host/usr/include -D_GNU_SOURCE -DNDEBUG -I. -I../include -I/home/gary/workspace/xu3/buildroot/output/host/usr/include/ncurses -O2 -I/home/gary/workspace/xu3/buildroot/output/host/usr/include  --param max-inline-insns-single=1200 -fPIC -c ../ncurses/./base/lib_inchstr.c -o ../obj_s/lib_inchstr.o
Makefile:795: recipe for target '../obj_s/lib_gen.o' failed
make[2]: *** [../obj_s/lib_gen.o] Error 1
make[2]: *** Waiting for unfinished jobs....
make[2]: Leaving directory '/home/gary/workspace/xu3/buildroot/output/build/host-ncurses-5.9/ncurses'
Makefile:307: recipe for target '../lib/libncurses.so' failed
make[1]: *** [../lib/libncurses.so] Error 2
make[1]: *** Waiting for unfinished jobs....
make[1]: Leaving directory '/home/gary/workspace/xu3/buildroot/output/build/host-ncurses-5.9/progs'
package/pkg-generic.mk:182: recipe for target '/home/gary/workspace/xu3/buildroot/output/build/host-ncurses-5.9/.stamp_built' failed
make: *** [/home/gary/workspace/xu3/buildroot/output/build/host-ncurses-5.9/.stamp_built] Error 2
```

* suite à cela, tentative d'utiliser une machine virtuelle vierge (XUbuntu) --> Même erreur !
* utilisation de la machine virtuelle fournie (ubuntu) afin de compiler un hello world sur la cible
* compilation et exécution sur la cible du hello world OK

Attention: la configuration de la cible a été modifiée:
* passage de l'ip 192.168.0.11 --> DHCP
* ajout d'un passwd root afin de pouvoir utiliser scp (ssh ok sans cette modif)

Rédaction d'une première version du cahier des charges et d'un planning

## 25.02.2016

Suite à une discussion avec un camarade de classe, ce dernier m'a fait remarqué que le script que j'utilisait pour cloner et customiser buildroot n'était plus à jour. Il m'a passé un autre document avec un patch et des adresses git à jour. Ce document se nomme "sp.02.2_mas_csel_environnement_linux_embarque_exercices.pdf" rédigé par M.Gachet

Grâce à ce document, l'erreur de compilation concernant ncurses a disparu et j'ai pu cross compiler et deployer un hello world sur la cible.

Note: j'ai adapté le script "install-environment" pour le rendre fonctionnel sur mon système Archlinux (apt-get est remplacé par pacman). Ce script est uniquement destiné à mes besoins personnels et n'est pas forcément adapté à une autre distribution basée sur Archlinux ou pas.
Voici le script en question:

``` bash
#!/bin/bash
SCRIPTDIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
echo "${SCRIPTDIR}"

sudo mkdir -p /tftpboot
sudo chown $USER /tftpboot

#install buildroot repository & generte rootfs + Linux kernel + u-boot
mkdir -p ~/workspace/xu3
cd ~/workspace/xu3
git clone git://git.buildroot.net/buildroot
cd buildroot
git checkout -b xu3 2015.11.1
patch -p1 < ${SCRIPTDIR}/config/buildroot-xu3.patch
cp ${SCRIPTDIR}/config/bl* board/hardkernel/xu3
cp ${SCRIPTDIR}/config/tz* board/hardkernel/xu3
chmod +x board/hardkernel/xu3/post_image_creation.sh
chmod +x board/hardkernel/xu3/pre_image_creation.sh
make odroidxu3_defconfig
```
## 02.03.2016

Tentative de compilation de Docker sur Intel x64.
Pour compiler Docker, il faut que Docker soit installé (voir [Setting Up a Dev Environnment](https://docs.docker.com/v1.5/contributing/devenvironment/))!

Il faut que Docker soit installé, pour ce faire j'ai suivi ce lien [https://docs.docker.com/v1.5/installation/]

Note: sous Ubuntu, il ne faut pas oublier de reboot la machine après l'installation et d'ajouter l'utilisateur courant au groupe docker:

``` bash
sudo groupadd docker
sudo chown root:docker /var/run/docker.sock
sudo usermod -a -G docker $USERNAME
sudo reboot
```

Avant de continuer, on s'assure que Docker est fonctionnel en tenant de lancer bash depuis un container Ubuntu
``` bash
sudo docker -d
sudo docker run -i -t ubuntu /bin/bash
```

La compilation:

``` bash
mkdir ~/docker_build && cd ~/docker_build
$ git clone https://git@github.com/docker/docker
$ cd docker
```

De manière à pouvoir reproduire ces manipulations sans trop de problèmes, j'ai choisi de figer la version de Docker sur laquelle on va se baser, à savoir docker v1.10.2

``` bash
git checkout tags/v1.10.2 -b my_docker_branch
```

Lancement de la compilation
``` bash
make build
make cross
```

Dans le dossier ./bundles/1.10.2/cross/linux/arm on trouve le binaire prêt à être copié sur la cible

Note: en raison de problèmes liés à ssh, je n'ai pas pu me connecter à la cible et faire un scp. J'ai donc effectué le transfert via clé usb.

``` bash
# à faire sur la cible
mount -t vfat /dev/sda1 /mnt/usb
cp /mnt/usb/docker-1.10.2 /docker
chmod +x /docker
```

On peut vérifier que docker est fonctionnel en faisant un `./docker --help`

## 07.03.2016

La cross compilation évoquée le 02.03.2016 fonctionne et produit bien un binaire exécutable sur la cible ARM mais le binaire n'intègre pas toutes les fonctionnalités désirées.
En effet, le binaire intègre que la partie cliente de Docker, celle qui permet de se connecter à un remote daemon; mais il n'est pas possible de faire tourner des containers sur la cible car le binaire n'intègre pas l'autre fonctionnalité essentielle de Docker, le deamon.

Cette semaine, j'ai donc exploré plusieurs pistes dans le but d'obtenir un binaire complet intégrant le daemon. Voici les pistes et idées que j'ai explorée

1. Modifier le Makefile de Docker pour autoriser l'intégration du daemon (flag CLIENTONLY="") --> erreurs de compilation. TODO: investiguer un peu plus cette solution.

2. Voir comment le paquet Docker de Alarm a été cross compilé et s'en inspiré

3. Utiliser le binaire de Docke de Alarm --> problème: les libs ne sont pas intégrées au binaire, il faut donc les trouver et les installer sur le système. toask: est-ce que ces libs peuvent être ajoutées à la création du système avec buildroot ou en modifiant le kernel actuel ?

Modification du planning: utiliser Alarm comme base (comme cela avait été fait pour le travail de Bachelor de l'étudiant) et continuer sur la sécurité afin d'ajouter de la valeur à ce PA. Revenir à la fin sur la cross compilation de Docker.
