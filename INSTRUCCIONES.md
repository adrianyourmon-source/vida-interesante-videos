# Vida Interesante: sistema de videos automáticos

Canal: **Vida Interesante** (YouTube `interesantevida454@gmail.com`, TikTok "Vida Interesante").
Este repo guarda el motor (`engine.py`), los guiones (`guiones/`), los videos (`videos/`) y la lista de temas ya hechos (`temas_hechos.txt`).


## ⭐ FORMATO ACTUAL: videos 3D con voz neural (desde 26-11-2026)

Desde ahora **todos los videos se hacen en 3D** con `3d/engine3d.py` y la voz neural Kokoro (`em_alex`, neutral y natural). El motor 2D (`engine.py`) queda solo como respaldo si el 3D falla.

**Preparar el entorno:**
```bash
pip install moderngl kokoro-onnx soundfile piper-tts --break-system-packages -q
```
El modelo de voz (~350 MB) se descarga solo desde GitHub a `~/.cache/kokoro` la primera vez.

**Duración objetivo: 2:00 a 2:10** (unas 17-19 escenas y ~300-330 palabras). Revisar la duración al final; si sale de 1:50 a 2:20 está bien.

**Comandos:**
- Vista previa (un cuadro por escena, segundos): `python3 3d/engine3d.py --preview guiones/X.json /tmp/prev` → mirar `/tmp/prev/preview3d.jpg`. Corregir personajes cortados, textos encima de cosas importantes, utilería fuera de cuadro.
- Render (~8 min): `python3 3d/engine3d.py guiones/X.json videos/X.mp4`

**Guion 3D** (ejemplo completo: `guiones/2026-11-26-paso-dyatlov-parte-2.json`). Mismos campos que el 2D (`line`, `chip`, `big`, `emoji`, `title` en la primera y la última escena, `youtube`, `mood`) más:
- `set` (escenario): `forest_day`, `forest_night`, `snow_day`, `snow_night`, `desert`, `ocean`, `city_night`, `lab`, `red` (peligro/terror), `space`.
- `camera`: `medium` (normal), `close`, `wide`, `low` (mirando al cielo), `high` (desde arriba), `tall` (para cosas altas). En `space`: `space` o `space_far`.
- `props` (utilería 3D, lista): `{"type": ..., "x": ..., "z": ..., "s": escala}`. Tipos: `pine`, `snowpine`, `cedar` (`broken`: true), `deadtree`, `house`, `building`, `factory`, `tent` (`buried`, `torn`), `fire`, `rock`, `cactus`, `boots` (`n`), `footprints` (`n`), `orbs` (luces en el cielo, `y`, `n`), `moon` (`y`), `sun` (`y`, `r`), `ravine`, `avalanche`, `wave`, `table`, `flask`, `glow_items`, y para `space`: `earth`, `moon_planet`, `mars` (`r`, `y`, `spin`, `tilt`), `sun`, `ring`. Cada escenario ya trae decoración de fondo; `"keep_decor": false` la quita. x de -2 a 2 queda dentro de cuadro; z negativo = más al fondo.
- `stickman` (lista): `action`, `face`, `x` (0 a 1), `z`, `y` (altura, ej. trepado a un árbol), `facing`, `color` (`white`, `yellow`, `red`, `blue`, `green`, `orange`), `prop` (emoji en la mano), `say` (globo, máx. 3 palabras), `size`, `phase`, `fly`: true + `fly_at` (sale volando). En `space` el stickman se para sobre el planeta con `wx`, `wy`.
- `weather`: `snow`, `rain`, `dust`, `embers`, `none` (por defecto según el escenario).
- `shake_at`: segundo de la escena en que hay un golpe (sacude la cámara y suena un "boom"). `sfx: "boom"` solo el sonido.
- Si un tema necesita algo que no existe (un animal, un objeto), se puede agregar un tipo nuevo en `prop()` de `3d/engine3d.py` con las piezas básicas (`g.draw` con `sphere`, `cyl`, `cone`, `box`, `pyr`, `torus`), probar con la vista previa y hacer commit del cambio.
- En el texto narrado escribir los números con palabras ("mil seiscientos") para que la voz los lea bien. Nada de símbolos raros en `big` (la fuente no tiene ☢ ni similares).

## Cómo se hace un video (lo sigue la tarea programada)

0. **Leer `aprendizajes.md`** (si existe): ahí la revisión semanal anota qué funcionó en el canal y en canales parecidos. Aplicar esas conclusiones al elegir el tema, el gancho y el guion.

