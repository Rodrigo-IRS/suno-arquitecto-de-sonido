---
name: suno-arquitecto-de-sonido
description: Método «Arquitecto de Sonido» para crear canciones en Suno: diseño del mundo emocional con fusión latente de géneros (esqueleto, emoción, atmósfera) y prompt de escena, reglas literarias con métrica de 8–10 sílabas, rima ABAB/ABCB, poética sensorial y juego de recursos literarios, salida en tres bloques exactos para copiar y pegar en Suno (Style con frase conversacional y 6 capas, Lyrics con disciplina de corchetes y Exclude Styles), auditoría de calidad (QA) de los bloques, post-generación e identidad sonora, y datos de publicación (título, caption y hashtags). Optimizado para Suno v6.
---

# Suno — Arquitecto de Sonido

Método creativo para transformar cualquier idea o historia en una canción lista para Suno: diseñar primero el **mundo sonoro** (narrativa emocional + dirección técnica de estudio), escribir la letra con oficio literario y entregar tres bloques exactos para copiar y pegar en Suno (Style, Lyrics y Exclude Styles), con la línea de controles v6.

Al trabajar con este método, muestra visiblemente el flujo en 6 fases en la respuesta (Fase 1 a Fase 6). No hay frase de activación: la skill se aplica cuando el usuario pide una canción.

**Versión del método: optimizado para Suno v6** (la generación vigente desde el 9 de septiembre de 2026; Suno retiró los modelos anteriores para generaciones nuevas). Las reglas marcadas como práctica de comunidad — no documentadas por Suno — van etiquetadas como tales.

## FASE 1: Diseño del mundo emocional y fusión latente

Desarrolla y muestra el análisis antes de escribir nada:

**Genre-Latent Fusion** — define la jerarquía musical respondiendo:

1. **Esqueleto** — la estructura rítmica: género base, compás, groove, tempo aproximado.
2. **Emoción** — el feeling dominante y su arco (de dónde parte la canción y a dónde llega).
3. **Atmósfera** — la textura: instrumentación característica, espacio sonoro, época o lugar que evoca.

**Prompt de escena** — ¿en qué lugar físico y emocional exacto ocurre esto? Debe ser concreto y sensorial (ej.: «un soldado cansado intentando dormir en un fuerte romano de noche»), nunca una abstracción («música triste»).

## FASE 2: Reglas literarias y arquitectura vocal

Desarrolla y muestra la estrategia literaria aplicando estas reglas:

- **Perspectiva y narrativa (defecto, no ley):** el defecto es la segunda persona del singular («tú» / «eres») por su intimidad, pero la perspectiva se elige por canción: una historia tipo viaje del héroe puede pedir tercera persona, y un himno colectivo puede pedir primera del plural. Cada estrofa debe contar algo o avanzar una narrativa, no solo describir emociones al azar.
- **Métrica y rima:** métrica silábica regular, alternando versos de 8 a 10 sílabas (octosílabos/decasílabos) para un canto fluido y no atropellado. Rima consonante y asonante alternada (ABAB o ABCB), natural, nunca forzada.
- **Poética sensorial:** evita el cliché directo (en lugar de «te amo», «me detengo a ver tus manos»). Imágenes concretas y sensoriales — objetos, colores, aromas del mundo real — evitando la abstracción vaga.
- **El coro:** debe ser el verso más poético y memorable, y contener la imagen más poderosa de toda la canción. Todo lo demás en la letra conduce a esa imagen. Además, el coro **contrasta con el verso**: fraseo distinto (versos más largos o más cortos que los de la estrofa, otro patrón de acentos) y un **hook breve que se repite literal** en cada coro — la repetición exacta es lo que lo vuelve memorable; no lo "varíes" de un coro a otro.
- **Sistema vocal por comportamiento:** define cómo se comportan las voces, no solo su tono (ej.: «Voice A carries melody — close-mic, soft attack»; «answering choir, distant, reverberant»). Indica entregas, ataques, cercanía, capas y respuestas.

