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

3. Utiliser le binaire de Docker de Alarm --> problème: les libs ne sont pas intégrées au binaire, il faut donc les trouver et les installer sur le système. toask: est-ce que ces libs peuvent être ajoutées à la création du système avec buildroot ou en modifiant le kernel actuel ?

Modification du planning: utiliser Alarm comme base (comme cela avait été fait pour le travail de Bachelor de l'étudiant) et continuer sur la sécurité afin d'ajouter de la valeur à ce PA. Revenir à la fin sur la cross compilation de Docker.

## 09.03.2016

J'ai tenté de savoir si le système actuellement installé sur la cible remplisser les pre-requis pour y faire tourner Docker.
Docker fournit un script qui permet de vérifier la configuration du système, ce script se nomme check-config.sh et se trouve dans ./contrib/check-config.sh.

Quand j'exécute ce script sur ma machine personnelle, le test passe:

``` bash
info: reading kernel config from /proc/config.gz ...

Generally Necessary:
- cgroup hierarchy: properly mounted [/sys/fs/cgroup]
- CONFIG_NAMESPACES: enabled
- CONFIG_NET_NS: enabled
- CONFIG_PID_NS: enabled
- CONFIG_IPC_NS: enabled
- CONFIG_UTS_NS: enabled
- CONFIG_DEVPTS_MULTIPLE_INSTANCES: enabled
- CONFIG_CGROUPS: enabled
- CONFIG_CGROUP_CPUACCT: enabled
- CONFIG_CGROUP_DEVICE: enabled
- CONFIG_CGROUP_FREEZER: enabled
- CONFIG_CGROUP_SCHED: enabled
- CONFIG_CPUSETS: enabled
- CONFIG_MEMCG: enabled
- CONFIG_MACVLAN: enabled (as module)
- CONFIG_VETH: enabled (as module)
- CONFIG_BRIDGE: enabled (as module)
- CONFIG_BRIDGE_NETFILTER: enabled (as module)
- CONFIG_NF_NAT_IPV4: enabled (as module)
- CONFIG_IP_NF_FILTER: enabled (as module)
- CONFIG_IP_NF_TARGET_MASQUERADE: enabled (as module)
- CONFIG_NETFILTER_XT_MATCH_ADDRTYPE: enabled (as module)
- CONFIG_NETFILTER_XT_MATCH_CONNTRACK: enabled (as module)
- CONFIG_NF_NAT: enabled (as module)
- CONFIG_NF_NAT_NEEDED: enabled
- CONFIG_POSIX_MQUEUE: enabled

Optional Features:
- CONFIG_USER_NS: missing
- CONFIG_SECCOMP: enabled
- CONFIG_MEMCG_KMEM: enabled
- CONFIG_MEMCG_SWAP: enabled
- CONFIG_MEMCG_SWAP_ENABLED: enabled
- CONFIG_BLK_CGROUP: enabled
- CONFIG_IOSCHED_CFQ: enabled
- CONFIG_BLK_DEV_THROTTLING: enabled
- CONFIG_CGROUP_PERF: missing
- CONFIG_CGROUP_HUGETLB: missing
- CONFIG_NET_CLS_CGROUP: enabled (as module)
- CONFIG_CGROUP_NET_PRIO: missing
- CONFIG_CFS_BANDWIDTH: enabled
- CONFIG_FAIR_GROUP_SCHED: enabled
- CONFIG_RT_GROUP_SCHED: missing
- CONFIG_EXT3_FS: missing
- CONFIG_EXT3_FS_XATTR: missing
- CONFIG_EXT3_FS_POSIX_ACL: missing
- CONFIG_EXT3_FS_SECURITY: missing
    (enable these ext3 configs if you are using ext3 as backing filesystem)
- CONFIG_EXT4_FS: enabled (as module)
- CONFIG_EXT4_FS_POSIX_ACL: enabled
- CONFIG_EXT4_FS_SECURITY: enabled
- Storage Drivers:
  - "aufs":
    - CONFIG_AUFS_FS: missing
  - "btrfs":
    - CONFIG_BTRFS_FS: enabled (as module)
  - "devicemapper":
    - CONFIG_BLK_DEV_DM: enabled (as module)
    - CONFIG_DM_THIN_PROVISIONING: enabled (as module)
  - "overlay":
    - CONFIG_OVERLAY_FS: enabled (as module)
  - "zfs":
    - /dev/zfs: missing
    - zfs command: missing
    - zpool command: missing
```

Cependant, quand je veux exécuter ce script sur la cible, bash ne fonctionne pas.
Après quelques recherches, je trouve que busybox ne fournit pas bash mais ash et que les scripts ne sont pas interopérables. Je décide donc de laisser tomber ce script.
Je remarque que le script en question est inspiré d'un autre script `lxc-check-config.ln`. Celui-ci utilisant sh et comme lxc est un pre-requis de docker, je me suis dit que si ce script ne passait pas alors il n'y a aucune chance que celui de Docker passe.

J'ai donc exécuté le script lxc sur la cible.

``` bash
--- Namespaces ---
Namespaces: ./lxc-checkconfig.in: line 65: zgrep: not found
required
Utsname namespace: ./lxc-checkconfig.in: line 66: zgrep: not found
missing
Ipc namespace: ./lxc-checkconfig.in: line 67: zgrep: not found
required
Pid namespace: ./lxc-checkconfig.in: line 68: zgrep: not found
required
User namespace: ./lxc-checkconfig.in: line 69: zgrep: not found
missing
Network namespace: ./lxc-checkconfig.in: line 70: zgrep: not found
missing
Multiple /dev/pts instances: ./lxc-checkconfig.in: line 71: zgrep: not found
missing

--- Control groups ---
./lxc-checkconfig.in: line 82: zgrep: not found
./lxc-checkconfig.in: line 89: zgrep: not found
Cgroup: ./lxc-checkconfig.in: line 91: zgrep: not found
required
Cgroup namespace: ./lxc-checkconfig.in: line 98: zgrep: not found
required
Cgroup device: ./lxc-checkconfig.in: line 99: zgrep: not found
missing
Cgroup sched: ./lxc-checkconfig.in: line 100: zgrep: not found
missing
Cgroup cpu account: ./lxc-checkconfig.in: line 101: zgrep: not found
missing
Cgroup memory controller: sh: 3: unknown operand
./lxc-checkconfig.in: line 107: zgrep: not found
missing
./lxc-checkconfig.in: line 108: zgrep: not found

--- Misc ---
Veth pair device: ./lxc-checkconfig.in: line 111: zgrep: not found
missing
Macvlan: ./lxc-checkconfig.in: line 112: zgrep: not found
missing
Vlan: ./lxc-checkconfig.in: line 113: zgrep: not found
missing
File capabilities: sh: 2: unknown operand

Note : Before booting a new kernel, you can check its configuration
usage : CONFIG=/path/to/config ./lxc-checkconfig.in
```

On remarque déjà que le script utilise un utilitaire zgrep qui n'est pas disponible sur la cible...
J'ai donc modifié le script de manière à remplacer zgrep par grep:

Par chance, j'ai trouvé un patch qui supprime la dépendance à zgrep.
lien: https://github.com/armcc/lxc/raw/8c6edda4fc43056081ae7a32024fd6dd2d6638f9/src/lxc/lxc-checkconfig.in

En relançant le script sur la cible, on obtient:

```bash
--- Namespaces ---
Namespaces: enabled
Utsname namespace: enabled
Ipc namespace: enabled
Pid namespace: enabled
User namespace: missing
Network namespace: enabled
Multiple /dev/pts instances: missing

--- Control groups ---
Cgroup: enabled
Cgroup namespace: required
Cgroup device: missing
Cgroup sched: enabled
Cgroup cpu account: enabled
Cgroup memory controller: missing
Cgroup cpuset: missing

--- Misc ---
Veth pair device: enabled
Macvlan: enabled
Vlan: enabled
Bridges: enabled
Advanced netfilter: enabled
CONFIG_NF_NAT_IPV4: enabled
CONFIG_NF_NAT_IPV6: enabled
CONFIG_IP_NF_TARGET_MASQUERADE: enabled
CONFIG_IP6_NF_TARGET_MASQUERADE: enabled
CONFIG_NETFILTER_XT_TARGET_CHECKSUM: enabled

--- Checkpoint/Restore ---
checkpoint restore: missing
CONFIG_FHANDLE: missing
CONFIG_EVENTFD: enabled
CONFIG_EPOLL: enabled
CONFIG_UNIX_DIAG: missing
CONFIG_INET_DIAG: enabled
CONFIG_PACKET_DIAG: missing
CONFIG_NETLINK_DIAG: enabled
File capabilities: enabled

Note : Before booting a new kernel, you can check its configuration
usage : CONFIG=/path/to/config ./lxc-checkconfig.in
```

On remarque que certains modules du kernel sont manquants comme "User namespace" par exemple.
Les pré-requis de lxc ne sont pas satisfaits, donc ceux de Docker non plus.

J'ai ensuite tenté d'installer un système tout frais sur une autre carte SD (personnelle) en suivant le document "sp.02.2_mas_csel_environnement_linux_embarque_exercices.pdf" de M. Gachet.
J'ai fais ceci dans le but futur d'ajouter les modules du kernel requis pour docker/lxc grâce à Buildroot. Avant de bidouiller la configuration avec Buildroot, je vous être capable de reproduire un système neuf et sain.
J'ai simplement repris là où je m'étais arrêté le 25.02.2016 et j'ai flashé sur la carte SD les différents fichiers images.

_Note: je n'ai pas utilisé la VM fournie pour ces étapes._

J'ai ensuite booté sur la cible, j'arrive à me rendre dans u-boot (en appuyant sur un touche au boot) mais j'ai un kernel panic autrement. Impossible d'arriver sur un prompt.

Je crois deviner que la VM est indispensable car il semblerait qu'on boot depuis un kernel en réseau (**TOASK**: demander au prof si c'est bien le cas)


