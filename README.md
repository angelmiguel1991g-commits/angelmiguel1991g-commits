# Colorin AI Studio

**Estudio de producción de animación infantil con IA para Windows.**

Colorin AI Studio organiza la producción de series, cortos y canciones por episodio. Reúne el guion, el audio, las referencias visuales, las versiones de cada toma y las notas de revisión, desde la idea inicial hasta la preparación del vídeo para su publicación.

[Funciones del estudio](#funciones-del-estudio) · [Flujo por episodio](#flujo-por-episodio) · [Guías, skills y plugins](#guías-skills-y-plugins)

## Funciones del estudio

| Área | Qué puedes hacer |
| --- | --- |
| **Dirección creativa** | Desarrollar ideas con los modos GPT y Claude. En **Fusion**, contrastar sus propuestas y guardar una síntesis. En **Planing**, revisar y aprobar un plan de mejoras del estudio. |
| **Guion y episodios** | Consultar las producciones guardadas, abrir sus documentos e importar guiones TXT compatibles al editor. Desglosar cada toma en planos con acción, diálogo y marcas de sincronización labial. |
| **Personajes y escenarios** | Guardar descripciones, imágenes, fondos y variantes aprobadas. Reutilizar esas referencias para mantener vestuario, proporciones e iluminación entre tomas. |
| **Storyboard y animatic** | Ordenar planos y preparar su previsualización con imágenes clave y audio. Comprobar duración, miradas y transiciones antes de animar. |
| **Voces, canciones y lip sync** | Importar audio, marcar quién habla o canta y dividir la pista en tomas. Preparar la sincronización labial por personaje y combinar voz, música, ambientes y efectos. |
| **Generación y versiones** | Preparar referencias y prompts por plano para Pavo AI. Importar resultados en el estudio, comparar alternativas y elegir la toma que pasa a montaje. |
| **Biblioteca multimedia** | Buscar e importar vídeos, imágenes y sonidos en **Mis videos**. Reutilizar materiales de producción, como ambientes, efectos y referencias visuales. |
| **Revisión y continuidad** | Localizar planos pendientes y añadir notas con marca de tiempo. Revisar cambios de diseño entre cortes, claridad del diálogo y adecuación al público infantil. |
| **Edición y acabado** | Preparar cortes, subtítulos y versiones para redes. Aplicar efectos y ajustes visuales, exportar vídeo y preparar material para editores externos. |
| **Canales y publicación** | Preparar título, descripción y visibilidad para YouTube. Usar el calendario y, con un canal vinculado, consultar métricas de crecimiento. |
| **Colorin Móvil** | Acceder desde un teléfono vinculado y trabajar con las mesas creativas disponibles para ese dispositivo. |
| **Historial y copias** | Recuperar versiones del proyecto desde el editor y gestionar las copias de seguridad del estudio desde Ajustes. |

## Flujo por episodio

1. **Desarrollo.** Definir la edad del público, la duración y el formato. Preparar el guion y registrar las referencias aprobadas.
2. **Preproducción.** Fijar la voz o canción definitiva y medir su duración. Revisar el ritmo con un animatic antes de generar el vídeo.
3. **Producción.** Preparar cada plano con su encuadre, acción, referencia visual y audio. Comparar las variantes en el editor y seleccionar la toma.
4. **Acabado y entrega.** Comprobar continuidad, mezcla y subtítulos. Revisar la composición en 16:9 o 9:16 y preparar el archivo para la plataforma de destino.

## Guías, skills y plugins

### Guías y herramientas de producción

| Etapa | Recurso | Uso práctico |
| --- | --- | --- |
| Organización | [Blender Studio Pipeline](https://studio.blender.org/tools/) | Estructurar secuencias, planos, materiales y revisiones. |
| Previsualización | [Story Tools de Blender Studio](https://studio.blender.org/training/story-tools/) | Dibujar storyboards con Grease Pencil y montar el animatic en el editor de vídeo. |
| Referencias con IA | [ComfyUI](https://docs.comfy.org/) | Preparar y repetir flujos de imagen y vídeo con referencias controladas. |
| Escenarios y cámaras 3D | [Cinemática en Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/cinematics-and-movie-making-in-unreal-engine) | Planificar cámaras con Sequencer y renderizar fotogramas de referencia. |
| Montaje, color y sonido | [Formación oficial de DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve/training) | Practicar edición, corrección de color y mezcla en Fairlight. |
| Control de archivos | [FFprobe](https://ffmpeg.org/ffprobe.html) | Medir duración, resolución, fotogramas por segundo y pistas de audio. |
| Subtítulos y entrega | [Ayuda de YouTube Studio](https://support.google.com/youtube/answer/2734796?hl=es) | Añadir y revisar los subtítulos del vídeo publicado. |

### Skills y plugins recomendados

| Recurso | Aplicación en el flujo |
| --- | --- |
| **ImageGen** · skill | Explorar diseños de personajes y escenarios. Preparar fotogramas clave para la revisión de arte. |
| **Canva Thumbnail Maker** · skill de Canva | Diseñar miniaturas editables a partir de fotogramas del episodio. |
| **Figma Design to Code** · skill de Figma | Implementar pantallas de Colorin a partir de diseños revisados en Figma. |
| **GitHub** · plugin de Codex | Revisar cambios, organizar incidencias y mantener la documentación del producto. |
| **Blender Kitsu** · complemento de Blender | Consultar tareas y planos de producción desde Blender cuando el equipo usa Kitsu. |

[Ejemplos de skills y plugins de OpenAI](https://github.com/openai/plugins) · [Guía de Blender Studio y Kitsu](https://studio.blender.org/tools/td-guide/introduction)