1. **Preparar el entorno** (ver "FORMATO ACTUAL" arriba: motor 3D + voz Kokoro `em_alex`). La voz piper `es-carlfm-x-low` de `engine.py` solo se usa si el 3D falla. No cambiar la voz salvo que el usuario lo pida.

2. **Elegir el tema.** Rotar entre las cuatro categorías, en este orden según la última línea de `temas_hechos.txt`:
   `¿Qué pasaría si...?` → `Datos curiosos` → `Misterios y terror` → `Historia oscura` → (vuelve a empezar).
   No repetir ningún tema de `temas_hechos.txt`. Temas populares y visuales, para público general (no dirigidos a niños).

3. **Investigar y verificar** con WebSearch los datos que se van a decir. Nada inventado. Las leyendas, teorías y casos sin resolver se presentan como tales ("se dice que", "según la leyenda", "una teoría dice"), y si existe una explicación oficial o científica, se dice al final. Nada de salud ni política presentado de forma engañosa.

4. **Escribir el guion** en `guiones/AAAA-MM-DD-slug.json` (copiar la estructura de `guiones/2026-11-24-paso-dyatlov.json`):
   - **Duración: la de "FORMATO ACTUAL" (2:00-2:10, 17-19 escenas, ~300-330 palabras).** (La antigua regla de 1:30 era del motor 2D y ya no aplica.) Seguir las "Reglas de retención" de abajo.
   - **Personajes stickman en TODAS las escenas** (`"stickman": [{...}]`, uno o dos por escena). Campos: `action` (`idle`, `talk`, `walk`, `run`, `run_away`, `scared`, `shiver`, `point`, `think`, `cheer`, `shrug`, `look`, `dizzy`, `sad`, `sneak`, `wave`), `face` opcional (`neutral`, `happy`, `fear`, `surprised`, `sad`, `cold`, `thinking`, `angry`, `dizzy`), `x` (0 a 1, posición horizontal; con dos personajes usar 0.35 y 0.65), `facing` (`right`/`left`), `color` (`white`, `yellow`, `red`, `blue`, `green`), `prop` (emoji que sostiene en la mano, ej. "🔦"), `say` (globo de diálogo corto, máx. 3 palabras, sin "¡" y "?" juntos), `phase` (desfase de animación si hay dos), `size` (por defecto 1.2). La acción debe ilustrar lo que dice la narración.
   - En la escena de cierre poner el stickman con `"x": 0.22, "size": 0.8` (por ejemplo `wave`) para no tapar el globo de comentarios.
   - Para que no se vea vacío: el motor agrega solo decoración en el suelo según el fondo, partículas (nieve, polvo, lluvia), barra de progreso y la marca "VIDA INTERESANTE". Se puede cambiar con `decor` (lista de 2 a 4 emojis) y `weather` (`snow`, `rain`, `dust`, `none`).
   - Escena 1 = gancho: `title` con 2 líneas cortas en mayúsculas (la segunda sale en amarillo), y una frase que enganche en 2 segundos.
   - Escenas intermedias: `chip` ("1 · ALGO"), `emoji` (1 a 3 emojis simples, sin combinaciones ZWJ), `anim` opcional (`float`, `shake`, `pulse`, `spin`, `fade_out`), `big` opcional (un número o palabra clave corta) y `line` (una o dos frases cortas).
   - Última escena = cierre: `title` con 2-3 líneas y una pregunta para comentar.
   - `bg` disponibles: `space` (con `planet`: `earth`, `moon`, `mars`, `sun` o `none`), `night` (`planet: moon` opcional), `ocean`, `underwater`, `fog` (bosque con niebla, terror), `sepia` (papel antiguo, historia), `lab` (ciencia, cuerpo humano), `fire` (peligro, guerra, terror), `desert`, `city`.
   - `mood`: `dark` para misterio/terror/historia oscura (música grave con latidos, viñeta y grano), `bright` para ciencia y datos curiosos.
   - `youtube`: `title` (máx. 100 caracteres, con emoji y `#shorts`), `description` (resumen, fuentes y hashtags), `tags`.

5. **Revisar antes de renderizar:** `python3 3d/engine3d.py --preview guiones/X.json /tmp/prev` y mirar `/tmp/prev/preview3d.jpg` (textos que no se salgan, personajes y utilería dentro de cuadro).

6. **Renderizar** con el motor 3D (ver arriba). Solo si falla, usar `python3 engine.py guiones/X.json videos/X.mp4` (2D). Debe pesar menos de 100 MB.