## 13.03.2016

Nouvelles tentatives de cross compiler Docker sur ARM. J'ai testé plusieurs choses mais d'une part je me souviens plus de tout ce que j'ai testé et il n'y a pas grand chose de pertinant à dire

Le prof a proposé de me montrer comment générer un système depuis zéro. On a pris rendez-vous le mercredi 16.03.2016

## 16.03.2016

Rendez-vous a Fribourg avec le prof pour installer le système ensemble. Après de multiples essais, le système n'a pas pu démarrer. Cependant, j'ai compris les principes généraux et je peux reproduire ce qu'il m'a montré.

Avec l'accord du prof, la suite de projet s'orientera sur la partie sécurité afin d'amener de la plus value à ce PA. Paralèlement à ça, je réessayerai de cross compiler mais ceci ne sera plus la priorité pour l'instant.


## 21.03.2016

Enfin ! Génération de la cible depuis les sources ok !

Note: formater la carte SD avec que des zéro au préalable

Voici le script qui permet de générer la SD correctement:

``` bash
#!/bin/bash

sudo dd if=/dev/zero of=/dev/sdc bs=4k count=32768
sudo parted /dev/sdc mklabel msdos
sudo parted /dev/sdc mkpart primary ext4 131072s 2228223s
sudo parted /dev/sdc mkpart primary ext4 2228224s 4325375s
sudo mkfs.ext4 /dev/sdc2 -L usrfs
#sudo mkfs.ext4 /dev/sdc1 -L rootfs
sync
sudo dd if=/tftpboot/xu3-bl1.bin of=/dev/sdc bs=512 seek=1
sudo dd if=/tftpboot/xu3-bl2.bin of=/dev/sdc bs=512 seek=31
sudo dd if=/tftpboot/xu3-tzsw.bin of=/dev/sdc bs=512 seek=2111
sudo dd if=/tftpboot/xu3-u-boot.bin of=/dev/sdc bs=512 seek=63
sudo dd if=/tftpboot/xu3-uImage of=/dev/sdc bs=512 seek=6304
sudo dd if=/tftpboot/exynos5422-odroidxu3.dtb of=/dev/sdc bs=512 seek=22688
sudo dd if=/tftpboot/xu3-rootfs.ext4 of=/dev/sdc bs=512 seek=131072
sync
```

Sources: sp.02.2_mas_csel_environnement_linux_embarque_exercices.pdf

Par curiosité et sachant que le système généré était plus récent, j'ai réevalué le système avec le script check-config.sh fourni par Docker comme expliqué le 09.03.2016.
Cette fois bash est installé avec la cible et donc on peut exécuter le script. Voici le résultat:

``` bash
/ # ./check-config.sh
info: reading kernel config from /proc/config.gz ...

Generally Necessary:
- cgroup hierarchy: nonexistent??
    (see https://github.com/tianon/cgroupfs-mount)
- CONFIG_NAMESPACES: enabled
- CONFIG_NET_NS: enabled
- CONFIG_PID_NS: enabled
- CONFIG_IPC_NS: enabled
- CONFIG_UTS_NS: enabled
- CONFIG_DEVPTS_MULTIPLE_INSTANCES: missing
- CONFIG_CGROUPS: enabled
- CONFIG_CGROUP_CPUACCT: enabled
- CONFIG_CGROUP_DEVICE: enabled
- CONFIG_CGROUP_FREEZER: enabled
- CONFIG_CGROUP_SCHED: missing
- CONFIG_CPUSETS: enabled
- CONFIG_MEMCG: enabled
- CONFIG_KEYS: enabled
- CONFIG_MACVLAN: missing
- CONFIG_VETH: missing
- CONFIG_BRIDGE: missing
- CONFIG_BRIDGE_NETFILTER: missing
- CONFIG_NF_NAT_IPV4: missing
- CONFIG_IP_NF_FILTER: missing
- CONFIG_IP_NF_TARGET_MASQUERADE: missing
- CONFIG_NETFILTER_XT_MATCH_ADDRTYPE: missing
- CONFIG_NETFILTER_XT_MATCH_CONNTRACK: missing
- CONFIG_NF_NAT: missing
- CONFIG_NF_NAT_NEEDED: missing
- CONFIG_POSIX_MQUEUE: enabled

Optional Features:
- CONFIG_USER_NS: missing
- CONFIG_SECCOMP: enabled
- CONFIG_CGROUP_PIDS: missing
- CONFIG_MEMCG_KMEM: enabled
- CONFIG_MEMCG_SWAP: missing
- CONFIG_MEMCG_SWAP_ENABLED: missing
- CONFIG_BLK_CGROUP: missing
- CONFIG_IOSCHED_CFQ: enabled
- CONFIG_BLK_DEV_THROTTLING: missing
- CONFIG_CGROUP_PERF: enabled
- CONFIG_CGROUP_HUGETLB: missing
- CONFIG_NET_CLS_CGROUP: missing
- CONFIG_CGROUP_NET_PRIO: missing
- CONFIG_CFS_BANDWIDTH: missing
- CONFIG_FAIR_GROUP_SCHED: missing
- CONFIG_RT_GROUP_SCHED: missing
- CONFIG_EXT3_FS: enabled
- CONFIG_EXT3_FS_XATTR: missing
- CONFIG_EXT3_FS_POSIX_ACL: enabled
- CONFIG_EXT3_FS_SECURITY: enabled
    (enable these ext3 configs if you are using ext3 as backing filesystem)
- CONFIG_EXT4_FS: enabled
- CONFIG_EXT4_FS_POSIX_ACL: enabled
- CONFIG_EXT4_FS_SECURITY: enabled
- Storage Drivers:
  - "aufs":
    - CONFIG_AUFS_FS: missing
  - "btrfs":
    - CONFIG_BTRFS_FS: enabled (as module)
  - "devicemapper":
    - CONFIG_BLK_DEV_DM: enabled
    - CONFIG_DM_THIN_PROVISIONING: missing
  - "overlay":
    - CONFIG_OVERLAY_FS: enabled (as module)
  - "zfs":
    - /dev/zfs: missing
    - zfs command: missing
    - zpool command: missing
```

On a ici la liste des modules manquants nécessaires à Docker.
Comme annoncé dans le planning, on reviendra sur la construction de Docker sur un système généré par nos mains.

## 23.03.2016

Sur le wiki suivant: https://github.com/umiddelb/armhf/wiki/Installing,-running,-using-docker-on-armhf-%28ARMv7%29-devices#updating-from-docker-version-101 on propose un Dockerfile qui va construire un binaire statiquement pour ARM linké en utilisant un container docker. L'inconvénient est qu'il faut _lancer ce container sur une machine ARM_ (donc pas de cross compilation possible). Je l'ai lancé sur mon odroid C1 (personnel) mais après quelques heures de compilation, cela a planté car il n'y avait plus de mémoire disponible. (*TODO* ressayer avec un swap sur le odroid)

J'ai ensuite vu que sur le repository, l'auteur avait mis a disposition un binaire deja compilé. J'ai donc décider de le télécharger pour le tester sur la cible (odroid XU3, fourni par l'école).

Le daemon a l'air d'être fourni avec le binaire (contrairement à ce que propose Docker officiellement). Quand on lance le daemon on obtient:

``` bash
# ./docker-1.9.1 daemon
INFO[0010] API listen on /var/run/docker.sock
WARN[0011] Udev sync is not supported. This will lead to unexpected behavior, data loss and errors. For more informat
[ 2064.038501] device-mapper: table: 254:0: thin-pool: unknown target type
[ 2064.043692] device-mapper: ioctl: error adding target to table
FATA[0011] Error starting daemon: error initializing graphdriver: Error running deviceCreate (CreatePool) dm_task_run
```

Pour résoudre la première erreur, il suffit de supprimer le dossier suivant et de relancer la commande précédante:

``` bash
rm -rf /var/lib/docker
```

Ensuite pour l'erreur `FATA[0011]`. Il semblerait (selon: https://github.com/docker/docker/issues/17399) que cela soit dû à un manque de place sur /.
En effet, après investigation, la partition root semble pleine.

Tentative d'étendre la partition root avec resize2fs --> impossible de démarrer sur la SD

--> Génération d'une nouvelle carte SD...

Nouvelle version du script pour générer la carte SD ! Voir le repository de projet --> https://github.com/krypty/docker_and_embedded_systems/blob/master/write_system_on_sd.sh
Je l'ai commit de manière à pouvoir la maintenir plus facilement.
Désormais la partition root peut réellement utiliser les 1GB à disposition.

Entre temps et sachant qu'on devait partir des sources de Docker pour compiler un binaire statiquement linké ARM, je me suis dit que plutôt qu'utiliser mon odroid personnel pour compiler ce binaire (et qui jusqu'à présent n'a pas pu se concrétiser) qu'il était plus judicieux d'utiliser QEMU + Docker sur mon ordinateur portable pour:
- profiter de meilleures performances pour compiler le binaire
- avoir un environnement de développement pour créer des containers ARM. Il ne reste ensuite plus qu'à copier le Dockerfile sur la cible pour obtenir le container développé
- parce que je trouve ceci intéressant et que cela aurait une place dans mon rapport

--> Laissons ceci de côté pour l'instant et tentons de faire fonctionner docker sur la cible !

Il reste toujours cette erreur `FATA[0011]` à corriger ! D'après ce lien (https://github.com/docker/docker/issues/6325) il manque un module dans le kernel. Ce module se nomme: CONFIG_DM_THIN_PROVISIONING. Je suis allé vérifier s'il était bien absent grâce au script check-config de Docker.

``` bash
# ./check-config.sh | grep -i CONFIG_DM_THIN_PROVISIONING
    - CONFIG_DM_THIN_PROVISIONING: missing
```
En effet, ce module est manquant. Il est temps de customizer un peu ce kernel !

En suivant le pdf "odroid_xu3.pdf", j'ai pu activer ce module:

``` bash
make clean
make odroidxu3_defconfig
make linux-menuconfig
```

On recherche directement le module par son nom en appuyant sur "/". Après l'avoir activer et sauver la configuraion, on peut vérifier si le module a bien été marqué comme activé dans le fichier .config

``` bash
vim output/build/linux-4.3.3/.config
```

Pour reflasher le kernel, il suffit de recopier uImage sur la SD
```bash
sudo dd if=/tftpboot/xu3-uImage of=/dev/sdc bs=512 seek=6304
```

Ça progresse, l'erreur est partie mais Docker ne trouve pas l'exécutable mkfs.ext4:

```bash
# ./docker-1.9.1 daemon
INFO[0000] API listen on /var/run/docker.sock
WARN[0000] Udev sync is not supported. This will lead to unexpected behavior, data loss and errors. For more information, see https://docs.docker.com/reference/commandline/daemon/#daemon-storage-driver-option
WARN[0000] Usage of loopback devices is strongly discouraged for production use. Please use `--storage-opt dm.thinpooldev` or use `man docker` to refer to dm.thinpooldev section.
WARN[0078] XFS is not supported in your system. Either the kernel doesnt support it or mkfs.xfs is not in your PATH. Defaulting to ext4 filesystem
ERRO[0078] [graphdriver] prior storage driver "devicemapper" failed: exec: "mkfs.ext4": executable file not found in $PATH
FATA[0078] Error starting daemon: error initializing graphdriver: exec: "mkfs.ext4": executable file not found in $PATH
```

