| COMPLETAR | C01 | `man type`: no manual entry | `type` es solo un builtin y no tiene binario externo | `help type` o `man bash` | Con un builtin usar `help` y confirmar con `type -a` |
| COMPLETAR | C01 | Usé `uname -rv` para ver la arquitectura | `-v` es el texto de compilación; la arquitectura es `-m` | `uname -m -r` | Leer en `man uname` qué campo es cada opción |
| COMPLETAR | C01 | Esperaba que `hash -d` vaciara la tabla (el libro lo indica así) | `-d nombre` borra una entrada; `-r` vacía todo | `hash -r` | Verificar con `help hash` |
