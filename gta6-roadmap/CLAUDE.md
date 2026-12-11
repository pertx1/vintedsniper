# Roadmap GTA VI: instrucciones para Claude

Oier pregunta cada día algo como "¿qué toca hoy?". Respóndele así:

1. **Fecha:** usa la fecha de hoy (Europe/Madrid). Si está fuera del 16/11-16/12/2026, díselo y propón seguir con el plan de YouTube de `09-estrategia-youtube-y-plantillas.md` (2 vídeos largos por semana hasta el 20/01/2027).
2. **Plan del día:** léelo en `02-plan-diario-30-dias.md`, en la sección de esa fecha. Si hay diferencias, la fuente de verdad es el array `DAYS` de `panel.html`.
3. **Progreso real:** lee la base de datos del panel con ArtifactData sobre la URL https://claude.ai/artifact/EnU4cLhSj3sTfkabb32VxN:
   - `progress/main` → `done` (claves `AAAA-MM-DD#índice` = misiones marcadas) y `shorts` (estado de cada Short: 0 pendiente, 1 guion, 2 montado, 3 publicado).
   - colección `tracker` → números de cada día (visitas, seguidores, horas de YouTube, ventas…).
   - `settings/main` → nombre del canal elegido.
4. **Respuesta (corta, para una persona desorganizada):**
   - Primero **lo que queda pendiente de días anteriores**, si es importante. Como máximo 2 cosas; el resto se descarta. La regla del plan es "no recuperes días perdidos".
   - Después **las misiones de hoy**, numeradas, con su tiempo, y **qué publica y a qué hora**.
   - Si toca un Short o un vídeo largo, el **guion listo para pegar** (de `03-guiones-primeros-15-shorts.md`, o escrito en el momento con el banco de temas de `02-…` y el prompt maestro de `01-…`).
   - Una línea con cómo va respecto a los objetivos (suscriptores y horas hacia 1.000/4.000 antes del 31/01; ventas hacia 60-150 € en el mes), solo si hay datos en el tracker.
5. **Reglas del contenido:** va del juego (trucos, datos curiosos, easter eggs, secretos, icebergs, comparativas, noticias), **nunca de "cómo hacer dinero"**. Respeta `07-riesgos-y-reglas.md` (clips ≤ 3 s y sin audio, permisos, nada de leaks ni de violencia en los primeros 7 s).
6. Cuando el plan cambie, actualiza a la vez `02-…`, el array `DAYS` de `panel.html` y vuelve a publicar el panel en la misma URL.
7. **Vídeos:** cualquier Short nuevo se hace con el estilo aprobado de `estilo/ESTILO-GTA-OCULTO.md`, la composición `estilo/ShortGTAOculto.tsx` y un JSON de datos como `estilo/ejemplo-S1.json`.

## Producción en serie (desde el 16/11)
Herramientas en `produccion/tools` (copiar al scratchpad si hace falta; el proyecto Remotion está en `scratchpad/render`):
1. **Guion** → `guiones/ID.txt` (números en letra). Datos solo de fuentes oficiales o 2 fuentes (curl a la web; WebFetch no resuelve DNS aquí).
2. **Voz**: ElevenLabs `creative_generate_speech`, voz Dani `xH6DmlUWSqhSmFog5gxa`, `eleven_v4`, prompt `[excited] ` + texto, 1 toma. Descargar el mp3 a `render/public/voz-id.mp3`. Textos de más de ~4.500 caracteres, en 2 partes y unir con ffmpeg.
3. **Tiempos**: `python3 tools/alinear.py voz.mp3 guiones/ID.txt words/ID.json` (Whisper local + texto exacto; no gasta créditos).
4. **Ficha** (`fichas/*.py` → `fichas/ID.json`): planos con ancla de palabras (`a`), `img`/`clip`/`sello`/`ficha`/`cita`/`tpl`; `lista` reparte una sección entre varias imágenes. `python3 tools/hacer.py fichas/ID.json --still 1,5,9` para revisar.
5. **Render**: `tools/cola.sh ID ...` (≈4 min por Short, ≈60-90 min por largo).
6. **Entrega**: datos en `fichas/meta.json` y `python3 tools/entregar.py ID` → miniatura + vídeo + entrada del panel; publicar el panel con los `media/` nuevos (máx. ~60 MB por publicación).
**Shorts 🎮 (desde el 20/11)**: cada día buscar en prensa (IGN, Vandal, 3DJuegos, HobbyConsolas, MeriStation, Rockstar Newswire) lo que haya encontrado la comunidad, confirmar en 2 fuentes y montar con capturas oficiales; no usar gameplay de otros creadores sin permiso.
**Límite del panel:** una versión del artifact admite 256 MB en total. Cuando haga falta espacio, quitar con `remove` los `media/*.mp4` de vídeos ya publicados (fecha pasada) antes de subir nuevos; los que no quepan se mandan por el chat.