J'ai ajouté le package E2FSPROGS de buildroot (`make menuconfig`) qui devrait fournir les exécutables mkfs.ext[234]

Je suppose qu'il faut que je regénère la sd dans son intégralité. Je verrais si j'ai le temps de le faire encore aujourd'hui mais c'est déjà tard...

J'ai aussi comparer (avec un diff) les modules manquants sur mon portable et sur la cible pour voir ceux qui étaient absolument nécessaire.

J'ai fait plusieurs commits sur la branche xu3 du dossier buildroot (pas mon repo Github mais celui de HEIA-FR) afin de pouvoir revenir en arrière et voir quels changements sur les fichiers .config (celui du kernel et celui de buildroot) ont été faits. *TODO* Mettre ces fichiers .config sur mon repo github.


## 24.03.2016

La compilation du binaire Docker sur mon odroid personnel plante environ 1h30 après l'avoir lancé. Manque de RAM pour compléter la compilation ? La compilation freeze complètement l'Odroid, il devient inutilisable durant la compilation, j'ai changé les flags de make (en passant à -j2 pour réduire la charge processeur) mais rien ne change.

Je suis revenu sur l'idée d'utiliser QEMU comme machine virtuelle arm afin de compiler le binaire. J'ai eu de la peine à trouver des fichiers pour mettre en place une VM. J'ai enfin trouvé des fichiers pour faire une Debian ARM mais sur cette distribution Docker n'est pas disponible dans les repositories officiels, donc j'ai du trouvé une autre distribution fournissant Docker.

Lien: http://www.n0nb.us/blog/2012/03/a-qemu-image-for-debian-armel/

J'ai ensuite tenté de booter sur une Archlinux ARM (qui fournit Docker dans ses repos) mais impossible de faire booter la machine jusqu'au login.

## 25.03.2016

Suite avec QEMU. J'ai repris la VM avec Debian et tenté d'y déposer le binaire déjà compilé mais impossible de démarrer Docker.

Lien: https://people.debian.org/~aurel32/qemu/armhf/

J'ai tenté une autre approche en émulant un système ARM avec un chroot mais là aussi sans succès...

Lien: https://github.com/RoEdAl/linux-raspberrypi-wsp/wiki/Building-ArchLinux-ARM-packages-ona-a-PC-using-QEMU-Chroot


## 28.03.2016

Lecture du livre "Using Docker".

Résumons ce que nous avons actuellement:
  * on possède un binaire ARM Docker qui inclu le daemon capable de lancer des containers
  * on possède un Dockerfile qui permet de compiler Docker ARM sur une machine ARM
  * cette compilation n'a pas aboutie à ce jour
  * on sait comment générer un système Linux "maison"
  * on sait comment ajouter/modifier la configuration du kernel pour ce système "maison"

Pour la suite, je pense continuer avec les choses suivantes:
  * modifier le système de la cible afin de pouvoir faire tourner Docker (du moins le binaire ARM téléchargé). On aura ainsi un système capable de faire tourner Docker. Il restera ensuite à savoir comment on peut cross-compiler ou compiler Docker pour la cible.
  * attaquer les problèmes de sécurité


## 04.04.2016

Suivi ce tuto pour faire tourner des images Docker ARM sur une machine x86. Lien: http://blog.hypriot.com/post/close-encounters-of-the-third-kind/
Ca fonctionne, j'arrive à faire tourner le serveur web.

But: concrétiser ce qui avait été tenté sur mon odroid perso.
* voir si plus rapide
* voir si se termine sans erreurs

Pour suivre ce tuto, j'ai du installer Xubuntu x86 (c'est un choix, mais c'était plus simple sur une machine basée sur Ubuntu) sur un pc portable qui traînait chez moi.

