# C01 · Shell y entorno (parte 1)

**Objetivos LPI:** 103.1 (importancia 4), lección 1


## Ideas clave
1. `pwd` dice dónde estoy. `ls -a` muestra los archivos ocultos, incluidos `.` (directorio actual) y `..` (directorio padre).
2. `uname` informa sobre el kernel y el sistema: cada opción muestra un campo y `-a` los junta todos.
3. Para pedir ayuda: `man comando` si sé el nombre, `apropos palabra` si no lo recuerdo, y `help` para los builtins.
4. `type` dice qué es un comando (builtin, alias, archivo o hasheado); `which` solo devuelve la ruta de un archivo.
5. `history` es la lista en memoria; `~/.bash_history` es el archivo y se actualiza al cerrar la sesión o con `history -w`.

## Comandos y opciones
| Comando | Para qué sirve | Opciones que preguntan |
| --- | --- | --- |
| `pwd` | directorio de trabajo actual | |
| `ls` | lista archivos | `-a` incluye ocultos |
| `touch` | crea un archivo vacío o actualiza sus fechas | |
| `uname` | datos del kernel y del sistema | `-a -s -n -r -v -m -o` |
| `man` | manual de un comando | `/patrón`, espacio, `b`, `q` |
| `apropos` | busca manuales por palabra clave | |
| `type` | tipo de comando | `-a` muestra todas las ubicaciones |
| `which` | ruta del binario | `-a` |
| `hash` | tabla de comandos recordados | `-r` vacía todo, `-d nombre` borra uno |
| `history` | historial de la sesión | `N`, `-w`, `!!`, `!N`, `Ctrl+R` |

## Archivos importantes
| Ruta | Qué contiene |
| --- | --- |
| `~/.bash_history` | historial guardado, se escribe al cerrar la sesión |

## Errores comunes
- Pedir `man type` o `man cd`: son builtins; se consulta con `help type`.
- Usar `uname -v` creyendo que es la versión del kernel: es `-r`, y la arquitectura es `-m`.
- Creer que `hash -d` vacía la tabla: borra una entrada, `hash -r` vacía todo.

## Cómo lo preguntan en el examen
- Diferencia entre `type` y `which`.
- Cuándo se escribe `.bash_history`.
- Qué opción de `uname` da la versión del kernel y cuál la arquitectura.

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


## Para repasar
- [Ejercicios](ejercicios.md)
- [Preguntas de autoevaluación](preguntas.md)
