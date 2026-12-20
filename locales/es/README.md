🌐 [English](../../README.md) · [简体中文](../zh/README.md) · **Español** · [हिन्दी](../hi/README.md) · [Français](../fr/README.md)

# awesome_novel_writing

**Colección de proyectos de escritura de novelas con IA, agentes de ficción larga, skills de escritura, revisión de estilo y adaptación de guiones.**

Curated AI novel-writing apps, long-form fiction agents, writing skills, revision tools, and screenplay workflows — with evidence-linked descriptions and reproducible GitHub maintenance rankings.

Desde la idea, la ambientación y el esquema hasta los capítulos, la comprobación de continuidad, la revisión y la adaptación: busca la herramienta según la fase real de creación. El foco de la selección son proyectos cuya implementación puede revisarse en GitHub, y se señalan expresamente las licencias pendientes de verificación y las condiciones adicionales.

[Categorías](#categorías) · [Tabla de proyectos](docs/projects.md) · [Vistas de ranking](docs/rankings.md) · [Metodología](docs/methodology.md) · [Registro de búsqueda](docs/research.md) · [Contribuir](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Idea / mundo / personajes] --> B[Esquema / plan de capítulos]
    B --> C[Escritura de capítulos]
    C --> D[Hechos / presagios / continuidad]
    D --> E[Revisión de estilo / lectura humana]
    E --> C
    E --> F[Adaptación de guion / narración audiovisual]
```

El diagrama traza una ruta de selección; cada proyecto cubre un alcance distinto. La primera versión es un punto de partida curado y no afirma agotar todos los proyectos; las estrellas y la actividad de desarrollo no equivalen a la calidad de las obras.

## Ir a una categoría

[Aplicaciones de escritura de novelas y entornos de creación](#aplicaciones-de-escritura-de-novelas-y-entornos-de-creación) · [Agentes de escritura automática y motores de creación](#agentes-de-escritura-automática-y-motores-de-creación) · [Skills y marcos de método para novela larga](#skills-y-marcos-de-método-para-novela-larga) · [Extracción de estilo y modelado de voz](#extracción-de-estilo-y-modelado-de-voz) · [Revisión de estilo, desplantillado y control de calidad](#revisión-de-estilo-desplantillado-y-control-de-calidad) · [Guiones, adaptación de drama corto y narración audiovisual](#guiones-adaptación-de-drama-corto-y-narración-audiovisual) · [Herramientas de evaluación de escritura creativa](#herramientas-de-evaluación-de-escritura-creativa)

## Inclusiones actuales

**61 proyectos, que cubren los 14 proyectos de referencia deduplicados.** Verificación funcional: 2026-12-20; instantánea de métricas: `2026-12-20T12:04:07+00:00` (UTC).

Dentro de cada categoría se agrupa primero por estado de mantenimiento y luego se ordena combinando estrellas (40%), actividad de commits a 90 días (35%) y último commit de la rama predeterminada (25%). Los proyectos archivados van al final. **La puntuación de mantenimiento no mide la calidad de la novela, el nivel literario ni la tasa de éxito de generar un libro completo con un clic.**

## Categorías

`★` marca los proyectos de referencia aportados por el usuario. Cada entrada tiene una sola categoría principal; software, skills, marcos de método y herramientas de evaluación se comparan por separado. Las descripciones de funciones provienen de la documentación pública; no se instaló ni ejecutó ningún proyecto de terceros.

| Categoría | Cantidad | Proyectos mejor posicionados |
| --- | --- | --- |
| Aplicaciones de escritura de novelas y entornos de creación | 18 | Biz Novel Studio, Shutong Pagekin, StoryForge |
| Agentes de escritura automática y motores de creación | 7 | InkOS, Openwrite, Fibb |
| Skills y marcos de método para novela larga | 10 | Oh Story, chinese-novelist, webnovel-writer-opencode |
| Extracción de estilo y modelado de voz | 6 | xin-skills Bloqueo de Estilo, Writing Voice Skill, WriterDNA |
| Revisión de estilo, desplantillado y control de calidad | 12 | DeepSeek Harness Prose Standard, Humanizer, avoid-ai-writing |
| Guiones, adaptación de drama corto y narración audiovisual | 7 | drama-skills, shuohao-skills, Story Architect (starc) |
| Herramientas de evaluación de escritura creativa | 1 | Longform Writing Bench |

### Aplicaciones de escritura de novelas y entornos de creación

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Biz Novel Studio](https://github.com/ExplosiveCoderflome/AI-Novel-Writing-Assistant) ★ · Atención de licencia | Organiza la producción de una novela completa alrededor del mundo, los personajes, la escritura capítulo a capítulo y la comprobación. | Escritorio / entorno autoalojado | 3,767 | 1,145 | 2026-12-19 | 88.4 | AGPL-3.0 + condiciones comerciales adicionales |
| [Shutong Pagekin](https://github.com/EthanYoQ/Pagekin) ★ | Entorno de creación para novela larga que va de la ambientación y el plan de capítulos al texto, la lectura crítica y la revisión. | Aplicación de escritorio | 3,439 | 7,816 | 2026-12-20 | 88.2 | GPL-3.0 |
| [StoryForge](https://github.com/yuanbw2025/storyforge) | Herramienta de narración local-first que abarca la creación de novelas, la adaptación de historias y la experiencia interactiva. | Entorno de creación | 1,109 | 5,283 | 2026-12-20 | 84.4 | MIT |
| [Reveric](https://github.com/looplj/reveric) ★ · Atención de licencia | Entorno de creación de escritorio que enlaza novela larga, adaptación de guion, guion gráfico, mesa de dirección 3D y edición mediante agentes. | Entorno de creación de escritorio local-first | 1,212 | 440 | 2026-12-20 | 83.9 | AGPL-3.0 + requisito de atribución de la Sección 7 |
| [novelWriter](https://github.com/saga-soft/novelWriter) | Editor local en texto plano para novelas largas que combina sintaxis tipo Markdown y etiquetas ligeras de metadatos para organizar escenas y referencias cruzadas. | App de escritorio (texto plano tipo Markdown) | 3,289 | 502 | 2026-12-01 | 83.5 | GPL-3.0 |
| [NeuroBook](https://github.com/notnotype/neuro-book) | Organiza la escritura de novela larga con editor, archivo de proyecto y herramientas extensibles. | IDE de creación / versión previa | 863 | 12,269 | 2026-12-15 | 82.2 | AGPL-3.0 |
| [Goink](https://github.com/sigpanic/goink) | Sistema de escritura que une decisiones de redacción del agente, memoria estructurada y comprobación de estado después de escribir. | Aplicación de escritorio | 572 | 363 | 2026-12-14 | 78.7 | AGPL-3.0 |
| [Denova](https://github.com/alfredxw/denova) ★ | Reúne en un mismo espacio de trabajo novelas, historias interactivas, bases de referencia y herramientas de agente. | Plataforma de creación | 1,105 | 256 | 2026-12-11 | 78.1 | Apache-2.0 |
| [OpenFic](https://github.com/syrizelink/OpenFic) | Coficción de novela larga mediante ambientación, personajes y flujos de prompts / agentes personalizables. | Aplicación multiplataforma | 1,349 | 97 | 2026-12-19 | 75.6 | Apache-2.0 |
| [Yichuang easy-writing](https://github.com/yilujian/easy-writing) ★ | Edición local de capítulos, estadísticas de escritura, asistencia de creación con IA y gestión de obras. | Aplicación de escritorio | 1,050 | 15 | 2026-12-08 | 61.6 | AGPL-3.0 |
| [Novel Studio](https://github.com/bbaz123/novel-studio) | Editor combinado con ambientación de la historia, estado de personajes, gestión de presagios y control de continuidad. | Entorno web local | 10 | 130 | 2026-12-20 | 60.7 | MIT |
| [AI Novel Generator](https://github.com/YILING0013/AI_NovelGenerator) | Mantiene personajes, relaciones, plan argumental y prosa dentro del proyecto; genera candidatos que una persona revisa antes de guardar. | Entorno local | 6,686 | 5 | 2026-11-05 | 55.8 | AGPL-3.0 |
| [Vela](https://github.com/heider-x/vela) | Combina esquema, primer borrador, reescritura y revisión con una base de referencia local mediante RAG. | IDE de escritorio | 593 | 10 | 2026-10-19 | 48.2 | GPL-3.0 |
| [NovelClaw](https://github.com/iLearn-Lab/NovelClaw) | Organiza la creación de larga duración con borradores por capítulo, ejecuciones inspeccionables, revisión crítica y memoria editable. | Entorno autoalojado | 380 | 3 | 2026-10-12 | 40.0 | MIT |
| [51mazi](https://github.com/xiaoshengxianjun/51mazi) | Editor de novelas y asistente de creación con escritura por IA y recursos de material creativo. | Aplicación de escritorio | 519 | 0 | 2026-08-31 | 29.0 | MIT |
| [Qingzhu ai-novelist](https://github.com/FlickeringLamp/ai-novelist) | Explora la coescritura de texto con IA mediante llamadas a herramientas y intervención humana en el bucle. | Herramienta de creación de escritorio | 227 | 0 | 2026-07-25 | 23.7 | MIT |
| [xnovelist](https://github.com/giapnguyen74/xnovelist) | Organiza el manuscrito en local dentro del navegador, con asistencia de escritura por IA usando el modelo que elijas. | Aplicación local en el navegador | 13 | 0 | 2026-06-08 | 12.0 | MIT |
| [Agnes Creative OS](https://github.com/MXD706/agnes) · Atención de licencia | Entorno de novelas que cubre mundo, personajes, trama, capítulos, revisión y memoria de larga duración. | Entorno local | 3 | 0 | 2026-05-27 | 7.3 | Pendiente de verificación |

### Agentes de escritura automática y motores de creación

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [InkOS](https://github.com/Narcooo/inkos) ★ | Sistema de agente creativo que admite planificar la historia, escribir, revisar críticamente y reescribir. | Agente de creación / entorno | 11,824 | 103 | 2026-12-13 | 81.8 | AGPL-3.0 |
| [Openwrite](https://github.com/LiPu-jpg/Openwrite) | Organiza la creación de novelas, el tratamiento del estilo y la revisión de contenido mediante flujos de IA. | Motor de creación | 1,122 | 164 | 2026-11-27 | 72.4 | Apache-2.0 |
| [Fibb](https://github.com/Ckokoski/Fibb) | Agente autónomo local-first para autores de ficción y no ficción que encadena investigación, escaleta, borrador, revisión, maquetación y lanzamiento con claves propias. | Agente autónomo de escritura local-first | 142 | 73 | 2026-11-02 | 56.1 | MIT |
| [novel-harness / Storyteller](https://github.com/Dankular/Storyteller) · Atención de licencia | Apoya la escritura por capítulos de novela larga con ambientación, puntos de trama, registro de presagios y bitácora de continuidad. | Harness de escritura | 0 | 0 | 2026-09-12 | 8.3 | Pendiente de verificación |
| [Novelist Agent](https://github.com/AxolDad/novelist) · Atención de licencia | Mantiene personajes, trama y tono de una novela larga con memoria en base de datos y múltiples mecanismos de revisión. | Sistema de agentes / alfa | 2 | 0 | 2026-01-06 | 4.3 | Pendiente de verificación |
| [Long-Novel-GPT](https://github.com/MaoXiaoYuZ/Long-Novel-GPT) · Atención de licencia | Estructura la generación de novela larga por expansión escalonada: esquema, capítulos y prosa. | Generador de novela larga / agente | 1,263 | 0 | 2025-11-05 | 25.1 | Pendiente de verificación |
| [Kimi Writing Agent](https://github.com/Doriandarko/kimi-writer) · Atención de licencia | Usa un modelo para planificar, escribir, gestionar archivos y reanudar la novela larga desde resúmenes de contexto. | CLI / agente | 599 | 0 | 2025-11-08 | 22.5 | MIT + cláusula de atribución comercial |

### Skills y marcos de método para novela larga

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Oh Story](https://github.com/zenstory-ai/oh-story-claudecode) | Flujo de skills que cubre el estudio de la web-novela, el análisis de obras, la escritura larga y corta y la revisión. | Paquete de skills para agente | 9,585 | 143 | 2026-12-19 | 84.6 | MIT |
| [chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill) ★ | Asiste la creación de novelas en chino con preguntas guiadas, memoria de creación y restricciones por capítulo. | Skill de agente | 6,566 | 56 | 2026-12-19 | 77.9 | MIT |
| [webnovel-writer-opencode](https://github.com/lujih/webnovel-writer-opencode) | Adapta el flujo de web-novela larga a OpenCode y añade capacidades de gestión de la escritura. | Puerto / extensión de OpenCode | 232 | 262 | 2026-12-18 | 74.8 | GPL-3.0 |
| [webnovel-writer](https://github.com/lingfengQAQ/webnovel-writer) | Apoya la serialización de web-novels con planificación por capas, estado de la historia y recuperación de contexto. | Complemento / skill de agente | 8,240 | 26 | 2026-12-19 | 74.6 | GPL-3.0 |
| [Oh Story DSH](https://github.com/zenstory-ai/oh-story-dsh) | Complemento narrativo para DeepSeek Harness con cuatro mesas visuales para novela web, microdramas, juegos interactivos y resúmenes de vídeo. | Complemento visual (DeepSeek Harness) | 921 | 50 | 2026-12-18 | 70.3 | MIT |
| [QianBi-Novel](https://github.com/GLFzr/QianBi-Novel) | Mesa local BYOK de coescritura de novela web que combina biblia del mundo indexada, compuertas deterministas por regex y revisión en tres capas. | Mesa de coescritura con compuertas (Escritorio) | 55 | 160 | 2026-11-23 | 61.2 | MIT |
| [FuFu Novel Writing Assistant](https://github.com/usagifufu/FuFu-Novel-Writing) · Atención de licencia | Proceso de novela larga que organiza investigación, mundo, esquema, presagios, capítulos y corrección. | Paquete de skills WorkBuddy | 5 | 8 | 2026-10-19 | 31.1 | Pendiente de verificación |
| [novel-writing-framework](https://github.com/LAY-lgtm/novel-writing-framework) ★ | Convierte esquema, escritura capítulo a capítulo, autochequeo y adaptación a plataformas en un método de escritura sistematizado. | Metodología / skill de agente | 286 | 0 | 2026-05-31 | 22.3 | MIT |
| [long-novel-writer](https://github.com/jiaw-Zh/long-novel-writer) · Atención de licencia | Gestiona seriales de larga duración en torno a resúmenes por capas y un registro de hechos de la historia. | Skill de novela larga | 95 | 0 | 2026-05-15 | 18.0 | Pendiente de verificación |
| [Novel Writer Skill](https://github.com/xin-yi33/-novel-writer-skill) | Skill de creación de novela web desde escaleta hasta publicación, con guía integrada de calidad narrativa china en 8 dimensiones (estructura en 4 actos, subtexto y ritmo). | Paquete Skill | 3 | 0 | 2026-09-18 | 13.7 | MIT |

### Extracción de estilo y modelado de voz

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [xin-skills Bloqueo de Estilo](https://github.com/oscar-wang-xin/xin-skills) | Extrae especificaciones estilísticas en diez dimensiones y métricas estadísticas de prosa hacia Skills ejecutables, con 139 paquetes de estilo literario. | Paquete de Skills | 56 | 28 | 2026-11-27 | 52.4 | MIT |
| [Writing Voice Skill](https://github.com/shannhk/writing-voice-skill) · Atención de licencia | Extrae el ADN de voz de escritura mediante 6 capas de análisis cognitivo (patrones superficiales, arquitectura psicológica, ritmo y sintaxis) en perfiles JSON e informes. | Skill | 29 | 1 | 2026-11-20 | 33.6 | Sin verificar |
| [WriterDNA](https://github.com/liangjfblue/writer-dna) · Atención de licencia | Destilador de estilo de doble vía (personalidad y técnica) que crea una base de conocimiento trazable y compila una Skill de escritura con corrección en tiempo de ejecución. | Destilador de Skill | 121 | 0 | 2026-04-13 | 18.2 | Sin verificar |
| [Style Alchemy](https://github.com/snowmays/style-alchemy) | Normaliza muestras de texto y destila cinco dimensiones universales junto a variantes de canal en un informe, un style_profile.yaml y una Skill write-as generada. | Paquete Skill | 50 | 0 | 2026-05-15 | 15.8 | MIT |
| [ai-novel-workspace](https://github.com/cminn10/ai-novel-workspace) | Espacio de trabajo independiente para novela con IA que analiza estilos en 9 dimensiones generales y 7 propias del chino, junto con reglas en 4 niveles y verificación de coherencia. | Espacio de trabajo y Skill | 12 | 0 | 2026-02-25 | 9.8 | MIT |
| [style-extract-skill](https://github.com/atifmanzoorali/style-extract-skill) · Atención de licencia | Extractor de voz de escritura sin muestras que emplea una entrevista de 15 preguntas en 5 bloques para generar reglas de tono accionables y lista explícita de prohibiciones. | Skill | 0 | 0 | 2026-05-13 | 2.1 | Sin verificar |

### Revisión de estilo, desplantillado y control de calidad

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [DeepSeek Harness Prose Standard](https://github.com/deepseek-ai/deepseek-harness) | Skill oficial `dsh-prose-standard` de DeepSeek dentro del repositorio deepseek-harness: un estándar editorial y flujo de revisión para documentación del repo, JSDoc/comentarios de código, notas de pruebas, README, Agent Notes, prompts y textos de UI que conserva toda proposición contractual y elimina transcripciones de razonamiento, repetición y decoración. | Skill de agente de norma de prosa a nivel de repositorio | 297,794 | 12,573 | 2026-12-17 | 99.2 | MIT |
| [Humanizer](https://github.com/blader/humanizer) | Revisa y reescribe texto a partir de los rasgos frecuentes de la escritura de IA. | Skill de pulido en inglés | 82,675 | 86 | 2026-12-19 | 89.3 | MIT |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ★ | Diagnostica y reescribe el estilo de IA plantificado, con modos de solo detección y de edición en el sitio. | Skill de agente / verificador | 6,836 | 346 | 2026-12-19 | 88.3 | MIT |
| [Humanize KR (im-not-ai)](https://github.com/epoko77-ai/im-not-ai) | Skill CLI para coreano que detecta y reescribe estilo traducido y paralelismos mecánicos en 10 categorías y 85 subpatrones sin alterar hechos ni cifras. | Skill CLI de humanización en coreano | 7,143 | 194 | 2026-12-15 | 84.2 | MIT |
| [Sepia](https://github.com/Nanako0129/sepia) ★ | Repara primero la estructura narrativa de la novela y luego pasa a la frase; otras tipologías aplican reglas según el contexto. | Skill de agente | 4,121 | 119 | 2026-12-05 | 77.1 | MIT |
| [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | Skill de agente que hace que los LLM escriban documentación y respuestas en inglés controlado ASD-STE100: frases cortas, voz activa, un significado por palabra; por defecto legible y estricto si se pide. | Skill de escritura en inglés controlado | 4,912 | 46 | 2026-12-15 | 74.8 | MIT |
| [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | Skill de reescritura para chino simplificado que limpia clichés mecánicos y calcos de traducción manteniendo intactos los hechos, el tono y la voz del autor. | Skill de reescritura en chino simplificado | 1,165 | 20 | 2026-12-19 | 66.4 | MIT |
| [STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer) | Reescritura en dos pasadas: primero elimina los 26 rasgos de escritura de IA de la lista Signs of AI writing de Wikipedia y luego reconstruye las frases hacia el inglés controlado ASD-STE100. | Skill de reescritura en inglés | 1,426 | 14 | 2026-11-24 | 59.2 | MIT |
| [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Detecta y corrige, con reglas adaptadas al chino, las expresiones mecánicas y vagas típicas de la IA. | Skill de pulido en chino | 25,268 | 1 | 2026-09-23 | 48.5 | MIT |
| [maliang-deai](https://github.com/Deng-m1/maliang-deai) | Escáner local de patrones de escritura IA y verificador de anclas Fact-Lock en 5 dominios (incluido aislamiento de diálogos en ficción), con CLI en Python, Agent Skill y servidor MCP independiente. | Skill de agente / CLI / servidor MCP | 0 | 8 | 2026-12-20 | 37.3 | MIT |
| [qifeng-writing](https://github.com/Yuriloll/qifeng-writing) ★ | Diagnostica hechos, estructura, narración y lenguaje de hilos y artículos en chino. | Skill de escritura en chino | 42 | 0 | 2026-08-31 | 20.3 | MIT |
| [llmlint](https://github.com/notnotype/llmlint) | Escanea rastros de escritura con reglas y ofrece problemas localizables para la revisión. | Verificador de reglas de texto | 13 | 0 | 2026-08-15 | 15.2 | AGPL-3.0 |

### Guiones, adaptación de drama corto y narración audiovisual

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | Organiza el desarrollo de historias de drama corto, libretos, assets y guiones gráficos. | Paquete de skills de drama corto | 6,029 | 136 | 2026-12-18 | 82.4 | MIT |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) ★ | Siete skills de producción de drama corto: planes de adaptación (novel-outline), biblia de personajes (novel-characters), biblia de decorados y utilería (novel-art), libretos (novel-script), blocking de apertura (novel-staging) y guiones gráficos (novel-storyboard), además de character-refs, independiente, que genera de verdad las imágenes de referencia de los personajes. | Paquete de skills de producción de drama corto | 7,830 | 45 | 2026-12-16 | 76.5 | Apache-2.0 |
| [Story Architect (starc)](https://github.com/story-apps/starc) | Entorno profesional C++/Qt del equipo de KIT Scenarist para guiones, novelas y obras teatrales, con planificación visual e intercambio Fountain y Final Draft. | App de escritorio multiplataforma para guion y novela | 448 | 137 | 2026-12-19 | 73.7 | GPL-3.0 |
| [screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | Colección de 27 skills compatibles con agentskills.io para guion cinematográfico, series de televisión y dramaturgia utilizables en Claude Code y OpenAI Codex. | Skills de agente para guion y dramaturgia | 2,382 | 8 | 2026-11-24 | 58.1 | MIT |
| [juben / ai-juben](https://github.com/VanGong1999/juben) ★ | Asiste la planificación audiovisual, la escritura de guiones y su evaluación mediante un flujo de agentes profesionales. | Plataforma de agentes de guion | 204 | 9 | 2026-12-16 | 55.3 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) ★ | Guía a un agente para usar la CLI y producir vídeos de comentario audiovisual. | Skill complementaria de CLI | 3,521 | 0 | 2026-07-05 | 32.2 | MIT |
| [ai-short-drama](https://github.com/Hao0321/ai-short-drama) | Skills de diseño argumental y escritura de libretos para drama corto con IA. | Skill de guionista | 93 | 0 | 2026-08-13 | 21.7 | MIT |

### Herramientas de evaluación de escritura creativa

| Proyecto | Para qué sirve | Forma | Stars | Commits 90 días | Último commit UTC | Puntuación de mantenimiento | Licencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Longform Writing Bench](https://github.com/EQ-bench/longform-writing-bench) · Atención de licencia | Evalúa la planificación creativa, la revisión y la generación de relatos de extensión corta y media por parte de los modelos. | Investigación / herramienta de evaluación | 51 | 0 | 2025-10-26 | 14.0 | Pendiente de verificación |

## Cómo elegir

- Si quieres abrir un programa y ponerte a escribir: mira los entornos de creación de novelas y compara la experiencia de edición y revisión, la configuración de modelos y las formas de copia de seguridad.
- Si quieres convertir la escritura por capítulos en un flujo repetible: mira los agentes de creación y las skills de novela larga; revisa primero el estado de la historia, los presagios y los mecanismos de revisión.
- Si ya tienes el texto y necesitas reescribirlo: mira las herramientas de revisión como Sepia y avoid-ai-writing; las reglas para artículos generales no siempre valen para ficción.
- Si quieres adaptar una novela a drama corto: mira la categoría de guiones y adaptación; la narración audiovisual no equivale a un guion original.

Las fronteras y fuentes más detalladas están en [la tabla de proyectos](docs/projects.md); las fases de creación y las categorías, en [el criterio de clasificación](docs/taxonomy.md).

## Rankings, datos y mantenimiento

- [Vistas combinada / Estrellas / Actividad / Último commit](docs/rankings.md)
- [Fórmula de ranking y sus limitaciones](docs/methodology.md)
- [Proceso de búsqueda, cambios de nombre y mapeo de semillas](docs/research.md)
- [JSON de datos](../../data/projects.json) · [JSON de métricas](../../data/metrics.json) · [CSV del ranking](../../data/rankings.csv)
- [Guía de contribución](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py   # requiere sesión de gh o GH_TOKEN
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

GitHub Actions refresca a diario las métricas y el ranking de los repositorios incluidos. Los nuevos proyectos, categorías, funciones y juicios de licencia se actualizan tras verificación manual. Si una consulta a la API queda incompleta, se conserva la última instantánea completa.

## Licencias y agradecimientos

La recopilación original y los scripts de este catálogo están bajo [MIT](../../LICENSE); los proyectos enlazados se rigen por sus propias licencias. El código público, la afirmación de código abierto del README y la licencia que detecta GitHub deben leerse junto con las notas adicionales de cada proyecto. Una licencia sin verificar no se registra por defecto como MIT.

La implementación del ranking y de las actualizaciones sigue el patrón de [awesome_bot](https://github.com/ZanePoe/awesome_bot). Las pistas de descubrimiento tomaron como referencia [Awesome Novel Tools](https://github.com/yutingzhao1991/awesome-novel-tools) y [Awesome Novel Skills](https://github.com/UnderleveledBuilder/awesome-novel-skills); las descripciones finales se verificaron contra los repositorios originales.

[Registro de cambios](../../record/) conserva el texto original (en chino) vigente en el momento de cada revisión, para auditar el origen y la formulación de cada decisión.
