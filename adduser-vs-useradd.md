# adduser vs useradd


**adduser** i **useradd** serveixen aproximadament pel mateix: Creació (i potser una mica d'edició) d'usuaris. Però mentre que el useradd es el bianri nadiu del sistema i només permet el que le seu nom indica (creació del usuari i algunes, poques funciopnalitats extres) el adduser permet bastant més, creació de directoris d'usuari, critèris de password, definir shell scripts... De fet, internament el adduser és un perl que utilitza, entre altres, el binari useradd.

## Quin escollir en cada cas?

**useradd** és el linux-natiu per tant disponible en qualsevol distro i de funcionament homogèn i entre plataformes. PEr tant si el que es necessita és un creador d'usuaris fàcil i sense haver-se de complicar-se en diferents entorns és la opciò a escollir

**adduser**, per contra, està pensat per ser més lògic i fàcil d'entendre a més ofereix algunes opcions força interessants --disabled-password --disabled-login --encrypt-home... Que permet fer feines que en cas de necessitar-se necessitarien de diverses instruccions (no totes evidents) per fer-se. A canvi el adduser és dependent de distribució i per tant no a tot arreu estarà instal·lat o funcionarà igual.

_Resumint, si només es vol una creació d'usuari o un sistema multidistribució useradd, si cal alguna cosa extra adduser_

## adduser (ubuntu 20.4)

Segons el que es pot veure a [man de adduser](http://manpages.ubuntu.com/manpages/focal/man8/adduser.8.html) 

### Sintaxi

`       adduser  [options]  [--home DIR] [--shell SHELL] [--no-create-home] [--uid ID] [--firstuid`
       `ID] [--lastuid ID] [--ingroup GROUP | --gid ID]  [--disabled-password]  [--disabled-login]`
       `[--gecos GECOS] [--add_extra_groups] [--encrypt-home] user`

`       adduser  --system  [options]  [--home  DIR]  [--shell SHELL] [--no-create-home] [--uid ID]`
       `[--group | --ingroup GROUP | --gid ID] [--disabled-password]  [--disabled-login]  [--gecos`
       `GECOS] user`

