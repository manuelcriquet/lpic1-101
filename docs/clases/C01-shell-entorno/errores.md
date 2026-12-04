| Clase | Qué falló | Causa | Solución | Cómo evitarlo |
| --- | --- | --- | --- | --- |
| C01 | `man type`: no manual entry | `type` es solo un builtin y no tiene binario externo | `help type` o `man bash` | Con un builtin usar `help` y confirmar con `type -a` |
| C01 | Usé `uname -rv` para ver la arquitectura | `-v` es el texto de compilación; la arquitectura es `-m` | `uname -m -r` | Leer en `man uname` qué campo es cada opción |
| C01 | Esperaba que `hash -d` vaciara la tabla (el libro lo indica así) | `-d nombre` borra una entrada; `-r` vacía todo | `hash -r` | Verificar con `help hash` |
| C01 | Exporté una variable y no apareció en una terminal nueva abierta con el botón `+` | Una pestaña nueva es una terminal independiente, no un hijo de la shell | Abrir un hijo con `bash` y comprobar con `echo $$` que el PID cambia | Hereda solo lo que se lanza desde esa shell |
| C01 | Puse `/home/manuel/saludo.sh` en `PATH` y no lo encontraba | `PATH` guarda directorios, no archivos | Poner `/home/manuel` | Pensar en `PATH` como lista de carpetas |
| C01 | Predije que `echo` y `pwd` fallarían sin `PATH` | Son builtins (y además binarios): el shell usa primero el builtin | `type -a echo pwd` muestra las dos formas | Clasificar con `type -a` antes de predecir |
| C01 | Respondí que las variables de entorno persisten entre reinicios y shells | Solo las heredan los procesos hijos y se pierden al cerrar la sesión; persistir requiere archivos de configuración | Corregí la respuesta | Entorno no es persistente |
| C01 | Escribí `$PATH=...` al agregar un directorio | El `$` va solo a la derecha, para leer el valor | `PATH="/dir:$PATH"` | `$` lee el valor; el nombre a asignar va sin `$` |
| C01 | Agregar texto a una variable dio error | Espacios alrededor del `=` o texto fuera de comillas | `myvar="$myvar texto"` | Sin espacios en la asignación |