Partant de ce tuto, je me suis dit que je pourrais modifier le Dockerfile pour compiler en ARM sur une machine x86 (pas vraiment de la cross compilation mais de l'émulation). Après 2h d'agonie, la compilation a lamentablement plantée ! :sob:

Voici une partie des logs de la compilation:

``` bash
Step 16 : ENV PATH /go/bin:/usr/local/go/bin:$PATH
 ---> Running in acd1b787c9b3
 ---> e8700bed27d2
Removing intermediate container acd1b787c9b3
Step 17 : ENV GOPATH /go:/go/src/github.com/docker/docker/vendor
 ---> Running in a4f17cf2c7e9
 ---> dffc7f125e9a
Removing intermediate container a4f17cf2c7e9
Step 18 : RUN cd /usr/local/go/src && ./make.bash --no-clean 2>&1
 ---> Running in 2848e013f4f1
# Building C bootstrap tool.
cmd/dist

# Building compilers and Go bootstrap tool for host, linux/arm.
lib9
libbio
liblink
cmd/cc
cmd/gc
cmd/5l
cmd/5a
cmd/5c
cmd/5g
runtime
errors
sync/atomic
sync
io
unicode
unicode/utf8
unicode/utf16
bytes
math
strings
strconv
bufio
sort
container/heap
encoding/base64
syscall
time
os
reflect
fmt
encoding
encoding/json
flag
path/filepath
path
io/ioutil
log
regexp/syntax
regexp
go/token
go/scanner
go/ast
go/parser
os/exec
os/signal
net/url
text/template/parse
text/template
go/doc
go/build
cmd/go
fatal error: rt_sigaction failure

runtime stack:
runtime.throw(0x334955)
	/usr/local/go/src/runtime/panic.go:491 +0xa4
runtime.setsig(0x40, 0xa5430, 0x348f01)
	/usr/local/go/src/runtime/os_linux.c:302 +0xa8
runtime.initsig()
	/usr/local/go/src/runtime/signal_unix.c:39 +0x88
mstart()
	/usr/local/go/src/runtime/proc.c:856 +0x6c
runtime.mstart()
	/usr/local/go/src/runtime/proc.c:836 +0x4c

goroutine 1 [runnable]:
runtime.main()
	/usr/local/go/src/runtime/proc.go:16
runtime.goexit()
	/usr/local/go/src/runtime/asm_arm.s:1322 +0x4
INFO[3414] The command [/bin/sh -c cd /usr/local/go/src && ./make.bash --no-clean 2>&1] returned a non-zero code: 2
Makefile:75: recipe for target 'build' failed
make: ** [build] Error 1
```

L'erreur "princpale" est `fatal error: rt_sigaction failure`. Après quelques recherches, je suis tombé sur ces liens (https://bugs.launchpad.net/ubuntu/+source/golang/+bug/1501651 et https://groups.google.com/forum/#!topic/golang-nuts/MqKTX_XIOKE) qui indique qu'il s'agit d'une erreur connue de entre QEMU et Go à laquelle il n'y a pas de solution actuellement.


## 06.04.2016

Tentative de compiler Docker sans utiliser un container Docker (pour l'instant en x64). Pour cela, il faut suivre cette page du wiki de Docker https://github.com/docker/docker/blob/master/project/PACKAGERS.md.

Ensuite, on effectue les commandes suivantes:

``` bash
git clone https://github.com/docker/docker docker_tmp
export AUTO_GOPATH=1
cd docker_tmp
git checkout v1.10.3 -b gary

# parmis les pré-requis, il manquait btrfs-progs
yaourt btrfs-progs

# on ignore devicemapper, car il y avait des erreurs.
export DOCKER_BUILDTAGS='exclude_graphdriver_devicemapper'
./hack/make.sh binary
# le binaire se trouve dans ./bundles/1.10.3/binary
```

La compilation produit un binaire Docker x64. Quand on exécute le daemon, il y a des warning mais cela n'empeche pas de lancer des containers (en x64 toujours !).



J'ai décider de laisser de côté la compilation de Docker de partir d'une distribution qui l'intègre. Cette distribution se nomme Archlinux ARM.

J'ai commencé par flasher la carte SD avec le système en suivant le site officiel: https://archlinuxarm.org/platforms/armv7/samsung/odroid-xu3

Mise à jour et installation de Docker:

``` bash
pacman -Syyu
reboot
pacman -S docker
systemctl enable docker
systemctl start docker
docker version
```

Sortie:
``` bash
Client:
 Version:      1.10.3
 API version:  1.22
 Go version:   go1.6
 Git commit:   20f81dd
 Built:        Sat Mar 12 12:49:56 2016
 OS/Arch:      linux/arm

Server:
 Version:      1.10.3
 API version:  1.22
 Go version:   go1.6
 Git commit:   20f81dd
 Built:        Sat Mar 12 12:49:56 2016
 OS/Arch:      linux/arm
```

On peut tester de lancer un container (basé sur ARM!):

```bash
docker run -it ioft/armhf-ubuntu /bin/bash
```

Comme preuve que c'est bien ubuntu qui est lancé (et pas Archlinux qui est l'hôte), on peut lancer `apt-get update` qui est une commande disponible sur Ubuntu mais absente sur Arch.

```bash
root@c8152e29e378: /root@c8152e29e378:/# apt-get update
Hit http://ports.ubuntu.com wily InRelease
Hit http://ports.ubuntu.com wily-updates InRelease
Hit http://ports.ubuntu.com wily-security InRelease
Get:1 http://ports.ubuntu.com wily/main Sources [1411 kB]
Get:2 http://ports.ubuntu.com wily/restricted Sources [7171 B]
Get:3 http://ports.ubuntu.com wily/universe armhf Packages [8507 kB]
Get:4 http://ports.ubuntu.com wily-updates/main Sources [92.9 kB]
Get:5 http://ports.ubuntu.com wily-updates/restricted Sources [3560 B]
Get:6 http://ports.ubuntu.com wily-updates/universe Sources [24.9 kB]
Get:7 http://ports.ubuntu.com wily-updates/main armhf Packages [245 kB]
Get:8 http://ports.ubuntu.com wily-updates/restricted armhf Packages [12.5 kB]
Get:9 http://ports.ubuntu.com wily-updates/universe armhf Packages [116 kB]
Get:10 http://ports.ubuntu.com wily-security/main Sources [53.4 kB]
Get:11 http://ports.ubuntu.com wily-security/restricted Sources [2681 B]
Get:12 http://ports.ubuntu.com wily-security/universe Sources [11.7 kB]
Get:13 http://ports.ubuntu.com wily-security/main armhf Packages [169 kB]
Get:14 http://ports.ubuntu.com wily-security/restricted armhf Packages [12.5 kB]
Get:15 http://ports.ubuntu.com wily-security/universe armhf Packages [66.2 kB]
Get:16 http://ports.ubuntu.com wily/universe Sources [8976 kB]
Get:17 http://ports.ubuntu.com wily/main armhf Packages [1793 kB]
Get:18 http://ports.ubuntu.com wily/restricted armhf Packages [12.4 kB]
Fetched 18.7 MB in 12s (1438 kB/s)
Reading package lists... Done
```

## 06.04.2016

Séance avec le prof, arrêt de la compilation de Docker et passage sur la partie sécurité. Décision commune de rédiger un document de mi-projet énumérant les pistes à suivre pour continuer la partie compilation.

Début de rédaction de ce document.

## 07.04.2016

Suite de rédaction de ce rapport

## 13.04.2016

Suite de rédaction de ce rapport

## 14.04.2016

Suite de rédaction de ce rapport

## 15.04.2016

Suite et fin de rédaction de ce rapport

## 18.04.2016

Modification des mots de passes pour root et alarm
Ajout de sudo pour l'user alarm.

Docker mettent à disposition un benchmark de securité permettant de tester un ensemble de bonnes pratiques quant à la mise en production de containers Docker. https://github.com/docker/docker-bench-security

Pour pouvoir exécuter ce benchmark, il faut modifier le Dockerfile afin que l'image de base soit une image ARM.
Ici, sont répertoriées les images ARMv7: https://hub.docker.com/u/armhf/

``` bash
git clone https://github.com/docker/docker-bench-security.git
cd docker-bench-security
vim Dockerfile
```

Modifier la ligne 3 `FROM alpine:3.2` par `FROM armhf/alpine:3.2`.

Lancement du benchmark:

``` bash
docker build -t docker-bench-security .
sh docker-bench-security.sh
```

Output actuel:

``` bash
# ------------------------------------------------------------------------------
# Docker Bench for Security v1.0.0
#
# Docker, Inc. (c) 2015
#
# Checks for dozens of common best-practices around deploying Docker containers in production.
# Inspired by the CIS Docker 1.6 Benchmark:
# https://benchmarks.cisecurity.org/tools2/docker/CIS_Docker_1.6_Benchmark_v1.0.0.pdf
# ------------------------------------------------------------------------------

Initializing Mon Apr 18 15:15:30 UTC 2016


[INFO] 1 - Host Configuration
[WARN] 1.1  - Create a separate partition for containers
[PASS] 1.2  - Use an updated Linux Kernel
[PASS] 1.4  - Remove all non-essential services from the host - Network
[WARN] 1.5  - Keep Docker up to date
[WARN]       * Using 1.10.3, when 1.11.0 is current as of 2016-04-13
[INFO]       * Your operating system vendor may provide support and security maintenance for docker
[INFO] 1.6  - Only allow trusted users to control Docker daemon
[INFO]      * docker:x:996:
[WARN] 1.7  - Failed to inspect: auditctl command not found.
[WARN] 1.8  - Failed to inspect: auditctl command not found.
[WARN] 1.9  - Failed to inspect: auditctl command not found.
[WARN] 1.10 - Failed to inspect: auditctl command not found.
[WARN] 1.11 - Failed to inspect: auditctl command not found.
[INFO] 1.12 - Audit Docker files and directories - /etc/default/docker
[INFO]      * File not found
[INFO] 1.13 - Audit Docker files and directories - /etc/docker/daemon.json
[INFO]      * File not found
[INFO] 1.14 - Audit Docker files and directories - /usr/bin/docker-containerd
[INFO]      * File not found
[INFO] 1.15 - Audit Docker files and directories - /usr/bin/docker-runc
[INFO]      * File not found


[INFO] 2 - Docker Daemon Configuration
[WARN] 2.1  - Restrict network traffic between containers
[PASS] 2.2  - Set the logging level
[PASS] 2.3  - Allow Docker to make changes to iptables
[PASS] 2.4  - Do not use insecure registries
[WARN] 2.5  - Do not use the aufs storage driver
[INFO] 2.6  - Configure TLS authentication for Docker daemon
[INFO]      * Docker daemon not listening on TCP
[INFO] 2.7 - Set default ulimit as appropriate
[INFO]      * Default ulimit doesn't appear to be set
[WARN] 2.8  - Enable user namespace support
[PASS] 2.9  - Confirm default cgroup usage
[PASS] 2.10 - Do not change base device size until needed
[WARN] 2.11 - Use authorization plugin
[WARN] 2.12 - Configure centralized and remote logging
[WARN] 2.13 - Disable operations on legacy registry (v1)


[INFO] 3 - Docker Daemon Configuration Files
[PASS] 3.1  - Verify that docker.service file ownership is set to root:root
[PASS] 3.2  - Verify that docker.service file permissions are set to 644
[PASS] 3.3  - Verify that docker.socket file ownership is set to root:root
[PASS] 3.4  - Verify that docker.socket file permissions are set to 644
[PASS] 3.5  - Verify that /etc/docker directory ownership is set to root:root
[PASS] 3.6  - Verify that /etc/docker directory permissions are set to 755
[INFO] 3.7  - Verify that registry certificate file ownership is set to root:root
[INFO]      * Directory not found
[INFO] 3.8  - Verify that registry certificate file permissions are set to 444
[INFO]      * Directory not found
[INFO] 3.9  - Verify that TLS CA certificate file ownership is set to root:root
[INFO]      * No TLS CA certificate found
[INFO] 3.10 - Verify that TLS CA certificate file permissions are set to 444
[INFO]      * No TLS CA certificate found
[INFO] 3.11 - Verify that Docker server certificate file ownership is set to root:root
[INFO]      * No TLS Server certificate found
[INFO] 3.12 - Verify that Docker server certificate file permissions are set to 444
[INFO]      * No TLS Server certificate found
[INFO] 3.13 - Verify that Docker server key file ownership is set to root:root
[INFO]      * No TLS Key found
[INFO] 3.14 - Verify that Docker server key file permissions are set to 400
[INFO]      * No TLS Key found
[PASS] 3.15 - Verify that Docker socket file ownership is set to root:docker
[PASS] 3.16 - Verify that Docker socket file permissions are set to 660
[INFO] 3.17 - Verify that daemon.json file ownership is set to root:root
[INFO]      * File not found
[INFO] 3.18 - Verify that daemon.json file permissions are set to 644
[INFO]      * File not found
[INFO] 3.19 - Verify that /etc/default/docker file ownership is set to root:root
[INFO]      * File not found
[INFO] 3.20 - Verify that /etc/default/docker file permissions are set to 644
[INFO]      * File not found


[INFO] 4 - Container Images and Build Files
[INFO] 4.1  - Create a user for the container
[INFO]      * No containers running
[WARN] 4.5  - Enable Content trust for Docker


[INFO] 5  - Container Runtime
[INFO]      * No containers running, skipping Section 5


[INFO] 6  - Docker Security Operations
[INFO] 6.4 - Avoid image sprawl
[INFO]      * There are currently: 2 images
[INFO] 6.5 - Avoid container sprawl
[INFO]      * There are currently a total of 4 containers, with 0 of them currently running
```

Attention:

_Also note that the default image and Dockerfile uses FROM: alpine which doesn't contain auditctl, this will generate errors in section 1.8 to 1.18. Distribution specific Dockerfiles that fixes this issue are available in the distros directory._

On peut également se baser sur une image Debian fournies dans le dossier distros. Là aussi, il faut modifier le Dockerfile pour utiliser une image de base ARM.

```bash
mv Dockerfile Dockerfile_old
mv distros/Dockerfile.debian Dockerfile

docker build -t docker-bench-security .
sh docker-bench-security.sh
```
Note: Cela prend beaucoup plus de temps que la version basée sur alpine.

Au final, utiliser la version debian ne change pas grand chose, auditctl étant là aussi absent.

J'ai aussi trouvé ceci pour sécuriser le kernel, mais je ne sais pas encore si c'est dans le scope de ce projet: https://grsecurity.net/download.php#test

## 20.04.2016

Lecture du document Docker Security (en partie), afin de voir ce qu'il serait intéressant de mettre en place.

Relecture du rapport de semestre et de Bachelor de l'élève précédent, car maintenant j'ai un peu plus de recul:

Améliorations possibles que je pourrais apporter (seulement ce qui est en lien avec la sécurité):

* image minimale basée sur Busybox (appelé 'Linux léger' dans le rapport) remplacée par Alpine Linux (existe en version ARM et Intel)
  * sensiblement la même taille
  * intègre un gestionnaire de paquets
  * est mise à jour par la communauté
  * spécification de la version à utiliser
  * plus simple à mettre en place
  * est la manière recommandée de procéder: http://www.lemondeinformatique.fr/actualites/lire-docker-la-bascule-d-ubuntu-vers-alpine-linux-heurte-des-utilisateurs-63874.html et https://news.ycombinator.com/item?id=11000827

* être un peu plus précis sur l'isolation et partage de périphériques entre la machine hôte et le container. Voir: https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities

* "Mise à jour" d'un container Docker depuis le système de fichier hôte (en manipulant les fichiers /var/lib/docker/aufs/...)  n'est pas une bonne idée, à mon avis car:
  * j'ai pas _l'impression_ que ce dossier (/var/lib/docker...) soit fait pour cela
  * Un container devrait être immuable selon Docker (http://fr.slideshare.net/jpetazzo/immutable-infrastructure-with-docker-and-containers-gluecon-2015). C'est à dire qu'un container s'éxecute et c'est tout ! Pour les mises à jour ou toutes autres modifications de la configuration ou du système de fichier, on recrée un container (avec une config modifiée). Comme le dit l'auteur des slides: "Never upgrade a server again. Never update your code. Instead, create new servers, and throw away the old ones!"
  * En mettant à jour (à chaud ou directement depuis le filesystem hôte), on perd cette notion d'immutabilité. En utilisant des containers immuables, on peut les versionner et donc revenir en arrière sans soucis.
  * Un container ne devrait jamais contenir des données métiers (ou de configuration, voire même toutes données que l'on souhaiterait garder, exemples les logs) mais devrait les partager sur via un dossier partagé au moment de l'exécution du container (commande -v pour les dossiers ou VOLUME dans un Dockerfile)
  * Suite du point précédent: De cette manière, les containers deviennent immuables et jetables facillitant ainsi mises à jour, sauvegardes et versionning

* _Personnellement_, je pense que produire une application Docker est plus intéressante à partir d'un Dockerfile qu'à partir d'une suite de `docker commit` Voir: https://getcarina.com/docs/best-practices/docker-best-practices-dockerfile/
* Suite du point précédent: On veut pouvoir revenir en arrière à tout moment. C'est le pricipe du rollback évoqué dans le rapport. Au chapitre 7.3 de ce dernier, l'élève effectue des rollbacks grâce aux commandes `docker history` et `docker history`. Je pense que c'est une mauvaise idée et qu'il serait plus simple et pratique de rester dans l'esprit du container jetable. En effet, si on build une image à partir d'un Dockerfile et qu'on versionne ce Dockerfile (et les fichiers qui l'accompagnent) avec git par exemple, c'est beaucoup plus pratique à partager (size(Dockerfile + fichiers de l'app) < size(container)) et on sait exactement ce que contient à l'instant t (ou au tag t) le container rien qu'en lisant le Dockerfile qu'il l'a produit.

