# C01 · Ejercicios

## Ejercicio 1 (guiado): arquitectura y versión del kernel
**Consigna:** mostrar la arquitectura de hardware y la versión del kernel en un formato fácil de leer.

**Comandos usados:**

~~~bash
uname -m -r
uname -a
~~~

![uname con cada opción](../../evidencias/C01/01-uname.png)
![uname con todas las opciones](../../evidencias/C01/02-uname-a.png)


**Resultado:** cada campo de `uname -a` corresponde a una opción: Linux (`-s`), nombre del host (`-n`), versión del kernel (`-r`), texto de compilación `#1 SMP...` (`-v`), x86_64 (`-m`) y GNU/Linux (`-o`). 

**Qué aprendí:** usé `uname -rv` creyendo que mostraba la arquitectura; `-v` es el texto de compilación y la arquitectura es `-m`. `-i` muestra la plataforma de hardware, no la arquitectura.

## Ejercicio 2 (guiado): buscar ayuda con man y apropos
**Consigna:** con `man`, averiguar qué opción de `apropos` muestra solo un mensaje corto de uso y qué licencia tiene `grep`; con `apropos`, encontrar el comando que muestra el tamaño de un disco en bytes.

**Comandos usados:**

~~~bash
man apropos
man grep
grep -V
apropos block
man lsblk
lsblk -b
~~~

![apropos block y lsblk -b](../../evidencias/C01/10-apropos-lsblk.png)

**Resultado:** la opción de `apropos` es COMPLETAR; la licencia de `grep` es COMPLETAR; el comando es `lsblk` con `-b`.

**Qué aprendí:** `grep -V` también muestra la versión y la licencia, además de leer la sección Copyright de `man grep`. `man` solo funciona con el nombre exacto; `apropos` busca por palabra.

## Ejercicio 3 (guiado): tipos de comando e historial
**Consigna:** clasificar comandos con `type` y `which`, y comparar `history` con `.bash_history`.

**Comandos usados:**

~~~bash
type cd ls cp kill echo pwd which uname
type -a kill
which cd
hash
hash -r
history 20
tail -n 20 ~/.bash_history
~~~

![type, which y hash](../../evidencias/C01/04-type-2.png)
![type, which y hash](../../evidencias/C01/05-which.png)
![type, which y hash](../../evidencias/C01/06-hash.png)
![type, which y hash](../../evidencias/C01/07-hash-2.png)
![history frente a .bash_history](../../evidencias/C01/08-history.png)
![history frente a .bash_history](../../evidencias/C01/09-history-2.png)


**Resultado:** `cd` es solo un builtin, por eso `which cd` no devuelve nada; `kill` es builtin y además tiene binario, por eso `man kill` existe pero `man type` no. `ls` aparece como alias.

**Qué aprendí:** `type` clasifica y `which` solo busca la ruta del binario; `hash -r` vacía la tabla y `hash -d nombre` borra una entrada (el libro dice `-d`, pero `help hash` lo desmiente). `history` muestra los comandos de la sesión en memoria; `.bash_history` los recibe al cerrar la sesión o con `history -w`.

## Ejercicio 4 (rompé y arreglá)
Pendiente: se hace con C01 P2.

## Ejercicio 5 (integración)
Pendiente: se hace con C01 P2.