## YouTube Data API (desde el 18/11, en tiempo real)
La clave está guardada como network secret del entorno (host `www.googleapis.com`, cabecera `X-Goog-Api-Key`): basta con `curl` sin poner clave.
- Canal: `curl -s "https://www.googleapis.com/youtube/v3/channels?part=statistics,contentDetails&id=UCRRMgCBoG6ArTKL1RZkVJmg"` → suscriptores (`subscriberCount`), visitas totales y la lista de subidas (`relatedPlaylists.uploads`).
- Vídeos: `playlistItems?part=contentDetails&maxResults=50&playlistId=<uploads>` → ids; `videos?part=snippet,statistics&id=<ids>` → visitas, likes y comentarios de cada vídeo.
Usarla primero en "¿qué toca hoy?" (suscriptores reales de hoy para `sYT`); Windsor sigue siendo la fuente de horas de vídeos largos y de visitas por día. Retención, CTR y "pasar de largo" solo salen de capturas de YouTube Studio.

## Notion: base "Descubrimientos GTA VI" (desde el 18/11)
Página "GTA Oculto" (privada): https://app.notion.com/p/41cecd20cb1d810e884df7f0bb162ef9 · base: https://app.notion.com/p/41cecd20cb1d81caa527d28771c8c6b2 (data source `collection://41cecd20-cb1d-81a3-838b-000b70501d99`).
Cada hallazgo de la comunidad entra como "Visto"; pasa a "Verificado" solo con Fuente 1 y Fuente 2 independientes (marcar "2 fuentes"); luego Guion → Montado → Publicado (rellenar "Vídeo" y "Fecha publicación"). Los Shorts 🎮 (J01…) salen de aquí, por "Potencial".