## 25.04.2016

Suite du projet concernant la partie sécurité. L'idée est de travailler par couche, de les explorer et d'implémenter quelques techniques ou procédures visant à sécuriser Docker et ses containers.

Les couches choisies sont les suivantes:

* Compilation de Docker
* Installation de Docker sur la cible
* OS hôte
* Images
* Containers

Les deux premiers points ne seront pas traités car je n'ai pas réussi à porter Docker sur la cible.

Pour chaque couche, j'aimerais lister un ensemble de bonnes pratiques ou de configuration qui permettent de rendre l'exécution de containers Docker plus sécurisée. Parmi cette liste, j'explorerai quelques points plus en profondeur.

Aujourd'hui, je m'attaque donc à la couche "OS Hôte".

Voici une liste des choses qu'il peut être intéressant de réaliser pour cette couche.

* Création d'un utilisateur Docker sur le système hôte qui gérera les containers. Restriction de ces droits pour une utilisation de Docker.
* Partition séparée et chiffrement de celle-ci pour le stockage des données liées à Docker
* Modifications du kernel pour rendre l'utilisation de Docker plus sûre
* Revue du benchmark de sécurité proposé par Docker.

Je commence par le benchmark de sécurité de Docker.

Voici la sortie actuelle (donc sans modification du système):