7. **Guardar en GitHub:** agregar el tema al final de `temas_hechos.txt` (`AAAA-MM-DD | categoría | tema`), luego `git add`, `git commit` y `git -c push.negotiate=true push origin main`.

8. **Subir a YouTube como PRIVADO** con el conector Windsor.ai (`connector: youtube`, cuenta `118909`, acción `upload_video`):
   - `video_url`: `https://raw.githubusercontent.com/adrianyourmon-source/vida-interesante-videos/main/videos/X.mp4`
   - `title`, `description`, `tags` del guion
   - `made_for_kids: false` (contenido para público general)
   - `privacy_status: "private"`. **Nunca** `public` ni `publish_at` sin que el usuario lo apruebe en el chat.

9. **Avisar al usuario** (SendUserFile con el mp4, para que también lo suba a TikTok a mano, y un mensaje con el título, el enlace de YouTube y un resumen de los datos). Pedirle que responda **"publica"** para hacerlo público (con `update_video_details`, `privacy_status: "public"`), o que lo haga él en YouTube Studio.

## Notas
- TikTok: el conector no permite subir videos, solo gestionar comentarios. El usuario los sube a mano.
- Si una descarga, el push o la subida fallan, no reintentar en bucle: avisar al usuario qué falló.


## ⭐ Reglas de retención y temas (revisión semanal del 29-11-2026; ver `aprendizajes.md`)

**Prioridad de temas** (por suscriptores ganados y retención real):
1. "¿Qué pasaría si...?" de la Tierra/espacio con una consecuencia física fuerte (Tierra deja de girar = +7 suscriptores, el mejor; Tierra 5 s = 98 % visto). Siguientes (el Sol apagado y el túnel/hoyo en la Tierra ya se hicieron en diciembre): si la Tierra fuera plana de verdad, si un asteroide como el de los dinosaurios cayera hoy, si los océanos se secaran, si la Tierra tuviera anillos como Saturno.
2. Misterios en serie con detalles concretos e inquietantes (Diátlov 1 = 79 % visto, 3 compartidos). **Pendiente: Diátlov PARTE 3** con lo que pidieron en los comentarios (la piel naranja, los ojos y la lengua que faltaban, la radiactividad en la ropa, y por qué mucha gente no cree la explicación oficial; terminar con la explicación científica de 2021).
3. "¿Qué pasaría si...?" del cuerpo humano (si no durmieras, si dejaras de comer azúcar... sin consejos de salud engañosos).
- **Evitar:** historia antigua poco conocida sin gancho visual (baile de 1518: 9 vistas) y temas abstractos (sueños: 29 vistas).

**Gancho (escena 1, primeros 2 segundos):**
- Empezar por la consecuencia más impactante, en segunda persona y con un número: "En solo 5 segundos, todo lo que no está atornillado saldría volando a mil seiscientos kilómetros por hora." Nada de saludos ni de "hoy te voy a contar".
- En una Parte 2/3, **no empezar con un resumen** ("En la primera parte te conté..."): empezar con el detalle más raro y meter el contexto en una frase corta en la escena 2. (Diátlov P2 empezó con resumen y bajó a 56 % visto.)
- El `title` de la escena 1 debe decir lo mismo que la frase hablada, con el número en amarillo.

**Ritmo (para que un video de 2:00 no pierda a la mitad):**
- Cada escena dura 5-8 s y cambia algo en pantalla (cámara, escenario, utilería o acción del stickman); no repetir la misma cámara dos escenas seguidas.
- Cada 20-25 s una "recompensa" o re-gancho: un `big` con número, un `shake_at`, o una frase tipo "pero lo peor viene ahora" / "y aquí es donde todo se vuelve extraño".
- Guardar el dato más fuerte para el último tercio y anunciarlo al principio ("y el último detalle es el más extraño").
- Cierre corto (máx. 6 s): una pregunta con dos opciones ("¿Avalancha o algo más?") y la frase final debe enlazar con la primera para que el video haga loop.

