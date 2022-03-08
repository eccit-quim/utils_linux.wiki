# adduser vs useradd


**adduser** i **useradd** serveixen aproximadament pel mateix: Creació (i potser una mica d'edició) d'usuaris. Però mentre que el useradd es el bianri nadiu del sistema i només permet el que le seu nom indica (creació del usuari i algunes, poques funciopnalitats extres) el adduser permet bastant més, creació de directoris d'usuari, critèris de password, definir shell scripts... De fet, internament el adduser és un perl que utilitza, entre altres, el binari useradd.

## Quin escollir en cada cas?

**useradd** és el linux-natiu per tant disponible en qualsevol distro i de funcionament homogèn i entre plataformes. Per tant si el que es necessita és un creador d'usuaris fàcil i sense haver-se de complicar-se en diferents entorns és la opciò a escollir

**adduser**, per contra, està pensat per ser més lògic i fàcil d'entendre a més ofereix algunes opcions força interessants --disabled-password --disabled-login --encrypt-home... Que permet fer de forma més fàcil una creació d'usuari sense haver d'informar-ho tot d'opcions (no totes evidents). A canvi el adduser és dependent de distribució i per tant no a tot arreu estarà instal·lat o funcionarà igual.

_Resumint, preferiblement **useradd** així s'assegura més la compatibilitat però el **adduser** és més senzill i per tant una opció per tasques d'administració ben senzilletes i interactives_

## adduser (ubuntu 20.4)

Segons el que es pot veure a [adduser man Ubuntu 20.4](http://manpages.ubuntu.com/manpages/focal/man8/adduser.8.html) 

`       adduser  [options] [--system] [--home DIR] [--shell SHELL] [--no-create-home] [--uid ID] [--firstuid ID] [--lastuid ID] [--ingroup GROUP | --gid ID]  [--disabled-password]  [--disabled-login] [--gecos GECOS] [--add_extra_groups] [--encrypt-home] user`

`       adduser [options] user group`

`   COMMON OPTIONS`
`       [--quiet] [--debug] [--force-badname] [--help|-h] [--version] [--conf FILE]`


Vaja, ras i curt, per crear un usuari la comanda "normal" seria:

Comanda habitual genèrica:

`    adduser nomusuari` (demana el password de forma interactiva)

Això ja crea el directori, li assigna el bash corresponent.

Però també té les opcions següents que permeten fer alguna cosa més:

* `--disabled-password` Que permet que l'usuari no tingui accés via password (molt usat per crear usuaris que per accedir exclusivament via SSH-RSA)

* `--disabled-login` Pel típic usuari sense possiblititat de login daemons i demès que es controlen des de root/sudoer

* `--force-badname` Quan tenim un usuari amb un nom amb caràcters no acceptats i necessitem forçar-lo (poc habitual)

**Comandes típiques:**

`    adduser nomusuari` Demana el password i crea el directori i li assigna una shell

## useradd (ubuntu 20.4)

Tres quarts del mateix: Permet crear un usuari però és una mica més llarg d'explicar així que remeto a la sintaxi: [useradd man (ubuntu 20.4)](http://manpages.ubuntu.com/manpages/focal/en/man8/useradd.8.html)

La diferència bàsica és que no entèn que s'hagi de crear directori d'usuari per defecte així que cal especificar-ho amb la opció -m, la -d per especificar el directori i la -s per la shell d'inici.

Així, la creació clàssica es complica lleugerament: 
 
`useradd -m -d /home/username -s /bin/bash -p username`

## Resum

Algunes equivalències entre crides als dos:

Creació usuari molt senzill:

* `useradd -m [-s /bin/bash] -p PASSWORD username` (no dessitjable ja que el password surt a la llista de processos)

* `useradd -m [-s /bin/bash] username && passwd username` (creació i posterior creació de password interactiva)

* `adduser username` (interactiu)

Creació usuari no password (per usar claus RSA)

* `useradd -m [-s /bin/bash] username` 

* `adduser username --disabled-password ` 

Creació usuari no login (només s'hi entra per su)

* `useradd [-s /usr/sbin/nologin o /sbin/nologin] username` 

* `adduser --disabled-login username` 


