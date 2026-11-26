# Por dentro

## Empezar

Este repositorio no trae el juego. Trae las herramientas que, a partir de tu
propia imagen del cartucho, vuelven a montar el listado comentado, lo
reensamblan y comprueban que sale la ROM **byte a byte**.

### Lo que hace falta

- La imagen del cartucho europeo de *Metal Gear* (RC-750), 131.072 bytes, en
  la raíz con el nombre `metalgear.rom`. Su sha256:
  `d16fff4a59ce26b570851c7200f67e05f385978598dcad91c83bf9c671a295ae`.
- `make`, `python3` y el ensamblador `pasmo`.
- Para las imágenes, Python con PIL.

### Lo que se ejecuta

    make comprueba     # el sha256 de la ROM
    make               # traza, genera el listado, reensambla y pasa los tests
    make densidad      # cuántas instrucciones llevan comentario, banco a banco
    make sanity        # el presupuesto: ni un byte sin asignar

`make verify` reensambla los dieciséis bancos y los compara con la ROM: tiene
que decir `OK: la ROM entera reproducible byte a byte`.

### Dónde está cada cosa

- `src/metalgear_pNN.asm`: el listado de cada banco (p00 a p15).
- `src/pNN.notes`: los nombres, los comentarios y los bloques de datos de
  cada banco. El listado se genera desde aquí.
- `tools/anota.py` y `tools/anotaciones.py`: los nombres de las rutinas y de
  la RAM, y los comentarios automáticos de las fichas a las que apunta IX.
- `tools/salas.py`, `tools/dibuja.py`, `tools/sprites.py`,
  `tools/dibuja_sprites.py`, `tools/dibujos.py`: las imágenes, dibujadas
  desde la ROM.

### Las imágenes

    python tools/dibuja.py mapas work/dibujos --numeros --actores
    python tools/dibuja_sprites.py tipos work/dibujos/sprites --escala 3
    python tools/dibuja_sprites.py snake work/dibujos/snake.png
    python tools/dibuja.py transceptor work/dibujos/transceptor.png

## El cartucho

### La máquina

MSX2: el VDP es un V9938 y el juego trabaja en SCREEN 5 (256 × 212, 16
colores, `CHGMOD` en `p01:7C6C`). La página 0 de la VRAM es la pantalla y la
página 1 guarda las fichas, los dibujos de los objetos, la fuente y los
fondos que se tapan; casi todo se pinta copiando rectángulos de la página 1 a
la 0 con los comandos del VDP (`p00:4FCD` HMMM, `p00:5011` LMMM con TIMP,
`p00:4F91` HMMV).

### El mapper

MegaROM de 128 KB con el mapper Konami sin SCC: 16 bancos de 8 KB. El banco 0
está fijo en 0x4000; los otros tres se eligen escribiendo en 0x6000, 0x8000 y
0xA000. El banco 3k+1 va a 0x6000, el 3k+2 a 0x8000 y el 3k+3 a 0xA000, y se
ponen por tríos (`p00:4248` 1-2-3, `p00:424E` 4-5-6, `p00:426A` 7-8-9,
`p00:4270` 10-11-12, `p00:4276` 13-14-15), con su copia en 0xF0F1-0xF0F3.

El código de los bancos 6, 9, 12 y 15 corre en 0xA000 con el 1 y el 2 debajo:
son los **bancos de zona** (`p00:4913`-`4925`), y se apuntan en 0xF0F6. Para
llamar a una rutina que cambia de banco y volver con el suyo puesto usan los
**trampolines** de `p00:4050`-`4195`: cada uno hace `call` a la rutina y acaba
en `p00:4198`, que pone 1-2-3 y devuelve a 0xA000 el banco de 0xF0F6.

### La interrupción

`p00:41AC` cuelga de H.TIMI. Cada cuadro pone los bancos 4 y 5 y llama al
controlador de sonido (banco 4, 0x6000); después, si el cuadro anterior ya
acabó (0xC005), llama al juego del cuadro (`p01:6672`).

