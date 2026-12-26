# Yakuza 5 Remastered: correcciones de género por versión

Cifras exactas, contadas con un programa sobre los datos de corrección que hay en este repositorio
(`trabajo/revision_v1*/`). Se rehacen con `python -X utf8 herramientas/contar_genero.py`; no se escriben a mano.

- **Sexo equivocado corregido:** el texto trataba a un personaje con el sexo que no es («estoy segura» dicho por Kiryu,
  «presidenta» para un hombre, el nombre «Comprador astuto» para una mujer).
- **Pasadas a forma neutra:** el juego no dice si quien habla o escucha es hombre o mujer, así que la frase se cambió por
  una que vale para los dos («estoy seguro» -> «te lo aseguro»). Regla del usuario: el género solo donde el juego lo dice.
- **Concordancia de cosas:** «el barbacoa», «esa debut»... No es de personajes; se cuenta aparte.
- Cada corrección es un texto distinto del juego. Un mismo texto puede salir en varios sitios (por ejemplo, la frase de
  Haruka «Estoy llenísima» sale 19 veces): se arregla una vez y queda bien en todos.

| Versión | Sexo equivocado corregido | Pasadas a forma neutra | Total de género | Concordancia de cosas (aparte) | Resto de la revisión | Correcciones de la versión |
|---|---|---|---|---|---|---|
| v1.0.5 | 21 | 3 | **24** | 0 | 565 | 589 |
| v1.0.6 | 17 | 0 | **17** | 0 | 1136 | 1153 |
| v1.0.7 | 2 | 0 | **2** | 25 | 1983 | 2010 |
| v1.0.8 | 0 | 0 | **0** | 0 | 166 | 166 |
| v1.0.9 | 0 | 0 | **0** | 0 | 151 | 151 |
| v1.0.11 | 149 | 49 | **198** | 0 | 21 | 219 |
| **Total** | 189 | 52 | **241** | 25 | | 4288 |

v1.0.1 a v1.0.4 no tuvieron una revisión de género aparte (no hay registro de correcciones de género en esas versiones):
los errores que se fueron encontrando después venían de ahí. v1.0.8, v1.0.9 y v1.0.10 no tocaron el género
(velocidad de lectura y términos; comillas; 2 menús).

## Qué se revisó en cada versión

| Versión | Cómo se revisó |
|---|---|
| v1.0.5 | Tras un comentario en Steam. Programas buscaron frases con género (`genero_lotes.py`, `genero_revisar.py`) y cada caso se miró con su conversación. 3 frases que dicen varias personas distintas pasaron a forma neutra. |
| v1.0.6 | Revisión de todo el juego escena por escena (106.814 líneas en 3.311 escenas). El género fue una parte (17); el resto fue tú/usted, sentido, nombres y signos. |
| v1.0.7 | Barrido con reglas de traductores profesionales. Solo 2 eran de personas (Suzuki, Yui); 25 eran concordancia de cosas. |
| v1.0.11 | Tras avisos de Facebook y Steam. **Cambio de método:** cada línea de un `.msg` guarda QUIÉN la dice (índice en la tabla de nombres), así que ya no se adivina el hablante por el contexto. El sexo de cada uno sale del modelo 3D de la escena (`c_?m` / `c_?w`), de la animación de cada frase (`F_*` = mujer, `M_*` = hombre), del japonés, de la voz y del glosario con fotos que confirmó el usuario. Se revisaron todas las cinemáticas, todas las conversaciones y los nombres que salen en pantalla. |

## Qué se pasó (y por qué)

- **149 frases con el sexo equivocado llegaron hasta la v1.0.10.** Las revisiones de la v1.0.5 y la v1.0.6 deducían quién
  habla leyendo la conversación. En muchas escenas eso no basta (personajes sin nombre, frases sueltas, cinemáticas). Desde
  la v1.0.11 el hablante sale del propio archivo del juego.
- **Nombres compartidos:** el presidente Kuwabara se tradujo «presidenta» (v1.0.6 lo corrigió en 4 frases). En la v1.0.11,
  personajes con el mismo nombre en inglés y distinto sexo (Dancer = «Bailarín» o «Bailarina» según la escena) se
  traducen ahora por escena (`datos/nombres_por_escena.json` de las herramientas).
- **Una errata que no era de género:** el apellido Date se había traducido «Fecha». Arreglado en la v1.0.11 (está en la
  fila «Resto de la revisión»).

## A tener en cuenta

- **Si el juego no dice el sexo, la frase va neutra** (49 en la v1.0.11). Quedan así a propósito, no son olvidos.
- **Hombre que habla afeminado** (Christina): lo que dice de sí mismo va en femenino solo donde el japonés suena
  afeminado; lo que le dicen los demás va según su sexo.
- **Manda cómo lo trata el juego y su ropa:** Yoko tiene modelo de hombre, pero el texto la trata de «she» y viste
  de mujer: se traduce en femenino.
- Las correcciones se comprobaron con programas celda a celda contra la versión anterior: solo cambian las filas
  previstas, y el subtítulo que el juego cortaba a 128 bytes ya cabe. **No se vieron una por una en el juego.** Si ves
  alguna mal, avisa en Issues con la frase y dónde sale.
- Datos de la v1.0.11: `trabajo/revision_v1011/`. Hay un `.json` por tipo de arreglo, cada uno con quién lo dice y por qué.
