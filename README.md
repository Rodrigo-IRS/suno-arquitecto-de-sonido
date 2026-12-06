# Suno — Arquitecto de Sonido

Una *skill* para agentes de IA que convierte cualquier idea o historia en una canción lista para pegar en [Suno](https://suno.com), con método: primero se diseña el **mundo sonoro** de la canción, después se escribe la letra con oficio literario, y al final se entregan los tres bloques exactos que Suno espera. El método está **optimizado para Suno v6**, la generación vigente desde septiembre de 2026.

## ¿Qué es?

«Arquitecto de Sonido» es un flujo de trabajo en 6 fases:

1. **Diseño del mundo emocional** — fusión latente de géneros en tres capas (esqueleto rítmico, emoción y atmósfera) más un *prompt de escena* concreto y sensorial: dónde ocurre la canción, física y emocionalmente.
2. **Reglas literarias y arquitectura vocal** — métrica de 8–10 sílabas por verso, rima ABAB/ABCB nunca forzada, poética sensorial (imágenes concretas en vez de clichés) y un juego deliberado de recursos literarios: aliteración, anáfora, metáfora, símil, personificación, hipérbole y enumeración. La metáfora central se reserva para el coro, que debe contener la imagen más poderosa de la canción. Las voces se definen por *comportamiento* (ataque, cercanía, capas, respuestas), no solo por tono.
3. **Salida para Suno** — tres bloques para copiar y pegar, más la línea de controles v6 (modelo, Variety, Max Mode, Style Influence, Weirdness):
   - **Style** en inglés: abre con una frase conversacional (género + mood + dato musical, como recomienda Suno) y sigue en 6 capas — géneros y mood nacidos del mundo sonoro, BPM/tonalidad, instrumentos, vocalidad, producción honesta de estudio, época y textura — en 150–600 caracteres.
   - **Lyrics field** con estructura estricta de secciones y disciplina de corchetes: solo etiquetas estándar de Suno o lenguaje acústico mecánico breve.
   - **Exclude Styles**: los negativos van en su campo oficial, 1–5 términos planos — nunca con guiones dentro del Style.
4. **Auditoría de calidad (QA)** — protocolo estricto sobre los tres bloques: métrica y rima verso a verso, imágenes concretas contra clichés, el coro como clímax con hook repetido literal, orden de las capas, poda técnica de cada corchete y conteo de caracteres (la interfaz de Suno trunca en silencio). Si hay el más mínimo margen de mejora, los bloques se reimprimen corregidos; si ya están en excelencia, se declara «Código validado para producción».
5. **Post-generación e identidad** — la ruta sobre el resultado: elegir toma, corregir con Replace Section o Extend antes de regenerar, Cover, Remaster, y fijar el sonido recurrente con Style Personas, Custom Models o My Taste; stems y Studio como cierre de producción.
6. **Datos de publicación** — el empaque de la pista: título poético derivado de la metáfora central, caption íntimo de máximo 500 caracteres y 5 hashtags de género, emoción y poesía, escritos con la norma del español de México.

### Las 4 correcciones que lo distinguen

- **Sin prefijo obligatorio** «Symphony, Cinematic, Sequence»: los géneros nacen del mundo sonoro de cada canción.
- **Sin bloque falso de masterización**: Suno no masteriza por fichas técnicas (micrófonos, previos, LUFS); la calidad de estudio se pide con tags honestos.
- **Corchetes disciplinados**: nada de párrafos de instrucciones dentro de `[ ]`.
- **Perspectiva narrativa como defecto, no como ley**: segunda persona por defecto, elegible según la canción.

## ¿Para quién?

Para creadores que componen con Suno (u otra IA musical con bloques de estilo y letra) y quieren letras con oficio — métrica cuidada, imágenes reales, una narrativa que avanza — en vez de prompts genéricos. Funciona especialmente bien para canciones con historia: baladas narrativas, himnos, piezas de viaje del héroe, canciones de ocasión.

## Instalación y uso

La skill es un solo archivo, `SKILL.md`, en el formato habitual de skills para agentes de IA compatibles (frontmatter YAML + instrucciones en Markdown):

1. Copia `SKILL.md` a la carpeta de skills de tu agente (por ejemplo `~/.claude/skills/suno-arquitecto-de-sonido/SKILL.md` o el directorio equivalente de tu herramienta).
2. Pide una canción con normalidad: *«Hazme una canción sobre un farero que espera a su hija en la última noche antes de que automaticen el faro»*.
3. El agente responde mostrando las 6 fases: diseño del mundo, reglas literarias, los tres bloques listos para pegar en Suno (**Style**, **Lyrics** y **Exclude Styles**) con sus controles v6, la auditoría QA de esos bloques, la ruta de post-generación y los datos de publicación.

También puedes usar el contenido de `SKILL.md` como instrucción de sistema o contexto en cualquier asistente de chat, sin instalar nada.

## Ejemplo breve del flujo

**Idea:** «una canción sobre un soldado cansado que intenta dormir en un fuerte romano de noche».

- **Fase 1** — Esqueleto: balada folk oscura, 6/8, ~70 BPM. Emoción: del insomnio y la vigilia al sueño como rendición. Atmósfera: cuerdas de tripa, laúd, viento nocturno, espacio de piedra.
- **Fase 2** — Perspectiva en tercera persona; la noche personificada «espera despierta»; enumeración sensorial (ceniza, cuero, hierro frío); el coro lleva la metáfora central: el sueño como un río que por fin lo cruza.
- **Fase 3** — Style con frase conversacional y 6 capas, bloque de letra con `[Verse]`, `[Chorus]`, `[Instrumental Break]`… en versos de 8–10 sílabas, bloque Exclude con los negativos, y controles v6 con Variety en 0.
- **Fase 4** — QA: métrica y rima verificadas, corchetes sin lenguaje narrativo, caracteres contados, coro confirmado como clímax con su hook literal → «Código validado para producción».
- **Fase 5** — Post-generación: si un verso sale mal, se corrige con Replace Section; el sonido del farero podría fijarse como Style Persona para futuras canciones.
- **Fase 6** — Título desde la metáfora del río que cruza al soldado, caption íntimo de menos de 500 caracteres y 5 hashtags.

## Autoría

Método creado por **RaSR-I** (Rodrigo Iván Ramírez Santiago), compositor con IA, a partir de su flujo de trabajo personal de creación musical con Suno.

## Licencia

MIT — ver [LICENSE](LICENSE). Puedes usarlo, adaptarlo y compartirlo con atribución.
