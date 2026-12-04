# C01 · Preguntas de autoevaluación
**Puntaje:** COMPLETAR/4 · **Fecha:** COMPLETAR · **Tiempo:** COMPLETAR min

1. ¿Qué opción de `uname` muestra solo la versión del kernel? A) `-s` B) `-r` C) `-n` D) `-m`
   <details><summary>Respuesta</summary>B</details>

2. ¿Qué comando busca páginas de manual por palabra clave cuando no recordás el nombre del comando?
   <details><summary>Respuesta</summary>`apropos`</details>

3. `which cd` no devuelve nada en Debian porque: A) `cd` no existe B) `cd` es un builtin del shell sin binario C) `which` solo funciona como root D) `cd` está hasheado
   <details><summary>Respuesta</summary>B</details>

4. Elegí dos formas de repetir el último comando: A) `!!` B) `history -w` C) flecha arriba y Enter D) `type`
   <details><summary>Respuesta</summary>A y C</details>

5. Definís `curso=lpic` (sin `export`), abrís `bash` y escribís `echo $curso`. ¿Qué imprime? A) `lpic` B) una línea vacía C) `command not found` D) `$curso`
   <details><summary>Respuesta</summary>B. La variable es local: el shell hijo hereda solo las variables exportadas.</details>

6. Exportás `color=azul`, abrís un shell hijo, ahí hacés `unset color` y salís con `exit`. ¿Qué imprime `echo $color` en el shell original?
   <details><summary>Respuesta</summary>`azul`. El hijo trabaja con una copia del entorno; lo que borra no afecta al padre.</details>

7. Sobre `PATH`, elegí dos afirmaciones correctas: A) contiene directorios, no archivos B) contiene la ruta de cada script, incluido su nombre C) si lo borrás, `cd` y `type` siguen funcionando D) si lo borrás, `cd` deja de funcionar
   <details><summary>Respuesta</summary>A y C. `cd` y `type` son builtins y no dependen de `PATH`.</details>

8. Con `n=mundo`, ¿qué imprimen en orden `echo "$n"`, `echo '$n'` y `echo \$n`? A) mundo, mundo, mundo B) mundo, $n, $n C) $n, mundo, $n D) mundo, $n, mundo
   <details><summary>Respuesta</summary>B. Las comillas dobles expanden la variable; las simples y la barra invertida la dejan literal.</details>