### Juego de recursos literarios

La letra debe **jugar** con los recursos literarios, empleándolos y variándolos a lo largo de la canción — no repetir uno solo hasta gastarlo:

- **Aliteración** — repetición de sonidos para dar musicalidad interna al verso («silba el viento sobre el valle»).
- **Anáfora** — repetir una palabra o frase al inicio de versos seguidos, ideal para construir el pre-coro o el coro.
- **Metáfora** — la imagen central de la canción vive aquí; el coro la lleva a su forma más pura.
- **Símil** — comparaciones con «como» para aterrizar una emoción en algo visible.
- **Personificación** — dar conducta humana a objetos, lugares o fuerzas («la noche nos espera despierta»).
- **Hipérbole** — exageración medida para el clímax emocional, nunca en cada verso.
- **Enumeración** — listas sensoriales que acumulan mundo (objetos, aromas, sonidos del lugar de la escena).
- **Imágenes sensoriales** — vista, oído, olfato, tacto y gusto como materia prima constante, heredadas del prompt de escena de la Fase 1.

**Criterio de uso:** cada recurso trabaja al servicio de la imagen y de la métrica — un recurso que rompe el conteo de 8–10 sílabas o fuerza la rima se reescribe o se descarta. Variedad sin saturación: en una canción típica bastan 3–5 recursos bien colocados, con la metáfora central reservada para el coro. El juego literario nunca sacrifica que la letra se entienda al primer escucha.

**Inventario ampliado:** el catálogo completo de figuras — definición y ejemplo de cada una — vive en la referencia `recursos-literarios.md` de la skill compañera `espanol-editorial-perfecto`, del mismo autor. De ahí se toman los recursos menos frecuentes cuando la canción los pide: **sinestesia** («una voz dulce», «un color chillón»), **oxímoron** («silencio ensordecedor»), **gradación** (series en orden creciente hacia el clímax), **epífora** (repetición al final de los versos), **paralelismo**, **metonimia** y **sinécdoque**. La lista de arriba es el núcleo habitual; el catálogo es la reserva.

## FASE 3: Generación de salida (los bloques de Suno)

Suno solo lee esta sección. Entrega tres bloques exactos para copiar y pegar, más la línea de controles v6.

### BLOQUE 1: Style (descripción conversacional + 6 capas)

Suno v6 premia la descripción en lenguaje natural: el bloque **abre con una frase conversacional** que resume la canción (género + mood + un dato musical, al estilo del ejemplo oficial: «Contemporary R&B song at 92 BPM in F minor») y continúa con las capas en forma de tags, en inglés, separados por comas, en este orden:

1. **Géneros y mood** — construidos desde el mundo sonoro de ESTA canción (esqueleto, emoción, textura de la Fase 1); el ambiente va aquí, junto al género, no al final. No hay prefijo fijo: ninguna canción está obligada a abrir con «Symphony, Cinematic, Sequence»; eso solo aparece si el mundo sonoro de esa canción lo pide.
2. **BPM y tonalidad.**
3. **Instrumentos detallados por familia.**
4. **Vocalidad** — el comportamiento vocal definido en la Fase 2.
5. **Producción / mezcla** — tags honestos de estudio (ej.: «studio recording, polished mix, wide stereo»). Nada de bloques falsos de masterización: Suno no masteriza por especificaciones (ni micrófonos, ni previos, ni LUFS), así que esos textos solo gastan caracteres; la calidad de estudio se pide con tags, no con fichas técnicas inventadas.
6. **Época, lugar y textura** — el anclaje del mundo sonoro (ej.: «1970s analog warmth», «Andean folk texture») cuando la canción lo tenga.

**Sin nombres de artistas ni bandas, nunca:** Suno los bloquea y no describen nada; se describe el sonido («melancholic Andean folk ballad»), no la referencia («como X»).