**Títulos y descripciones:**
- Fórmula que funcionó: "¿Qué pasaría si [algo enorme] [condición concreta]? 🌍⏸️" (números y condiciones concretas: "por solo 5 segundos"). Para misterios: "[Caso] PARTE N: [promesa concreta] 😨".
- Máx. 3-4 hashtags y que tengan que ver con el tema (#shorts + 2-3 del tema). No poner #espacio o #quepasariasi en un video de misterio.
- Público principal: México, Perú, Argentina, Colombia, Chile, España, EE. UU. Español neutro, sin modismos de un solo país.

## ⭐ Ajustes de la revisión del 06-12-2026 (ver `aprendizajes.md`)
- **Meta de retención según duración:** un Short de 60 s o más necesita ~70-80 % visto para que el feed lo siga empujando; los nuestros de 2:00 se quedan en ~56 %. Mientras no suba de ahí, cada escena tiene que ganarse su lugar: si una escena solo repite o da contexto, se corta. Mejor 1:40 con todo fuerte que 2:10 con relleno.
- **Estructura "gancho → recompensas → revelación":** escena 1 con la consecuencia/detalle más fuerte; luego un dato o imagen nueva cada 5-7 s (numerados en `chip`: 1, 2, 3...); la revelación prometida en el último tercio; cierre de máx. 6 s que enlace con la primera frase (loop).
- **Prueba la "pregunta abierta" en los primeros 2 s:** además del número, plantear algo que solo se resuelve al final ("pero nadie esperaba lo que pasaría en el minuto 3").
- **Títulos:** que se entiendan también como búsqueda (YouTube ya da ~2 % de vistas por búsqueda): incluir el nombre del caso o la pregunta completa ("¿Qué pasaría si el Sol se apagara?"), no solo frases misteriosas.
- **Publicar con constancia:** el canal siguió sumando vistas sin videos nuevos, pero sin publicaciones el crecimiento se frena; 1 video al día (o 3-4 por semana como mínimo) con el formato de arriba.

## ⭐ Ajustes de la revisión del 13-12-2026 (ver `aprendizajes.md`)
- **La regla del "día 2":** cada Short recibe ~1.200 vistas de prueba el primer día y se frena. Solo siguen recibiendo vistas al día siguiente los que pasan de ~73 % visto (Perú 3 cosas 73 % → +277 el día 2; Amazonia 83 % → +154; Diátlov 79 % → +680). Los de ~2:00 de esta semana se quedaron en 37-44 % y murieron el día 2 (<60 vistas). **La meta de cada guion es ≥70 % visto.**
- **Duración:** sigue vigente el objetivo de 2:00 que eligió Jhosimar, pero hay una propuesta pendiente (ver `aprendizajes.md`) de pasar a 45-60 s o alternar. Mientras tanto: si el tema no da para 2:00 con un dato nuevo cada 5-7 s, hacerlo más corto (1:20-1:40) en lugar de rellenar. El motor ya recorta las pausas entre escenas (LEAD/TAIL 0.15/0.28 s), así que el mismo guion dura ~6-8 s menos.
- **Temas de Perú y México = los que más vistas dan** (Perú es ~27 % del público y México ~22 %): "3 cosas de Perú que parecen FALSAS" 1.655 vistas y "Amazonia peruana" 1.490 son los dos con más vistas del mes. Meter 1 de cada 4 videos con ángulo local: "3 cosas de [México/Perú/Colombia/Argentina] que parecen falsas", "¿Qué pasaría si [volcán Misti / Popocatépetl] hiciera erupción?", misterios latinoamericanos (Nazca, Paititi, Ciudad Blanca de Honduras).
- **"¿Qué pasaría si...?" de espacio sigue trayendo suscriptores** (sin traje +7, Sol +5, Tierra +7): no abandonarlo.
- **No repetir temas ni subir casi duplicados:** "¿Y si todos saltaran...?" se subió dos veces y ambos quedaron en <10 vistas; "hoyo negro" también se quedó en 5. Antes de elegir tema, revisar también los títulos ya subidos al canal, no solo `temas_hechos.txt` (hay videos hechos por otra tarea y a mano que no están en este repo). Ya hechos: Luna, Tierra deja de girar, Tierra 5 s, Sol se apagara, salir al espacio sin traje, hoyo en la Tierra/túnel, dejar de tomar agua, no dormir (experimento), hoyo negro, todos saltaran, Diátlov 1 y 2, Perú 3 cosas, Amazonia, hijo del capo P1.
- **Títulos siempre con la pregunta o el tema** (nunca solo hashtags como "#curiosidades #curiosity..." ni "uwu"/"‼️‼️"): la búsqueda ya trae ~400 vistas al mes (2,3 %).
- **Temas delicados (narcotráfico, crimen real):** contarlos como historia documentada, sin glorificar a nadie ni mostrar violencia gráfica, citando fuentes.
- **Cierre con pregunta fácil de contestar** (número o elección): en "dejar de tomar agua" respondieron "7 por día más o menos"; las preguntas con respuesta corta generan comentarios.