### El sonido

Cuatro canales de 0x20 bytes desde 0xC010 sobre el PSG (`p04:6000`). Hay 95
sonidos (índice `p04:6892`): por debajo de 0x29 son efectos en el cuarto
canal, de 0x29 a 0x5B músicas de tres canales y desde 0x5C de cuatro
(`p04:67FD`). Las listas tienen dos formatos y cinco instrumentos de 12 notas
(`p04:652B`).

### Los sprites

Modo 2 de sprites del V9938, 16 × 16. Hay dos tablas de atributos (0xF600 y
0xF200) que se alternan cada cuadro con R#5 (`p15:B8BC`), y el orden en que se
escriben los grupos de sprites cambia cada cuadro (`p15:B8DE`), para que con
más de ocho en una línea no desaparezca siempre el mismo.

### La RAM

| Dirección | Qué es |
|---|---|
| 0xC000 / 0xC001 | el estado del juego y su paso |
| 0xC002 | bit 6: se juega (en la demo no suena nada) |
| 0xC006 / 0xC007 | las teclas nuevas y las que hay |
| 0xC112 / 0xC113 | las teclas de función nuevas y las que hay |
| 0xC130 | la sala |
| 0xC131 / 0xC137 | la vida y su máximo |
| 0xC132 | la CLASS (0-3) |
| 0xC134 / 0xC135 | el arma y el objeto elegidos |
| 0xC138 | la frecuencia del transceptor (BCD) |
| 0xC151 | el modo de la partida |
| 0xC180 | el estado de Snake |
| 0xC181-0xC184 | la Y y la X de Snake (16 bits) |
| 0xC200 | los 6 proyectiles (fichas de 0x40) |
| 0xC500 / 0xC530 | las armas y los objetos que se llevan |
| 0xCA00 | la partida guardada (0x300 bytes) |
| 0xD000 | los 16 actores (fichas de 0x80) |
| 0xE000 | la sala montada (32 × 24 fichas) |
| 0xEA00 | la copia de los atributos de los sprites |

## El código

### Las cifras

- **100 %** del binario explicado: 35.620 bytes de código trazado y 95.452
  de datos con nombre, que suman los 131.072 del cartucho.
- 17.071 instrucciones en los bancos 0, 1, 2, 3, 4, 6, 9, 12 y 15, con
  **7.985 comentarios: el 46,8 %**.
- 2.190 rutinas y etiquetas; ninguna por debajo del 10 % de comentarios, y
  ningún `call` a una rutina sin nombre.

### Cómo se ordena

El juego del cuadro (`p01:6672`) despacha por el **estado del juego**
(0xC000): el logotipo y el título, la espera, la demo, PLAY START, la partida
nueva, la partida, GAME OVER, la pausa y el final.

En la partida (`p01:6F18`) manda el **modo** (0xC151, tabla `p01:6F7A`): el
juego, el cambio de sala, las ventanas de armas y de equipo, el transceptor,
el camión, el ascensor, abrir una puerta, el telescopio, Snake muerto, la
ventana de texto, la captura y la sala 0x85.

Snake tiene su propio **estado** (0xC180, tabla `p01:6001`) y su **modo de
pose** (0xC18B, tabla `p01:6508`).

### Las fichas

IX apunta a tres clases de ficha, y `tools/anotaciones.py` comenta sus campos
allí donde IX es seguro una de ellas:

- **actor** (0xD000, 16 de 0x80): +0 el tipo (bit 7: muriendo), +1 el paso,
  +3 la Y, +5 la X, +7/+9 las velocidades, +0x0B el cuadro, +0x0C la cuenta
  de cuadros, +0x0D el aguante, +0x0E con qué choca, +0x11 la dirección,
  +0x1E las marcas de golpe, +0x20 cuántos sprites;
- **proyectil** (0xC200, 6 de 0x40): el arma, el paso, la Y, la X, la Y del
  suelo y si hiere;