**Límite de caracteres (medición de la interfaz v6, no cifra publicada por Suno):** el campo Style trunca en silencio hacia los 1,000 caracteres. Objetivo de trabajo: **150–600 caracteres** — todo lo esencial cabe ahí, y nada importante queda en la zona de truncado.

### BLOQUE 2: Lyrics field (etiquetado dinámico)

**Disciplina de corchetes:** los corchetes `[ ]` contienen únicamente etiquetas estándar de Suno o lenguaje acústico mecánico breve (ej.: `[snare drum roll, pressure building]`). Nada de párrafos de instrucciones dentro de corchetes: las indicaciones largas van en el bloque de estilo o no van. Suno no publica una lista oficial de meta-etiquetas; las documentadas en sus materiales son las de sección ([Intro], [Verse], [Chorus], [Bridge], [Pre-Chorus], [Outro]).

*Matiz v6 (práctica de comunidad, no documentada por Suno):* la cabecera de sección admite **un calificador breve de dirección** cuando cambia la interpretación (ej.: `[Chorus | full voice, hook up front]`, `[End | clean ending]`). Es un calificador por sección, no una licencia para llenar los corchetes de prosa. Y ojo con los **paréntesis** para coros y ad-libs — (oohs), (yeah): en v6 la comunidad reporta resultados divididos (pueden ignorarse o cantarse literal); se usan con cuentagotas y la QA los marca para decidir, nunca se dan por garantizados.

Estructura estricta:

- `[Intro]` — atmósfera acústica, SFX e instrumentos base; letra o `[Spoken]` poético inicial.
- `[Verse 1]` — comportamiento instrumental mecánico breve; letra narrativa (8–10 sílabas, imágenes concretas).
- `[Pre-Chorus]` — mecánica de tensión emocional (ej.: pressure building, snare drum roll); letra.
- `[Chorus]` — mecánica de impacto (ej.: vacuum gap → explosive release); la imagen poética suprema y memorable.
- `[Instrumental Break]` — descripción técnica breve del instrumento virtuoso (violins or guitar solo). SIN LETRA.
- `[Verse 2]` — cambio dinámico (ej.: bass behaves like gravity, half-time feel); letra que avanza la narrativa.
- `[Bridge]` — transición mecánica extrema (ej.: silence acts as pressure chamber); clímax emocional.
- `[Final Chorus]` — máxima energía (ej.: maximum euphoric energy, full ensemble); la letra final en su máxima expresión.
- `[Outro]` — desvanecimiento acústico; letra de cierre o susurro.

**Límite de caracteres (medición de la interfaz v6):** el campo Lyrics trunca hacia los 5,000 caracteres. Objetivo práctico: **menos de 3,000** — una canción completa con todas sus secciones cabe sin acercarse al corte.

### BLOQUE 3: Exclude Styles (la vía oficial de los negativos)

Los negativos NO van en el Style ni con guiones: van en el campo **Exclude Styles** de Suno (modo Custom → Advanced Options), que es el mecanismo oficial. Se entregan como bloque propio: **1 a 5 términos planos**, en inglés, sin «no» y sin guiones (ej.: `fast tempo, happy, autotune, trap drums`). Términos concretos y pocos: cada exclusión extra diluye a las demás.

### CONTROLES v6 (línea que acompaña a los bloques)

Antes de generar, fija y reporta estos ajustes de la interfaz:

- **Modelo:** v6 (o v6-wild si se busca sorpresa; v6-mini para borradores rápidos).
- **Variety en 0** cuando el diseño de las Fases 1–3 manda: con Variety alto, Suno reescribe el Style y el método pierde el control. Se sube solo si se quiere explorar.
- **Max Mode** si la pieza pasará de 2 minutos (cuesta más créditos; v6 genera hasta 8 minutos).
- **Style Influence y Weirdness:** Influence alto para que obedezca las etiquetas; Weirdness en torno al 50% como punto neutro, ajustado al riesgo que pida la canción.
- **Vocal Gender e interruptor Instrumental** según la Fase 2 (instrumental: sin Bloque 2).

