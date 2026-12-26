# Cómo compilar la traducción de Yakuza 5 Remastered y jugarla

Hay dos formas. **La A es la que usamos para publicar** desde la v1.0.3, y es la que te recomendamos: dos `.bat`
rehacen los archivos del juego a partir de la traducción, y salen **con el mismo contenido** que los del zip publicado.
Comprobado el 25-12-2026 con la v1.0.11 (`herramientas/probar_compilar.py`): de 32 archivos, 30 son idénticos byte a byte, y en los
otros 2 (`auth/subtitle.par` y `wdr_par_en/wdr.par`) los 5.864 archivos de dentro son idénticos. Solo cambia la fecha de
armado que guarda el propio `.par`. La B, desde el código fuente, es para quien quiera ver cómo se hizo todo.

Si solo quieres jugar, no hace falta compilar nada: descarga el zip de
[Releases](https://github.com/NMUI-dev/Yakuza-5-Remastered-Espanol-Spanish/releases/latest), descomprímelo y abre `INSTALAR o QUITAR.bat`.

## A. Con los .bat (fácil, unos 10 minutos)

### Lo que necesitas

- Windows 10/11 y *Yakuza 5 Remastered* de Steam, en inglés.
- [Python 3](https://www.python.org/downloads/). Al instalarlo, marca **«Add python.exe to PATH»**. No hace falta nada más:
  ParTool y reARMP ya vienen en las herramientas.

### Pasos

1. **Descarga la traducción:** el zip de la última versión en [Releases](https://github.com/NMUI-dev/Yakuza-5-Remastered-Espanol-Spanish/releases/latest). Descomprímelo en una carpeta tuya, por
   ejemplo `Documentos\Yakuza 5 espanol`. Dentro verás `archivos`, `INSTALAR o QUITAR.bat` y `LEEME.txt`.
2. **Descarga las herramientas:** en [Yakuza-5-Herramientas-de-traduccion](https://github.com/NMUI-dev/Yakuza-5-Herramientas-de-traduccion), botón verde **Code → Download ZIP** (o el zip
   «Herramientas para traduccion» de sus Releases). Descomprímelo **dentro** de la carpeta del paso 1, en una carpeta
   llamada `Herramientas para traduccion`, junto a `archivos`:
   ```
   Yakuza 5 espanol\
     archivos\
     INSTALAR o QUITAR.bat
     Herramientas para traduccion\
       EXTRAER textos.bat
       APLICAR textos.bat
       herramienta_traduccion.py ...
   ```
3. **Doble clic en `EXTRAER textos.bat`.** Lee los archivos originales en inglés y crea
   `Herramientas para traduccion\trabajo\textos.csv`, con el inglés y el español de cada texto (71.861 textos distintos).
   - Necesita el juego **sin** la traducción. Si ya la instalaste desde esta misma carpeta, usa solo la copia de los
     originales que guardó el instalador (`respaldo_original`). Si la instalaste desde otra carpeta, quítala primero
     (`INSTALAR o QUITAR.bat`, opción 2) o usa Steam → Propiedades → Archivos instalados → **Verificar integridad**.
   - También puedes decirle dónde están los originales:
     `python herramienta_traduccion.py extraer --ingles "<carpeta data del juego en inglés>"`.
4. **(Opcional) Cambia lo que quieras** en la columna `espanol` de `textos.csv` (Excel o LibreOffice; guárdalo como CSV
   UTF-8). Si no tocas nada, el resultado es exactamente la versión publicada.
5. **Doble clic en `APLICAR textos.bat`.** Arma los archivos del juego en `Herramientas para traduccion\salida` y los
   copia encima de `archivos`.
6. **Instálalo:** doble clic en `INSTALAR o QUITAR.bat` (en la carpeta del paso 1) y escribe `1`. Busca el juego de Steam
   solo y guarda los originales para poder quitarla después (opción 2). Abre el juego y a jugar.

### Si algo falla

- *«Falta Python 3»*: instálalo marcando «Add python.exe to PATH» y vuelve a abrir el `.bat`.
- *«El juego de Steam ya tiene la traducción puesta…»*: mira el paso 3.
- El antivirus avisa de `ParTool.exe`: es el programa original de Kaplas80; en el README de las herramientas está su
  SHA-256 para comprobarlo.
- Las imágenes traducidas y la fuente no se rehacen con los `.bat`: van ya hechas en `archivos`. Para rehacer también eso,
  usa la forma B.

## B. Desde el código fuente (avanzado)

Esto rehace TODO (textos, imágenes y fuente) con nuestros scripts. Los scripts tienen la carpeta de trabajo escrita dentro: pon el código exactamente donde dice el paso 1.

### Lo que necesitas

- Windows 10/11 y *Yakuza 5 Remastered* de Steam (en inglés, la versión actual de Steam) **sin la traducción
  instalada** (si la tienes, quítala con `INSTALAR o QUITAR.bat`, opción 2: los scripts se niegan a trabajar con ella puesta).
- [Git para Windows](https://git-scm.com/download/win) (trae **Git Bash**, donde se escriben los comandos de abajo).
- Todo lo demás lo baja **`PREPARAR TODO.bat`** (paso 2).

### 1. Descargar el código

Ponlo en `E:\Mods\yakuza5`. En Git Bash:

```bash
mkdir -p /e/Mods && cd /e/Mods
git -c core.longpaths=true clone https://github.com/NMUI-dev/Yakuza-5-Remastered-Espanol-Spanish.git yakuza5
cd yakuza5
```

(`core.longpaths` hace falta porque algunos nombres de archivo son largos. Sin Git: botón verde **Code → Download ZIP**
y descomprímelo como `E:\Mods\yakuza5`.)

### 2. Descargar todo lo necesario de una vez

Doble clic en **`PREPARAR TODO.bat`**. Hace esto solo, comprobando la SHA-256 de cada archivo:

| Qué | De dónde | Dónde lo deja |
|---|---|---|
| Python 3.12 (si no lo tienes, te pregunta si lo instala con winget) | python.org | el sistema |
| Paquetes de Python: numpy; y si dices que sí, los de imágenes (pillow, opencv, rapidocr, simple-lama-inpainting; unos 3 GB) | PyPI | el sistema |
| ParTool 1.3.4 (Kaplas80) | GitHub de ParManager | `herramientas/partool/` |
| reARMP (Ret-HZ, GPL-2.0) | copia incluida en `terceros/reARMP` | `herramientas/reARMP/` |
| texconv may2026 (Microsoft DirectXTex, MIT) | GitHub de DirectXTex | `herramientas/texconv/` |
| 16 fuentes (Bangers, Oswald, Permanent Marker...) | Google Fonts | `herramientas/fuentes_img/` |

Puedes abrirlo las veces que quieras: lo que ya está bien no se vuelve a bajar. Con
`PREPARAR TODO.bat -SoloTexto` instala solo lo necesario para el texto (sin los 3 GB de imágenes).

### 3. Copiar y desempaquetar los archivos del juego

Di dónde está la carpeta `main/data` de tu juego (cámbiala si tu biblioteca de Steam está en otro sitio). Los scripts
la leen de la variable `Y5_JUEGO` y **solo leen** de ella: nunca escriben en Steam.

```bash
export Y5_JUEGO="C:/Program Files (x86)/Steam/steamapps/common/Yakuza 5/main/data"
J="$Y5_JUEGO"; PT=herramientas/partool/ParTool.exe
mkdir -p trabajo/extraido trabajo/extraido_r trabajo/originales trabajo/fuente
while read n p; do
  "$PT" extract "$(cygpath -w "$J/$p")" "$(cygpath -w trabajo/extraido/$n)" < /dev/null
  mkdir -p "trabajo/originales/$(dirname $p)" && cp "$J/$p" "trabajo/originales/$p"
done <<'EOF'
wdr_par_en_wdr wdr_par_en/wdr.par
wdr_par_en_common wdr_par_en/common.par
staypar_stay_en staypar/stay_en.par
bootpar_boot_en bootpar/boot_en.par
auth_subtitle auth/subtitle.par
2dpar_ui_en 2dpar/ui_en.par
2dpar_sprite_en 2dpar/sprite_en.par
pausepar_pause_en pausepar/pause_en.par
pausepar_title_menu_en pausepar/title_menu_en.par
pausepar_movie_en pausepar/movie_en.par
pausepar_kigae_en pausepar/kigae_en.par
pausepar_idol_work_en pausepar/idol_work_en.par
pausepar_snowball_en pausepar/snowball_en.par
pausepar_staffroll_en pausepar/staffroll_en.par
pausepar_taxi_en pausepar/taxi_en.par
pausepar_tougijyo_en pausepar/tougijyo_en.par
pausepar_book_en pausepar/book_en.par
minigame_en_karaoke minigame_en/karaoke.par
minigame_en_karaoke_e minigame_en/karaoke_e.par
font_font_hd_en fontpar/font_hd_en.par
EOF
# carpetas que en el juego son archivos sueltos
cp -r "$J/scenario_en" "$J/minigame_en" trabajo/extraido/
# ui_en desempaquetado entero (con los .par de dentro), para las texturas de menú
"$PT" extract -r "$(cygpath -w "$J/2dpar/ui_en.par")" "$(cygpath -w trabajo/extraido_r/ui_en)" < /dev/null
# mensajes del sistema
mkdir -p trabajo/originales/db.devil/en && cp "$J/db.devil/en/msg.bin" trabajo/originales/db.devil/en/
python herramientas/extraer.py
python herramientas/devil.py extraer
```

(Si a tu juego le falta alguno de esos `.par`, ParTool avisa y se sigue con el resto.)

### 4. Fuente

La fuente con `¿ ¡ í Í` redibujadas parte de una hoja del juego modificada, que no va en el repositorio (es imagen del
juego). Sácala del zip de la versión: copia `archivos/data/fontpar/font_hd_en.par` del zip de
[Releases](https://github.com/NMUI-dev/Yakuza-5-Remastered-Espanol-Spanish/releases/latest) a
`trabajo/fuente/font_hd_en.par`. Es exactamente la que usa la compilación.

### 5. Texturas con texto

Necesita los paquetes de imágenes del paso 2.

```bash
python herramientas/atlas_probar.py aplicar        # atlas de menús (trabajo/imagenes/atlas_hechos/*.json)
python herramientas/imagenes_es.py                 # páginas (reglas, capítulos, objetos)
python herramientas/paginas_es.py
python herramientas/acciones_es.py; python herramientas/habilidades_es.py; python herramientas/firstload_es.py
python herramientas/takara_es.py; python herramientas/textos_menu_es.py
bash herramientas/regenerar_v101.sh                # arreglos de la v1.0.1
python herramientas/mgs_v101.py; python herramientas/bacara_v101.py
```

Cómo funciona el kit de texturas: `trabajo/imagenes/GUIA_ATLAS.md`.

### 6. Texto, fuente y empaquetado

```bash
python herramientas/aplicar.py          # textos + fuente + texturas -> trabajo/salida/data
python herramientas/devil.py aplicar    # mensajes del sistema (siempre después de aplicar.py)
python herramientas/armar_v101.py       # junta todo y rehace los .par -> entrega_v101/archivos/data
python herramientas/verificar_v101.py   # vuelve a desempaquetar el resultado y lo compara
```

La traducción está en `trabajo/lotes/lote_NNN_es.json`; `herramientas/validar_lote.py` revisa cada lote.

### 6b. Lo nuevo de la v1.0.2 (encima de la v1.0.1)

```bash
python herramientas/barrido.py extraer <data del juego> trabajo/barrido_3110   # desempaqueta la v1.0.1 instalada (solo lee)
python herramientas/extraer_extra.py      # nombres/opciones, subtítulos de dos renglones, msg_replacer
python -u herramientas/ocr_sin_revisar.py; python herramientas/imagenes_extra.py
python herramientas/extraer_extra2.py     # barrido final: preguntas del concurso, opciones, frases de db.devil
python herramientas/aplicar_extra.py entrega_v101/archivos/data trabajo/salida_v102/data
python herramientas/telops_es.py; python herramientas/karaoke_letras_es.py
python herramientas/imagenes_extra_es.py; python herramientas/capitulos_v102.py
python herramientas/armar_v102.py         # -> trabajo/salida_v102/data
python herramientas/comparar_original.py # comparación con el juego ORIGINAL: no falta ningún archivo ni texto
```

La v1.0.2 es `entrega_v101/archivos/data` con `trabajo/salida_v102/data` copiado encima.

### 6c. v1.0.3 (términos oficiales de la saga)

```bash
python herramientas/glosario_saga.py yakuza0     # (y kiwami, kiwami2, kiwami3): pares inglés <-> español latino oficial
python herramientas/terminos_v103.py              # lo que dejamos en inglés y la saga traduce
python herramientas/aplicar_v103.py               # aplica los elegidos a los lotes
```

Los archivos del juego desde la v1.0.3 se arman con la [herramienta para traducir](https://github.com/NMUI-dev/Yakuza-5-Herramientas-de-traduccion) (`EXTRAER` + `APLICAR`) a partir
de los originales en inglés, y se comprueban con `python herramientas/comparar_original.py <carpeta data>`.

### 7. Armar el mod

La carpeta `entrega_v101/archivos/data` junto con los archivos de `entrega/` (dentro, `archivos/data`) es el mod:
`INSTALAR o QUITAR.bat` lo instala en el juego (guarda antes los originales) y lo quita.
