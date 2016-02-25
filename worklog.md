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