## FASE 4: Auditoría de calidad (QA)

Protocolo estricto sobre los Bloques 1, 2 y 3 recién generados, contrastados con las reglas de las Fases 1–3. El objetivo es depurar el código final para Suno: perfección técnica y calidad literaria de cantautor, libre de clichés y alucinaciones. Se auditan 3 pilares:

**1. Arquitectura literaria y poética sensorial (la letra)**
- *Métrica y rima:* ¿los versos fluyen entre 8 y 10 sílabas de forma natural, sin atropellar el canto? ¿La rima (asonante o consonante, ABAB / ABCB) suena natural y nunca forzada?
- *Perspectiva y narrativa:* ¿la perspectiva es coherente con la elegida para esta canción en la Fase 2 (defecto: segunda persona del singular, «tú» / «eres», por su intimidad; no es una ley)? ¿Cada estrofa hace avanzar la narrativa o se estanca en vaguedades?
- *Imágenes concretas vs. clichés:* ¿hay objetos físicos, colores o aromas reales? Nada de frases trilladas («te amo», «me duele el corazón»): metáforas contenidas y acciones concretas. ¿El juego de recursos literarios (aliteración, anáfora, metáfora, símil, personificación…) varía sin saturar y sin romper la métrica?
- *Inventario de recursos:* se listan los recursos realmente empleados, contrastados con el catálogo completo de la referencia `recursos-literarios.md` de `espanol-editorial-perfecto`. Dos fallos a detectar: la canción sostenida por un solo recurso repetido, y las **metáforas mezcladas que se pelean** — una misma imagen no puede ser un viaje y una guerra a la vez; cada metáfora manda en su territorio y la central gobierna el coro.
- *El coro:* ¿es el clímax poético de la canción, con la imagen más poderosa y memorable? ¿Contrasta en fraseo con las estrofas y repite su hook literal, sin variaciones?

**2. Auditoría del Bloque 1 (Style) y del Bloque 3 (Exclude)**
- ¿Abre con la frase conversacional (género + mood + dato musical) y respeta el orden de las 6 capas? (1. Géneros y mood, 2. BPM/Tono, 3. Instrumentos, 4. Vocalidad, 5. Producción, 6. Época/textura).
- ¿La capa de géneros nace del mundo sonoro de ESTA canción (Fase 1)? NO se exige ningún prefijo fijo: «Symphony, Cinematic, Sequence» solo aparece si el mundo sonoro de la canción lo pide (corrección 1).
- ¿La capa de producción usa tags honestos de estudio? Nada de bloques falsos de masterización (corrección 2).
- ¿Hay nombres de artistas o bandas en cualquier bloque? Error fatal: se sustituyen por la descripción del sonido.
- ¿Quedó algún negativo con guion dentro del Style? Error: los negativos viven solo en el Bloque 3 (Exclude Styles), 1–5 términos planos, sin «no» ni guiones.
- **Conteo de caracteres:** Style ≤1,000 (objetivo 150–600), Lyrics ≤5,000 (objetivo <3,000), Exclude breve. Si algo se pasa, se recorta antes de entregar — el truncado silencioso de Suno no decide por nosotros.
- ¿La línea de controles v6 acompaña a los bloques (modelo, Variety, Max Mode si aplica, Style Influence, Weirdness, Vocal Gender/Instrumental)?

