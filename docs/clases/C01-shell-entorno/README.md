# C01 · Shell y entorno (parte 1)
**Objetivos LPI:** 103.1 (importancia 4), lecciones 1 y 2
**Fecha:** 2026-11-27 al 2026-12-04 · **Horas reales:** COMPLETAR h

## Ideas clave
1. `pwd` dice dónde estoy y `ls -a` muestra ocultos (`.` es este directorio, `..` el padre); `uname -r` da el kernel y `uname -m` la arquitectura.
2. Ayuda: `man comando` si sé el nombre, `apropos palabra` si no, y `help` para los builtins.
3. `type` clasifica un comando (builtin, alias o archivo); `which` solo busca archivos y no ve los builtins.
4. `history` es la lista en memoria; `~/.bash_history` se actualiza al cerrar la sesión o con `history -w`.
5. `x=valor` crea una variable local; con `export` la heredan los shells hijos, siempre como copia: lo que cambia el hijo no vuelve al padre.
6. `env` muestra solo las variables exportadas; `set` muestra también las locales y las funciones.
7. `PATH` es la lista de directorios (no de archivos) donde se buscan los comandos que son archivos; los builtins no dependen de él.
8. Comillas dobles expanden `$`, el acento grave y `\`; las simples y la barra invertida dejan todo literal.

## Comandos y opciones
| Comando | Para qué sirve | Opciones que preguntan |
| --- | --- | --- |
| `pwd`, `ls` | directorio actual / listar | `ls -a` incluye ocultos |
| `uname` | datos del kernel y del sistema | `-a -s -n -r -v -m -o` |
| `man`, `apropos`, `help` | ayuda | `/patrón`, espacio, `b`, `q` |
| `type`, `which` | tipo de comando / ruta del archivo | `-a` muestra todas las ubicaciones |
| `hash` | comandos recordados | `-r` vacía todo, `-d nombre` borra uno |
| `history` | historial de la sesión | `N`, `-w`, `!!`, `!N`, `Ctrl+R` |
| `echo` | imprime texto y variables | `$VAR` se expande |
| `env`, `set` | variables exportadas / todas | |
| `export`, `unset` | exportar / borrar una variable | |

## Archivos importantes
| Ruta | Qué contiene |
| --- | --- |
| `~/.bash_history` | historial guardado, se escribe al cerrar la sesión |

## Errores comunes
- Pedir `man cd` o `man type`: son builtins; se consultan con `help`.
- Usar `uname -v` para ver el kernel: es `-r`, y la arquitectura es `-m`.
- Poner en `PATH` el archivo del script en vez de su directorio, o escribir `$` en el nombre al asignar.
- Esperar que una variable sin `export` llegue al hijo, o que un cambio del hijo vuelva al padre.

## Cómo lo preguntan en el examen
- Diferencia entre `type` y `which`, y cuándo se escribe `.bash_history`.
- Qué hereda un shell hijo, y qué diferencia hay entre `env` y `set`.
- Qué hace cada tipo de comillas y qué comandos funcionan sin `PATH`.

## Evidencias
![uname con cada opción](../../evidencias/C01/01-uname.png)
![uname con -a](../../evidencias/C01/02-uname-a.png)
![type](../../evidencias/C01/03-type.png)
![type](../../evidencias/C01/04-type-2.png)
![which](../../evidencias/C01/05-which.png)
![hash -r ](../../evidencias/C01/06-hash.png)
![hash -d ](../../evidencias/C01/07-hash-2.png)
![history frente a .bash_history](../../evidencias/C01/08-history.png)
![history frente a .bash_history](../../evidencias/C01/09-history-2.png)
![Variable heredada por el shell hijo](../../evidencias/C01/16-variables-padre-hijo.png)
![Comandos con PATH borrado](../../evidencias/C01/11-path.png)

## Para repasar
- [Ejercicios](ejercicios.md)
- [Preguntas de autoevaluación](preguntas.md)