- **canal de sonido** (0xC010, 4 de 0x20): la lista, la nota, el periodo,
  el volumen, el instrumento y el vibrato.

### Los actores

Cada tipo tiene dos manejadores: el de **creación** (`p00:575F`, tabla
`p00:5762`) y el de **cada cuadro** (`p01:722C`, tabla `p01:722F`, desde el
bucle `p01:71E5`). En el listado se llaman `crea_tipo_N` y `cuadro_tipo_N`.
Los choques del cuadro están en `p02:88EF`: los proyectiles contra los
actores, Snake contra los actores, las fichas y las salas que hieren, las
puertas y los objetos.

### Los textos

159 textos (`p12:A37D`) con 92 trozos compartidos (`p12:B8A7`): un byte de
0xA1 en adelante mete un trozo. La ventana va por pasos (`p00:5D03`) y
escribe una letra cada 4 cuadros con su sonido.

### Los nombres

Los nombres y los comentarios automáticos salen de `tools/anotaciones.py`,
cada uno con la rutina donde se lee; `tools/anota.py` los escribe en las
notas. Los manejadores por tipo se nombran solos desde las dos tablas de
despacho, y los trampolines del banco 0 por la rutina a la que llaman.

## Código compartido con otros cartuchos de Konami

Este desensamblado se ha comparado, instrucción por instrucción, con
todos los demás de Konami de la serie. Cuenta un bloque cuando las
mismas instrucciones, al menos seis desde una etiqueta hasta su `ret`
o su salto sin condición, están en los dos cartuchos; las direcciones
no se miran, porque cambian de un cartucho a otro. De los otros 57,
**38** tienen al menos un bloque en común con este; estos son los
que más comparten:

| Cartucho | Bloques | Instrucciones | Por ejemplo (aquí = allí) |
|---|---:|---:|---|
| [Hinotori](https://antxiko.github.io/Hinotori-disassembly/es/) | 54 | 886 | `copia_logica` (p00:5011) = `lmmm` |
| [King Kong 2: Yomigaeru Densetsu](https://antxiko.github.io/KingKong2-disassembly/es/) | 54 | 853 | `copia_logica` (p00:5011) = `lmmm` |
| [Vampire Killer](https://antxiko.github.io/VampireKiller-disassembly/es/) | 40 | 672 | `copia_logica` (p00:5011) = `copia_con_operacion` |
| [Ganbare Goemon! Karakuri Dōchū](https://antxiko.github.io/GanbareGoemon-disassembly/es/) | 38 | 638 | `copia_logica` (p00:5011) = `lmmm` |
| [The Treasure of Usas](https://antxiko.github.io/TreasureOfUsas-disassembly/es/) | 35 | 572 | `copia_logica` (p00:5011) = `copia_con_operacion` |
| [The Pro Yakyuu Gekitotsu Pennant Race](https://antxiko.github.io/PennantRace-disassembly/es/) | 29 | 442 | `copia_logica` (p00:5011) |
| [Konami’s Game Master 2](https://antxiko.github.io/GameMaster2-disassembly/es/) | 26 | 428 | `copia_logica` (p00:5011) = `vdp_lmmm` |
| [Hai no Majutsushi - Mahjong 2](https://antxiko.github.io/Majutsushi-disassembly/es/) | 21 | 221 | `patrones_con_destino` (p00:4DCF) = `vuelca_lista_vram` |
| [Gekitotsu Pennant Race 2](https://antxiko.github.io/PennantRace2-disassembly/es/) | 18 | 259 | `rellena` (p00:4F91) = `borra_bloque_vram` |
| [Q\*bert](https://antxiko.github.io/Qbert-disassembly/es/) | 16 | 237 | `mezclador` (p04:64F2) = `pon_el_mezclador` |

La matriz entera, los 58 cartuchos entre sí, está en
[Las rutinas](https://antxiko.github.io/MSX-disassembly-database/es/LAS-RUTINAS.html) de la base de datos de la
serie, con el método y el programa que la mide.