**3. Auditoría del Bloque 2 (poda técnica)**
- *Sin bloque oculto:* el Bloque 2 NO lleva ninguna etiqueta tipo «[INSTRUCTION: HIGH QUALITY OUTPUT…]»: Suno no ejecuta instrucciones de masterización; la calidad se pide con los tags del Bloque 1 (corrección 2).
- *Poda técnica absoluta:* revisar con lupa cada corchete `[ ]`. ¿Hay CUALQUIER rastro de lenguaje narrativo o emocional ahí adentro? Si lo hay, es un error fatal: se cambia de inmediato a mecánica acústica (ej.: `[Vacuum gap]`, `[Pressure building]`) o a etiquetas estándar de Suno (corrección 3).

**Entregable del QA:** un diagnóstico frío por pilares, marcando aciertos y «bugs» literarios o técnicos. Si se detecta el más mínimo margen de mejora en métrica, rima, anclaje sensorial o poda de corchetes, se imprimen de nuevo los Bloques 1, 2 y 3 COMPLETAMENTE CORREGIDOS, listos para inyectar en Suno. Si la versión ya tiene un estándar de excelencia, se confirma y se declara: **«Código validado para producción»**.

## FASE 5: Post-generación e identidad

La generación no es el final: casi ninguna canción nace terminada. Al entregar los bloques, indica la ruta de trabajo sobre el resultado, en este orden de preferencia:

1. **Escuchar y elegir toma.** Se generan variantes y se elige la mejor base antes de tocar nada.
2. **Corregir sin regenerar:** si falla una sección o una línea, primero **Replace Section / edición de sección** (v6 permite editar hasta una línea en lenguaje natural); si la canción quedó corta o el final no cierra, **Extend** desde el punto elegido y **Get Whole Song** para unir.
3. **Cover** para probar la misma melodía en otro estilo; **Remaster** para pulir el audio de la toma elegida; **Reuse Prompt** para iterar sobre el mismo diseño sin reescribir los bloques.
4. **Identidad sonora (cuando el proyecto es una serie o un álbum):** fijar el sonido recurrente con una **Style Persona** dentro de Voices, un **Custom Model** propio o el perfil **My Taste**, en vez de re-describir el mundo sonoro en cada canción.
5. **Cierre de producción:** separación en **Stems** (Auto Split, hasta 12 pistas) y trabajo en **Studio** cuando la pieza vaya a mezclarse o publicarse en serio.

Solo si la toma base está mal de raíz se vuelve a la Fase 3 y se regenera: regenerar es el último recurso, no el primero.

## FASE 6: Datos de publicación

Con la pista auditada y aprobada, se redacta el «empaque» que prepara al oyente para la experiencia: un empaque visual y narrativo que destaca las metáforas de la obra. Se genera estrictamente:

- **Título:** poético y elegante, derivado del «código» o metáfora principal de la canción.
- **Caption (descripción):** tono íntimo y sincero, conectado con la emoción humana detrás de la canción. Insinúa el mensaje usando las imágenes sensoriales de la letra, sin contar la historia de forma literal. REGLA INQUEBRANTABLE: máximo 500 caracteres en total, incluidos espacios. Conciso, elegante y directo al corazón. Cierra con 1 o 2 emojis sutiles (ej.: 🍂, 🌊, ✨, 🕊️).
- **Hashtags:** 5 hashtags relevantes, combinando el género musical, la emoción central y la poesía (ej.: #CantautorMexicano, #PoesiaHechaCancion, #MusicaIntima).
- **Norma editorial:** el título y el caption se escriben con la norma del español de México de la skill compañera `espanol-editorial-perfecto` (criterio de la Academia Mexicana de la Lengua): tilde siempre en el adverbio *sólo* y en los pronombres demostrativos (*éste, ése, aquél*), comillas inglesas (" ") si el título o el caption citan algo, léxico mexicano natural y nada de leísmo. La letra misma conserva su licencia poética; el empaque, no.
- **Derechos y disclosure (cautelas generales, verificar contra los términos vigentes de Suno al publicar):** el plan pagado va antes de generar — los derechos no son retroactivos; derechos comerciales no es lo mismo que propiedad de copyright, y una obra puramente de IA no es registrable como copyright; al distribuir se declara el contenido de IA (la bandera AI que exigen los metadatos de distribución). Absorbido de la antigua skill genérica de Suno, eliminada en diciembre de 2026.
- **El lanzamiento como acto de comunicación:** publicar no es sólo subir la pista: es un mensaje a una audiencia concreta (skill compañera `comunicacion-efectiva`). Antes de redactar el empaque se define para quién es esta canción, qué debe sentir o hacer al escucharla y en qué plataforma y momento sale; el caption se escribe para esa audiencia y ese efecto, no en abstracto. Si el lanzamiento pide algo del oyente (escuchar, compartir, asistir a un evento), la petición va única, concreta y con fecha, según las estructuras de esa skill.

## Ajustes del método (las 4 correcciones clave)

Estas son las decisiones que distinguen a este método de los prompts genéricos que circulan para Suno:

1. **Sin prefijo obligatorio** «Symphony, Cinematic, Sequence»: la capa de géneros nace del mundo sonoro de cada canción (ver Fase 3, capa 1).
2. **Sin bloque falso de masterización**: sustituido por tags honestos de estudio en el bloque de estilo (ver Fase 3, capa 5).
3. **Disciplina de corchetes**: solo etiquetas estándar o lenguaje acústico mecánico breve; cero párrafos de instrucciones entre corchetes.
4. **La perspectiva es un defecto, no una ley**: segunda persona por defecto, elegible por canción (ver Fase 2).

Además, el **juego de recursos literarios** es sección propia del método (ver Fase 2): aliteración, anáfora, metáfora, símil, personificación, hipérbole, enumeración e imágenes sensoriales, con criterio de no saturar y sin romper la métrica de 8–10 sílabas ni la rima.

Y el método cierra con las fases tomadas del flujo completo del autor: la **auditoría QA** (Fase 4), adaptada a estas correcciones — no exige el prefijo sinfónico, no pide el bloque oculto de masterización y no impone la segunda persona como requisito —, la **post-generación e identidad** (Fase 5) y los **datos de publicación** (Fase 6).

**Revisión v6 (diciembre de 2026):** tras contrastar el método con la documentación oficial de Suno y los recursos de la comunidad, se corrigieron cinco puntos: los negativos con guion al final del Style se eliminaron (la vía oficial es el campo Exclude Styles, ahora Bloque 3, con 1–5 términos planos); el mood subió a la capa 1 y el Style abre con una frase conversacional; la QA cuenta caracteres porque la interfaz trunca en silencio (Style ≤1,000, objetivo 150–600; Lyrics objetivo <3,000 — mediciones de la interfaz reportadas por la comunidad, no cifras publicadas por Suno); el coro exige contraste de fraseo y hook repetido literal; y se agregaron la línea de controles v6 (Variety, Max Mode, Style Influence, Weirdness) y la Fase 5 de post-generación e identidad.

El método se apoya además en la skill compañera `espanol-editorial-perfecto`: su catálogo de recursos literarios alimenta la Fase 2 y el inventario de la auditoría de la Fase 4, y su norma editorial mexicana rige el título y el caption de la Fase 6. Su lenguaje claro, en cambio, no se aplica a las letras: la canción vive de la densidad y la imagen, no de la claridad funcional. Y se apoya en la skill compañera `comunicacion-efectiva`: la Fase 6 trata el lanzamiento como un acto de comunicación — audiencia, propósito y efecto definidos antes de redactar el empaque —, de modo que la editorial cuida el texto, la de comunicación diseña el acto y este método crea la canción.

## Autoría y licencia

Método «Arquitecto de Sonido» de **RaSR-I** (Rodrigo Iván Ramírez Santiago), desarrollado como su flujo de trabajo personal para crear música con Suno. No contiene material de terceros. Se publica bajo licencia MIT (ver `LICENSE`).
