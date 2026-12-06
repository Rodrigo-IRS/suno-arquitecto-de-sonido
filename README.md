# Suno — Arquitecto de Sonido

Una *skill* para agentes de IA que convierte cualquier idea o historia en una canción lista para pegar en [Suno](https://suno.com), con método: primero se diseña el **mundo sonoro** de la canción, después se escribe la letra con oficio literario, y al final se entregan los dos bloques exactos que Suno espera.

## ¿Qué es?

«Arquitecto de Sonido» es un flujo de trabajo en 5 fases:

1. **Diseño del mundo emocional** — fusión latente de géneros en tres capas (esqueleto rítmico, emoción y atmósfera) más un *prompt de escena* concreto y sensorial: dónde ocurre la canción, física y emocionalmente.
2. **Reglas literarias y arquitectura vocal** — métrica de 8–10 sílabas por verso, rima ABAB/ABCB nunca forzada, poética sensorial (imágenes concretas en vez de clichés) y un juego deliberado de recursos literarios: aliteración, anáfora, metáfora, símil, personificación, hipérbole y enumeración. La metáfora central se reserva para el coro, que debe contener la imagen más poderosa de la canción. Las voces se definen por *comportamiento* (ataque, cercanía, capas, respuestas), no solo por tono.
3. **Salida para Suno** — dos bloques para copiar y pegar:
   - **Style tags** en inglés, en 7 capas (géneros nacidos del mundo sonoro, BPM/tonalidad, instrumentos, vocalidad, producción honesta de estudio, mood y negativos al final).
   - **Lyrics field** con estructura estricta de secciones y disciplina de corchetes: solo etiquetas estándar de Suno o lenguaje acústico mecánico breve.
4. **Auditoría de calidad (QA)** — protocolo estricto sobre los dos bloques: métrica y rima verso a verso, imágenes concretas contra clichés, el coro como clímax, orden de las 7 capas y poda técnica de cada corchete. Si hay el más mínimo margen de mejora, los bloques se reimprimen corregidos; si ya están en excelencia, se declara «Código validado para producción».
5. **Datos de publicación** — el empaque de la pista: título poético derivado de la metáfora central, caption íntimo de máximo 500 caracteres y 5 hashtags de género, emoción y poesía.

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
3. El agente responde mostrando las 5 fases: diseño del mundo, reglas literarias, los dos bloques listos para pegar en Suno (**Style** y **Lyrics**), la auditoría QA de esos bloques y los datos de publicación.

También puedes usar el contenido de `SKILL.md` como instrucción de sistema o contexto en cualquier asistente de chat, sin instalar nada.

## Ejemplo breve del flujo

**Idea:** «una canción sobre un soldado cansado que intenta dormir en un fuerte romano de noche».

- **Fase 1** — Esqueleto: balada folk oscura, 6/8, ~70 BPM. Emoción: del insomnio y la vigilia al sueño como rendición. Atmósfera: cuerdas de tripa, laúd, viento nocturno, espacio de piedra.
- **Fase 2** — Perspectiva en tercera persona; la noche personificada «espera despierta»; enumeración sensorial (ceniza, cuero, hierro frío); el coro lleva la metáfora central: el sueño como un río que por fin lo cruza.
- **Fase 3** — Bloque de estilo con las 7 capas y bloque de letra con `[Verse]`, `[Chorus]`, `[Instrumental Break]`… en versos de 8–10 sílabas, listos para Suno.
- **Fase 4** — QA: métrica y rima verificadas, corchetes sin lenguaje narrativo, coro confirmado como clímax → «Código validado para producción».
- **Fase 5** — Título desde la metáfora del río que cruza al soldado, caption íntimo de menos de 500 caracteres y 5 hashtags.

## Autoría

Método creado por **RaSR-I** (Rodrigo Iván Ramírez Santiago), compositor con IA, a partir de su flujo de trabajo personal de creación musical con Suno.

## Licencia

MIT — ver [LICENSE](LICENSE). Puedes usarlo, adaptarlo y compartirlo con atribución.