``` bash
# ------------------------------------------------------------------------------
# Docker Bench for Security v1.0.0
#
# Docker, Inc. (c) 2015
#
# Checks for dozens of common best-practices around deploying Docker containers in production.
# Inspired by the CIS Docker 1.6 Benchmark:
# https://benchmarks.cisecurity.org/tools2/docker/CIS_Docker_1.6_Benchmark_v1.0.0.pdf
# ------------------------------------------------------------------------------

Initializing Mon Apr 25 14:45:35 UTC 2016


[INFO] 1 - Host Configuration
[WARN] 1.1  - Create a separate partition for containers
[PASS] 1.2  - Use an updated Linux Kernel
[PASS] 1.4  - Remove all non-essential services from the host - Network
[WARN] 1.5  - Keep Docker up to date
[WARN]       * Using 1.10.3, when 1.11.0 is current as of 2016-04-13
[INFO]       * Your operating system vendor may provide support and security maintenance for docker
[INFO] 1.6  - Only allow trusted users to control Docker daemon
[INFO]      * docker:x:996:alarm
[WARN] 1.7  - Failed to inspect: auditctl command not found.
[WARN] 1.8  - Failed to inspect: auditctl command not found.
[WARN] 1.9  - Failed to inspect: auditctl command not found.
[WARN] 1.10 - Failed to inspect: auditctl command not found.
[WARN] 1.11 - Failed to inspect: auditctl command not found.
[INFO] 1.12 - Audit Docker files and directories - /etc/default/docker
[INFO]      * File not found
[INFO] 1.13 - Audit Docker files and directories - /etc/docker/daemon.json
[INFO]      * File not found
[INFO] 1.14 - Audit Docker files and directories - /usr/bin/docker-containerd
[INFO]      * File not found
[INFO] 1.15 - Audit Docker files and directories - /usr/bin/docker-runc
[INFO]      * File not found


[INFO] 2 - Docker Daemon Configuration
[WARN] 2.1  - Restrict network traffic between containers
[PASS] 2.2  - Set the logging level
[PASS] 2.3  - Allow Docker to make changes to iptables
[PASS] 2.4  - Do not use insecure registries
[WARN] 2.5  - Do not use the aufs storage driver
[INFO] 2.6  - Configure TLS authentication for Docker daemon
[INFO]      * Docker daemon not listening on TCP
[INFO] 2.7 - Set default ulimit as appropriate
[INFO]      * Default ulimit doesnt appear to be set
[WARN] 2.8  - Enable user namespace support
[PASS] 2.9  - Confirm default cgroup usage
[PASS] 2.10 - Do not change base device size until needed
[WARN] 2.11 - Use authorization plugin
[WARN] 2.12 - Configure centralized and remote logging
[WARN] 2.13 - Disable operations on legacy registry (v1)


[INFO] 3 - Docker Daemon Configuration Files
[PASS] 3.1  - Verify that docker.service file ownership is set to root:root
[PASS] 3.2  - Verify that docker.service file permissions are set to 644
[PASS] 3.3  - Verify that docker.socket file ownership is set to root:root
[PASS] 3.4  - Verify that docker.socket file permissions are set to 644
[PASS] 3.5  - Verify that /etc/docker directory ownership is set to root:root
[PASS] 3.6  - Verify that /etc/docker directory permissions are set to 755
[INFO] 3.7  - Verify that registry certificate file ownership is set to root:root
[INFO]      * Directory not found
[INFO] 3.8  - Verify that registry certificate file permissions are set to 444
[INFO]      * Directory not found
[INFO] 3.9  - Verify that TLS CA certificate file ownership is set to root:root
[INFO]      * No TLS CA certificate found
[INFO] 3.10 - Verify that TLS CA certificate file permissions are set to 444
[INFO]      * No TLS CA certificate found
[INFO] 3.11 - Verify that Docker server certificate file ownership is set to root:root
[INFO]      * No TLS Server certificate found
[INFO] 3.12 - Verify that Docker server certificate file permissions are set to 444
[INFO]      * No TLS Server certificate found
[INFO] 3.13 - Verify that Docker server key file ownership is set to root:root
[INFO]      * No TLS Key found
[INFO] 3.14 - Verify that Docker server key file permissions are set to 400
[INFO]      * No TLS Key found
[PASS] 3.15 - Verify that Docker socket file ownership is set to root:docker
[PASS] 3.16 - Verify that Docker socket file permissions are set to 660
[INFO] 3.17 - Verify that daemon.json file ownership is set to root:root
[INFO]      * File not found
[INFO] 3.18 - Verify that daemon.json file permissions are set to 644
[INFO]      * File not found
[INFO] 3.19 - Verify that /etc/default/docker file ownership is set to root:root
[INFO]      * File not found
[INFO] 3.20 - Verify that /etc/default/docker file permissions are set to 644
[INFO]      * File not found


[INFO] 4 - Container Images and Build Files
[INFO] 4.1  - Create a user for the container
[INFO]      * No containers running
[WARN] 4.5  - Enable Content trust for Docker


[INFO] 5  - Container Runtime
[INFO]      * No containers running, skipping Section 5


[INFO] 6  - Docker Security Operations
[INFO] 6.4 - Avoid image sprawl
[INFO]      * There are currently: 4 images
[INFO] 6.5 - Avoid container sprawl
[INFO]      * There are currently a total of 4 containers, with 0 of them currently running
```

Passage en revue de cette sortie:

Les détails des points testés se trouvent dans ce document: https://benchmarks.cisecurity.org/tools2/docker/CIS_Docker_1.11.0_Benchmark_v1.0.0.pdf

### [WARN] 1.1  - Create a separate partition for containers

Création d'une partition séparée pour les containers. Ceci sera effectué plus tard dans le projet.

### [WARN] 1.5  - Keep Docker up to date

On est dépendant du package Docker fournie avec la distribution qu'on utilise (ici Archlinux ARM). Action à effectuer: aucune

### Points 1.7 à 1.11: Failed to inspect: auditctl command not found.

Nécessite le paquet `audit` et *un kernel compatible*. On ne s'occupe donc pas de ces points ici. On y reviendra peut être quand on modifiera le kernel par la suite.

Plus d'info ici: https://wiki.archlinux.org/index.php/Audit_framework


### [WARN] 2.1  - Restrict network traffic between containers

Par défaut, le traffic réseau est autorisé entre containers du même hôte. On devrait désactiver ce comportement par défaut et explicitement autoriser une communication entre containers grâce au "linking".

Pour remédier à ceci, il faut lancer le *daemon* Docker avec cette option: `docker daemon --icc=false`

A faire sur la cible:

``` bash
sudo vim /usr/lib/systemd/system/docker.service
```

Ajouter l'option `icc=false` à l'instruction `ExecStart`. Le résultat devrait ressembler à ceci:

```bash
ExecStart=/usr/bin/docker daemon -H fd:// --icc=false
```

Redémarrage du *daemon*:

```bash
sudo systemctl daemon-reload # recharge la configuration des services
sudo systemctl restart docker # relance le service docker
```

TODO report: parler un brièvement de la gestion du réseau avec Docker ou ajouter un lien l'expliquant. Lien: https://docs.docker.com/engine/userguide/networking/

Résultat du benchmark après cette modification: *[PASS] 2.1  - Restrict network traffic between containers*

### [WARN] 2.5  - Do not use the aufs storage driver

Lecture des articles suivants pour comprendre comment cela fonctionne:
* https://docs.docker.com/engine/userguide/storagedriver/imagesandcontainers/
* https://docs.docker.com/engine/userguide/storagedriver/selectadriver/
* 27.06.2016: https://jpetazzo.github.io/assets/2015-03-03-not-so-deep-dive-into-docker-storage-drivers.html#37

Pour stocker les images et les différentes couches qui les composent, Docker utilise un driver de stockage. Un driver de stockage (driver storage) est l'implémentation d'une abstraction de services liés à la gestion des couches des images et de la couche inscriptible (writable) des containers. L'utilisation d'un driver ou d'un autre est transparent pour l'utilisateur. Cependant, une certaine implémentation,Aufs, est considérées peu stable et peut causer des crashes au niveau du kernel(source: https://benchmarks.cisecurity.org/tools2/docker/CIS_Docker_1.11.0_Benchmark_v1.0.0.pdf, page 45). et est donc à remplacer par un autre driver de stockage comme devicemapper par exemple.

Inconvénient: aufs est le seul driver de stockage qui permet aux containers de partager "executable and shared library memory" (todo: à traduire). Cela peut être utile si la cible fait tourner des milliers de containers utilisant les mêmes programmes ou librairies. (source: le même PDF).

Je pense que dans le cadre d'une carte embarquée, on ne va pas faire tourner des milliers de containers en même temps et par conséquent changer de driver storage n'est pas un problème.

Par défaut Docker utilise `devicemapper` mais suivant la distribution ou la plateforme utilisée, un autre storage driver est utilisé. Dans le cas présent, aufs est malheuresement utilisé.

Vérification que `device-mapper` est présent sur le système:

``` bash
[alarm@alarm docker-bench-security]$ sudo pacman -Qi device-mapper
Name            : device-mapper
Version         : 2.02.149-1
Description     : Device mapper userspace library and tools
Architecture    : armv7h
URL             : http://sourceware.org/dm/
Licenses        : GPL2  LGPL2.1
Groups          : base
Provides        : None
Depends On      : glibc  systemd
Optional Deps   : None
Required By     : cryptsetup  docker  lvm2
Optional For    : None
Conflicts With  : None
Replaces        : None
Installed Size  : 871.00 KiB
Packager        : Arch Linux ARM Build System <builder+xu2@archlinuxarm.org>
Build Date      : Sun Apr 17 12:52:54 2016
Install Date    : Mon Apr 18 14:12:44 2016
Install Reason  : Explicitly installed
Install Script  : No
Validated By    : SHA-256 Sum
```

Comme avant, on change les paramètres de lancement du daemon Docker:

``` bash
sudo vim /usr/lib/systemd/system/docker.service
```

Ajouter l'option `--storage-driver=devicemapper` à l'instruction `ExecStart`. Le résultat devrait ressembler à ceci:

```bash
ExecStart=/usr/bin/docker daemon -H fd:// --icc=false --storage-driver=devicemapper
```

```bash
sudo systemctl daemon-reload # recharge la configuration des services
sudo systemctl restart docker # relance le service docker
```

## 27.04.2016

Suite du security benchmark.

### [WARN] 2.8  - Enable user namespace support

Définissions avant tout ce que sont les namespaces et leur lien avec Docker

sources:
* https://www.toptal.com/linux/separation-anxiety-isolating-your-system-with-linux-namespaces
* www.jrslv.com/docker-1-10/
* http://crosbymichael.com/creating-containers-part-1.html
* https://blog.yadutaf.fr/2013/12/22/introduction-to-linux-namespaces-part-1-uts/
* https://blog.yadutaf.fr/2016/04/14/docker-for-your-users-introducing-user-namespace/
* http://linuxfr.org/users/w3blogfr/journaux/docker-1-10-et-les-user-namespace

Les namespaces permettent d'isoler certaines fonctionnalités d'un système d'exploitation utilisant Linux. Comme chroot permet aux processus de voir comme racine un dossier isolé du système et non pas la "vraie" racine, les namespaces isolent certains aspects du système comme les processus, les interfaces réseaux, les points de montage, etc.

Jusqu'à très récemment (docker < 1.10.0), Docker supportait les namespaces suivants:

* PID namespace, chaque conteneur a ses propres id de processus
* UTS namespace, pour avoir son propre hostname
* IPC namespace, qui permet d'isoler les Communications Inter-Processus
* Network namespace, chaque conteneur peux avoir sa propre interface réseau, son ip, ses règles de filtrage

source: http://linuxfr.org/users/w3blogfr/journaux/docker-1-10-et-les-user-namespace

Il y a peu de temps, Docker ajouté le support d'un nouveau namespace: user namespace. Celui-ci permet à un processus d'avoir les droits root au sein d'un namespace mais pas en dehors. Avant, Docker lançait les containers en root ce qui pouvait poser problème de sécurité si un processus dans le container venait à en sortir; il se retrouverait root sur le système hôte. Avec la prise en charge de ce namespace, un container Docker a l'impression d'être root alors qu'il n'est, en réalité, qu'un utilisateur normal sur le système hôte.

todo: ajouter la manipulation pour activer cette fonctionnalité