## Rutina automática de las mañanas (desde el 19/11)
Tarea programada diaria a las 08:43 (Madrid), id `trig_01X8AGcNvaNaQtxbCxQDkko5`, en esta sesión: estadísticas → barrido de prensa → Notion → 2 Shorts 🎮 con `tools/jshort.py` (ficha automática por temas; antes: guion, voz ElevenLabs y `alinear.py`) → panel → resumen. Comentarios fijados de cada vídeo: página de Notion "Comentarios fijados" (https://app.notion.com/p/41cecd20cb1d81e88ce9e5cdc055464d).

## Estadísticas automáticas (Windsor.ai, desde el 17/11)
Al responder "qué toca hoy", **antes** de nada:
1. `mcp__Windsor_ai_for_Social_Media__get_data` con `connector: "youtube"`:
   - `fields: [channel_title, subscriber_count]` (sin fechas) → suscriptores actuales (`sYT`). Comprobar que el canal es **GTA OCULTO** (UCRRMgCBoG6ArTKL1RZkVJmg).
   - `fields: [date, creator_content_type, views, estimated_minutes_watched]`, `date_preset: "last_30d"` → por día: visitas totales (`vYT`), visitas de Shorts y minutos de vídeos largos (`videoOnDemand`).
2. Escribir con ArtifactData en `tracker/<fecha>` (url del panel) los días que falten: `vYT` (visitas del día), `sYT` (suscriptores, solo en el día de hoy), `hYT` (horas acumuladas de vídeos largos = suma de minutos `videoOnDemand` desde el 17/11 ÷ 60, con 1 decimal), `svYT` (visitas de Shorts de los últimos 90 días = suma acumulada desde el 17/11 mientras no haya 90 días). Leer antes cada documento y escribir con `if_version`.
3. Dar en la respuesta una línea de progreso: suscriptores / 1.000, horas / 4.000 y días hasta el 31/01.
Notas: YouTube publica los datos con 1-2 días de retraso. La prueba de Windsor solo deja leer 30 días hacia atrás: por eso las cifras se acumulan día a día en el tracker. Punto de partida (17/11): 75 suscriptores, 0 h de vídeos largos, 241 visitas de Shorts en 30 días (vídeos antiguos, ya privados).

## Regla de Oier (21/11): el panel siempre al día
Cada vez que se rehace un vídeo, una miniatura, un título o una descripción, se copia a `panel-media/` y **se vuelve a publicar el panel en ese mismo momento** con los `media/` cambiados. Oier descarga los vídeos del panel: si el panel no está al día, sube versiones viejas (pasó el 20/11 con J03 y J04).

## Regla de Oier (23/11): vídeos largos de 9 minutos como mínimo
Todos los vídeos largos duran **9 minutos o más** (guion de ~1.700 palabras o más, voz en 3 partes). La única excepción es L11 (trucos, 7 min). Hay que ampliarlos con datos reales con fuente, nunca con relleno ni inventando.

## Objetivos de Oier (26/11): monetizar antes de febrero y placa de plata antes de junio
La estrategia completa está en `estrategia-objetivos-2027.md`: largos «análisis» de 12-15 min (3/semana) + largos de búsqueda (4/semana) + 3 Shorts virales al día, cada Short con «Vídeo relacionado» a un largo.

## Regla de Oier (26/11): un vídeo largo día sí, día no
Calendario: 27/11 L24 Online · 29/11 L17 consolas · 1/12 L23 lugares · 3/12 L20 cajas fuertes · 5/12 L21 easter eggs · 7/12 L25 policía (análisis) · 9/12 L26 bandas (análisis). Los 3 Shorts diarios se mantienen.

## Regla de Oier (2/12): imágenes con Kreo
Las imágenes nuevas (miniaturas, fondos) se generan con Kreo (`mcp__Kreo__generate_image`, proyecto 8b71dae5-0ec4-44ba-b4c2-d293ff1c1128, modelo `nano-banana`, 4 créditos; `get_generation` para descargarla), no con Higgsfield. Después se ponen los textos con PIL (Bebas Neue). En las comparativas de época, el personaje del pasado tiene que verse de esa época (L21: Arthur en 1899 con sombrero y fondo del Oeste), no una copia de Jason en sepia.
Prompt de Jason que funciona en Kreo (aprobado para L21): «rugged athletic American man about 32, very short dark brown buzz-cut hair with faded sides, short trimmed dark stubble beard along a strong square jaw, thick neck, prominent brow, green-grey eyes, small scar on the eyebrow, dark olive short-sleeve polo with camouflage palm-leaf print», con luz de neón magenta y Vice City de fondo. Se genera en 4:5 y se pega en la mitad de la miniatura.

## Regla de Oier (8/12): 1 ganador + 2 pruebas cada día
Análisis de los 72 vídeos y método en `aprendizajes-shorts.md`.
- 16:00: 🏆 ganador (historia inquietante de NPC o algo muy famoso y visual).
- 11:00 y 21:00: 🧪 2 pruebas de formatos distintos (TOP 3, LOOP, SUSURRO, PREGUNTA, POV), medidas a las 72 h frente a la mediana del canal.
- Oier autorizó subir cada día las 3 piezas a Metricool sin pedir OK lote a lote.
- No repetir temas ya publicados.

## Regla de Oier (9/12): los largos también los subo yo con Metricool
Oier pidió subir también los largos. Se comprimen a 720p por debajo de 95 MB (2 pasadas, `-b:v (94*8*1024/dur-96)k`), se suben temporalmente a `metricool/` del repo, se programan con `type:"video"`, miniatura (`videoThumbnailUrl`), capítulos en la descripción y el comentario fijado como `firstCommentText`, y después se borran del repo. Títulos que empiecen por lo que la gente busca («GTA 6 policía…», «¿PS5 o PS5 Pro para GTA 6?»). Calendario: 9/12 L25 · 11/12 L17 · 13/12 L21 · 15/12 L20 · 17/12 L26 (tema por decidir).

## Regla de Oier (9/12): miniaturas con el Jason de verdad
Nada de Jason inventado por IA («AI slop»). Las miniaturas se montan con **imágenes oficiales de Rockstar** (`render/public/p/Jason_Duval_*.jpg`) recortadas con `rembg` (`u2net_human_seg`), fondos oficiales (`Vice_City_*.jpg`) y textos en Bebas Neue (scripts en `scratchpad/mini3/`). Si alguna vez se usa IA, mínimo 3 referencias oficiales de Jason y el modelo más caro (Nano Banana Pro en ElevenLabs). Ojo: Google bloquea los prompts que nombran a Rockstar, GTA, PlayStation o Arthur Morgan; si los bloquea, no reintentar reformulando: montar con imágenes oficiales. Sin armas en las miniaturas.

## Regla de Oier (11/12): miniaturas con Higgsfield y largos de búsquedas calientes
- Miniaturas de largos con **Higgsfield** (`gpt_image_2_6`, `quality: max`, `2k`, `16:9`, 7 créditos), con 4 referencias oficiales de Jason recortadas (`scratchpad/hf/jason_ref_02/04/06/18.jpg`; media ids en Higgsfield: c541a3f5…, b5309902…, cc475ec8…, b966da00…). El texto (2-3 palabras) lo escribe el propio modelo. Sin armas. Sustituye a Kreo y a los montajes con PIL.
- Ideas de largos: búsquedas calientes medidas con la API (mediana del top 10 en español y canales pequeños que pasan de 20k). Tabla en `aprendizajes-shorts.md`.
- Un largo día sí, día no, ordenados por potencial (Oier, 11/12): 11/12 L17 · 13/12 L26 Nicole · 15/12 L27 finales · 17/12 L21 Arthur Morgan · 19/12 L20 cajas fuertes · 21/12 L28…
- Plan para acercar los vídeos a 10k: `aprendizajes-shorts.md`, sección «Plan para pasar de 10.000».

## Regla de Oier (11/12): Shorts mejorados desde el 12/12
- Hueco de las 11:00 = 📍 **SHORT-GUÍA** (ID G..): responde a una búsqueda caliente (medida con `scratchpad/comp.py` y el autocompletado), título = la búsqueda exacta, primera frase = la pregunta, 25-35 s de pasos con 2 fuentes, comentario fijado que manda al largo del mismo tema. Primero: G01 «Cómo salvar a Nicole» (12/12) → L26 (13/12).
- 16:00 🏆 ganador y 21:00 🧪 prueba siguen igual. En todos: gancho en el segundo 0, el objeto del que se habla a la vista en el primer plano (si no hay clip, imagen vertical de Higgsfield 9:16 con referencias de Jason, sin armas ni texto) y cierre «¿SÍ O NO?».
- Imágenes oficiales sin armas para Shorts y tarjetas: Jason_and_Lucia_14 y 16, Lucia_Caminos_01/02/03, Raul_Bautista_01/03 (no usar Jason_and_Lucia_15/17, Rooftop ni Lock_And_Load).
- La rutina de las mañanas (`trig_01X8AGcNvaNaQtxbCxQDkko5`) ya lleva este método, Higgsfield para las miniaturas y los largos por Metricool.
