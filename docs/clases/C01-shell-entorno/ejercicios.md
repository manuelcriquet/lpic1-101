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

## Ejercicio 4 (rompé y arreglá): sin PATH

**Qué rompí:** en un shell hijo borré la variable `PATH`.

**Síntoma:** `ls` y `cat` dejaron de encontrarse; `cd`, `type`, `echo` y `pwd` siguieron funcionando.

**Cómo lo diagnostiqué y lo arreglé:**

~~~bash
bash
unset PATH
ls
type -a echo pwd cat
/usr/bin/ls
exit
~~~

![Comandos con PATH borrado en un shell hijo](../../evidencias/C01/11-path.png)

**Qué aprendí:** sin `PATH` el shell no encuentra los comandos que son archivos en disco (`ls`, `cat`), pero sigue usando los builtins (`cd`, `type`). Predije que `echo` y `pwd` iban a fallar y no fallaron: son builtins y además tienen binario, y el shell usa primero el builtin. Un comando-archivo se puede ejecutar igual con su ruta completa, y `exit` deja intacto el `PATH` del shell padre.

## Ejercicio 5 (integración): el script que lee el entorno
**Consigna:** un script `saludo.sh` imprime el valor de la variable `MENSAJE`; ejecutarlo escribiendo solo su nombre, desde otro directorio, con y sin `export`.

**Contenido de `saludo.sh`:**

~~~bash
#!/bin/bash
echo "$MENSAJE"
~~~

**Resolución** :

~~~bash
chmod +x ~/saludo.sh
export PATH="$HOME:$PATH"
cd /tmp
MENSAJE=hola
saludo.sh
export MENSAJE
saludo.sh
~~~

![Script sin export: imprime una línea vacía](../../evidencias/C01/14-sin-export.png)
![Script con export: imprime el mensaje](../../evidencias/C01/15-con-export.png)

**Qué aprendí:** un script ejecutado por su nombre corre en un proceso aparte (hijo), que hereda solo las variables exportadas. Sin `export` imprime una línea vacía; con `export`, el mensaje.

## Prácticas adicionales de P2

- **Misión 1, el hijo no ve:** `export` antes de abrir el hijo hace que herede la variable; el hijo recibe una copia del entorno. Una pestaña nueva de la terminal (el botón `+`) no es un hijo, es una terminal independiente. `echo $$` muestra el PID de la shell actual y lo demuestra.

![Variable heredada por el shell hijo](../../evidencias/C01/16-variables-padre-hijo.png)

- **Misión 2, `env` y `set`:** `set` muestra todas las variables (locales y exportadas) y las funciones; `env` solo las exportadas. Mi predicción coincidió.

![env frente a set](../../evidencias/C01/17-set-vs-env.png)

- **Misión 3, el espacio traidor:** al asignar con espacios alrededor del `=` bash intenta ejecutar el nombre como un comando con los argumentos `=` y el valor. Error obtenido: -bash: hola: command not found
- **Misión 4, el hijo borra la variable:** la variable sigue en el padre, porque el hijo trabaja con una copia.
- **Misión 5, comando propio:** `PATH` guarda directorios, no archivos: con `/home/manuel/saludo.sh` no lo encontraba y con `/home/manuel` sí. El archivo necesita además permiso de ejecución y la primera línea `#!/bin/bash`.

![saludo ejecutado desde dos directorios](../../evidencias/C01/18-comando-propio.png)

- **Misión 7, un solo archivo con espacios:** se logra con comillas dobles, comillas simples o barra invertida; sin comillas `touch mi nuevo archivo` crea tres archivos.

![Tres formas de nombrar un archivo con espacios](../../evidencias/C01/19-comillas.png)

>> Error: Notar que la barra invertida va delante de cada espacio que se quiere colocar o caracter que se quiera escapar.

- **Misión 8, variable entre comillas:** con comillas dobles se expande la variable y se conservan los espacios; con simples se imprime `$variable` literal; sin comillas el shell parte el texto en palabras y `echo` las une con un solo espacio. Para agregar texto: `myvar="$myvar texto"`.

- **Libro, guiado 1:** agregué un directorio con `export PATH="/ruta:$PATH"`. El `$` va solo del lado derecho. Mi error fue poner el script en vez de su directorio.

- **Libro, guiado 2:** con `PATH` borrado, `sudo` no se encuentra porque es un binario en disco; hay que usar su ruta completa.

- **Libro, exploratorios:** caracteres especiales: `~` (HOME), `$` (variables), `*` y `?` (comodines), `|` (tubería), `>` y `>>` (redirecciones), `&` (segundo plano) y `\` (escape). Las comillas simples y la barra invertida dejan todo literal; las dobles siguen interpretando `$`, el acento grave y la barra invertida.

