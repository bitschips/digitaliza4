# AGENTS.md — Normas y procedimientos del proyecto Digitalización 4.º ESO

> **Versión de estas normas:** 1.8.0  
> **Última actualización:** 03/12/2026  
> **Estado:** Documento vivo; revisar y ampliar cuando cambie el procedimiento.

## 1. Propósito y alcance

Este archivo recoge las decisiones de organización, preferencias y procedimientos para mantener y ampliar el repositorio `bitschips/digitaliza4`.

**Instrucción para asistentes, colaboradores y automatizaciones:** leer este archivo antes de crear, modificar, reorganizar o publicar contenidos. Aplicar sus reglas a todos los temas, respetando las peticiones nuevas y explícitas del profesor. Si una nueva decisión cambia estas normas, actualizar este mismo documento y su versión.

Este repositorio reúne materiales de **Digitalización**, organizados en 4 bloques y 18 temas como propuesta didáctica genérica y reutilizable. Evitar adscripciones territoriales, institucionales o normativas específicas en los materiales y utilizar únicamente el nombre de la materia en las cabeceras.

La finalidad es mantener los contenidos **editables, reutilizables y preparados para generar presentaciones**.

## 2. Principios generales

1. **El Markdown es la fuente principal de contenido**: desarrollar, revisar y actualizar cada tema en su archivo `.md`.
2. **Un único índice**: el archivo raíz `README.md` contiene los bloques y **solo los títulos de los temas**, con enlace al `.md` correspondiente cuando este exista. No duplicar allí los apartados del tema ni crear un segundo índice.
3. **Cada tema es independiente**: su contenido, sus presentaciones, sus actividades y sus ideas de vídeos están en su propia carpeta.
4. **Cambios mínimos**: no modificar temas o presentaciones no afectados por la tarea.
5. **Materiales para alumnado de 4.º ESO**: lenguaje claro, progresivo, correcto y didáctico; definiciones comprensibles, ejemplos reales y pequeñas actividades.
6. **Ampliación progresiva**: empezar con un documento útil y mejorarlo sin perder contenidos revisados anteriormente.
7. **No crear materiales duplicados ni archivos innecesarios**. No generar PDF ni una presentación general del índice, salvo petición explícita.
8. Se autoriza **GitHub Actions exclusivamente para mantener sincronizadas las presentaciones HTML/PPTX con sus temas Markdown**. No activar GitHub Pages ni servicios externos adicionales sin autorización.

## 3. Estructura del repositorio

```text
digitaliza4/
├── README.md
├── AGENTS.md                         # Normas y métodos de trabajo
└── temas/
    ├── tema-01-arquitectura-de-ordenadores/
    │   ├── tema-01.md                # Fuente del tema
    │   ├── presentaciones/
    │   │   ├── tema-01.html          # Presentación navegable
    │   │   └── tema-01-arquitectura-de-ordenadores.pptx
    │   └── actividades/
    ├── tema-02-sistemas-operativos/
    │   ├── presentaciones/
    │   └── actividades/
    └── ... hasta tema-18
```

- Actualmente existen las **18 carpetas de temas**, cada una con `presentaciones/` y `actividades/`.
- **Solo el Tema 1** tiene por ahora un archivo de contenido `tema-01.md` y presentaciones HTML/PPTX. No dar por creados los documentos de los demás temas.
- Las carpetas todavía vacías pueden contener un archivo `.gitkeep`, porque Git no registra directorios vacíos.
- Para temas nuevos, seguir el patrón `temas/tema-NN-nombre-en-minusculas-sin-acentos/tema-NN.md`.
- Los archivos auxiliares de generación, si más adelante son necesarios, deberían ser **reutilizables y comunes** a todos los temas, preferentemente en `scripts/`, en lugar de duplicar uno por tema.
- No eliminar, renombrar ni reorganizar contenido existente sin comprobar primero sus enlaces y dependencias.

## 4. Índice principal y enlaces

### README.md

- Conservar los **4 bloques curriculares y 18 títulos**.
- Cuando un tema tenga contenido, enlazar su título directamente a su Markdown, usando una ruta relativa. Ejemplo:

  `### [Tema 1. Arquitectura de ordenadores](temas/tema-01-arquitectura-de-ordenadores/tema-01.md)`

- No introducir en el índice principal descripciones largas ni listados de contenidos de cada tema.
- No enlazar temas a archivos que todavía no existan.

### Enlaces dentro del tema

Al principio de cada `tema-NN.md`, incluir el enlace **Volver al índice general** y una sección **Materiales del tema**, con enlaces diferenciados:

- **Presentación HTML — abrir en el navegador**: cuando exista, enlazar al visor HTML disponible.
- **Presentación PPTX — descargar**: cuando exista, enlazar al archivo editable.
- **Actividades**: NO se colocan en «Materiales del tema». Se enlazan exclusivamente desde el apartado «Actividades propuestas» al final del desarrollo del tema, antes de preguntas de repaso y glosario; desde ahí se abre `actividades/README.md`, con el índice y los enlaces a los enunciados completos.

Evitar enlaces redundantes como **Presentación** y **Carpeta de presentaciones** cuando llevan a la misma ubicación. Para el índice de actividades utilizar «Abrir el índice de actividades del tema», únicamente en el apartado «Actividades propuestas».

### Formato unificado de materiales y actividades (decisión del 21/11/2026)

**Aplicación obligatoria a los Temas 1, 2, 8 y a todos los temas nuevos:**

1. Al principio, en **Materiales del tema**, incluir solamente **Presentación HTML**, **Presentación PPTX** y otros recursos complementarios como los creados manualmente con **NotebookLM**. Los enlaces a recursos todavía inexistentes no se inventan; se añaden cuando estén disponibles.
2. **Nunca poner enlaces a actividades ni el índice de actividades en «Materiales del tema»**.
3. Tras el desarrollo de contenidos y **antes de las preguntas de repaso y del glosario**, incluir un apartado numerado **«Actividades propuestas»**. Ese apartado contiene un único enlace claramente visible: **[Abrir el índice de actividades del tema](actividades/README.md)**, y puede incluir descripciones breves o una lista de las actividades.
4. El índice de la carpeta **`actividades/README.md`** enumera las actividades disponibles con enlaces a cada archivo **`actividad-NN-titulo.md`**, que contiene la actividad **desarrollada completamente**, con instrucciones, ejemplos, tablas y esquemas didácticos cuando correspondan. No duplicar en el índice toda la actividad.
5. Mantener el mismo patrón al crear nuevos temas. **No mover las actividades al encabezado del tema** aunque se incorporen más. La numeración de los apartados puede variar según la extensión de cada tema.
6. Conservar los enlaces de NotebookLM que aporte el profesor sin modificarlos. Si se crea una actividad nueva, actualizar su índice y el apartado de actividades del tema si procede, sin añadirla a Materiales.
7. Cuando se modifique el contenido didáctico oficial del tema, respetar la sincronización de presentaciones HTML/PPTX según la sección 7.2; un simple cambio de enlaces o un archivo de actividad independiente no exige alterar contenido de diapositivas.

**Ejemplo de organización:**

```text
Tema N
  Materiales del tema
    Presentación HTML
    Presentación PPTX
    NotebookLM (si existe)
  Objetivos de aprendizaje
  1. ... contenidos ...
  N. Actividades propuestas
    Abrir el índice de actividades del tema -> actividades/README.md
      Actividad 1 -> actividad-01-....md (enunciado completo)
      Actividad 2 -> actividad-02-....md (enunciado completo)
  N+1. Preguntas de repaso
  N+2. Glosario
```

### Regla estricta: las actividades no generan presentaciones (23/11/2026)

**HTML y PPTX son exclusivamente presentaciones del contenido teórico del tema; los enunciados, códigos, imágenes y ejercicios desarrollados en `actividades/` no forman parte de sus diapositivas.** Añadir, corregir o eliminar una actividad **no debe activar GitHub Actions ni crear o regenerar presentaciones**.

- Guardar las actividades y sus imágenes propias dentro de `temas/tema-NN-.../actividades/` (por ejemplo, `actividades/img/`), **no en `img/` del tema**, porque esa ruta sí activa actualmente la Action.
- Cuando ya existe el enlace `actividades/README.md` desde «Actividades propuestas», **actualizar solo** `actividades/README.md` y los archivos de la actividad. **No editar `tema-NN.md`** para añadir cada actividad ni incrementar por ello la versión del tema principal.
- La sección «Actividades propuestas» de `tema-NN.md` debe limitarse al enlace al índice; los detalles y la enumeración actualizada pertenecen únicamente a `actividades/README.md`.
- La automatización de diapositivas debe **ignorar** `actividades/**` y las variaciones de la sección «Actividades propuestas» del archivo principal. La simple modificación de enlaces o metadatos no debe alterar la huella de las diapositivas.
- **Única excepción:** si el docente pide explícitamente incorporar una explicación al **contenido teórico** del tema, editar `tema-NN.md` y sincronizar ambas presentaciones por ese cambio teórico, nunca por el enunciado de la actividad.
- **Matiz técnico:** el workflow vigente escucha `temas/**/img/**` y `temas/**/tema-*.md`; guardar una imagen de actividad en `img/` o modificar `tema-NN.md` puede lanzar la Action aunque no corresponda. Evitar ambas rutas en las altas ordinarias de actividades.

### Preferencia: enlaces en pestaña nueva

**El profesor prefiere que todos los enlaces se abran en una pestaña nueva.**

- En páginas HTML propias usar `target="_blank" rel="noopener noreferrer"` para enlaces de navegación.
- **Limitación:** en el Markdown renderizado por GitHub no se puede forzar de forma fiable la apertura en una nueva pestaña. Mantener enlaces Markdown compatibles y no prometer un comportamiento que GitHub controla. Para abrirlos manualmente en nueva pestaña: Ctrl/Cmd + clic o menú del navegador.
- Comprobar los destinos y utilizar URLs públicas correctas, sin suponer que un servicio externo está disponible.

## 5. Contenido de cada tema Markdown

Crear cada tema como documento de trabajo ampliable, con estructura coherente:

1. Título, curso y estado del material.
2. Enlace de vuelta al índice y apartado **Materiales del tema**.
3. Objetivos de aprendizaje.
4. Contenidos principales desarrollados con secciones numeradas.
5. Definiciones, explicaciones breves, ejemplos reales, comparativas y esquemas cuando ayuden a comprender.
6. Actividades prácticas, preferentemente realizables en el aula.
7. Preguntas de repaso y/o autoevaluación.
8. Glosario breve de conceptos.
9. **Control de versiones al final del archivo.**

No es obligatorio que todos los temas tengan exactamente el mismo número de secciones, diapositivas o ejercicios. Mantener la estructura flexible y adaptar la profundidad al alumnado.

Cuando se aborden afirmaciones técnicas o normativas que cambian con el tiempo, verificarlas antes de publicarlas. No confundir la organización didáctica de este repositorio con el índice oficial del currículo.

### Pie de control de versiones obligatorio

Añadir siempre al final del contenido un bloque como este:

```markdown
---

## Control de versiones

- **Versión del contenido:** 1.0.0
- **Última actualización:** 19/11/2026
- **Estado:** Borrador ampliable
```

Usar fechas en formato `DD/MM/AAAA` (zona horaria de referencia: **Europe/Madrid**). Actualizar la fecha cuando se cambie el contenido didáctico.

Convención orientativa de versión `MAJOR.MINOR.PATCH`:
- **PATCH** (1.0.1): correcciones menores sin cambios sustanciales.
- **MINOR** (1.1.0): nuevos ejemplos, actividades o apartados.
- **MAJOR** (2.0.0): reorganización o revisión importante del tema.

La versión identifica una edición humana del material. No sustituye la comprobación automática de cambios.

## 6. Presentaciones: HTML y PPTX

Se mantendrán **dos versiones de cada presentación**, en `presentaciones/`:

| Formato | Finalidad | Ubicación |
|---|---|---|
| `.html` | Ver diapositivas directamente en el navegador | `presentaciones/tema-NN.html` |
| `.pptx` | Descargar, editar y presentar desde PowerPoint/LibreOffice | `presentaciones/tema-NN-nombre-del-tema.pptx` |

- Ambos formatos se crearán **a partir del contenido revisado del `.md` del tema**; no generar información incompatible o contradictoria entre ellos.
- Dar preferencia a diapositivas **claras y visuales**, con una idea principal por diapositiva, ejemplos y repaso; evitar trasladar párrafos largos sin adaptar.
- Incluir portada, desarrollo progresivo, ejemplos y alguna actividad o repaso cuando proceda.
- **Tema 1:** existe una presentación inicial de **16 diapositivas**, pero ese número no es una regla general.
- HTML: navegación anterior/siguiente, teclado, diseño adaptable a móvil y pantalla completa cuando sea posible; evitar dependencias externas innecesarias.
- PPTX: archivo editable y descargable; conservarlo en el repositorio.
- **Mostrar en cada presentación el número de versión y la fecha**; preferiblemente también en el pie o portada. En HTML añadir además metadatos legibles por máquinas (por ejemplo, `content-version`, `updated-date` y una huella del contenido). En PPTX registrar también esos datos en las propiedades del archivo cuando sea posible.
- No crear versiones PDF salvo solicitud explícita.

### Visualización HTML sin GitHub Pages

**No activar GitHub Pages por ahora.** Se ha decidido seguir con el repositorio GitHub normal:

- PPTX: enlace de GitHub para descargar.
- HTML: enlace a la versión HTML usando el visor externo `htmlpreview.github.io`, mientras funcione.

Ejemplo de visor para el Tema 1:

`https://htmlpreview.github.io/?https://github.com/bitschips/digitaliza4/blob/main/temas/tema-01-arquitectura-de-ordenadores/presentaciones/tema-01.html`

Alojar un HTML **como archivo en GitHub** no equivale a publicarlo como sitio web nativo; la vista de diapositivas se obtiene aquí mediante un visor externo. Si el visor deja de funcionar, buscar una alternativa y comentarla antes de cambiar la arquitectura.

## 7.1. Automatización incremental con GitHub Actions

**Sistema activo y comprobado:** cuando cambie el contenido de un tema, regenerar **solo las presentaciones desactualizadas**, no todo el repositorio.

- **Workflow:** `.github/workflows/actualizar-presentaciones.yml`.
- **Generador reutilizable:** `scripts/generar_presentaciones.py` (Python, `markdown`, `beautifulsoup4`, `python-pptx`).
- **Manifest por tema:** `temas/tema-NN-.../presentaciones/manifest.json`, con SHA-256, versión del contenido, fecha, versión del generador, número de diapositivas y nombres de salidas.
- **Activación:** en cada push que afecte a `temas/**/tema-*.md`, imágenes admitidas, generador, o el propio workflow; también admite ejecución manual.
- **Sin IA externa:** la Action transforma el Markdown en diapositivas por reglas predefinidas. Para una transformación editorial distinta o visuales elaborados, el profesor puede solicitar una mejora del generador o un diseño específico.
- **Última prueba:** el Tema 1 pasó automáticamente de v1.0.0 (21 diapositivas) a v1.1.0 (28 diapositivas) tras añadir el contenido de transistores.

El procedimiento que se debe conservar en las futuras revisiones es:

1. **Evento de entrada:** cambios en archivos `tema-NN.md`, recursos de los temas, plantillas o generadores; opcionalmente ejecución manual (`workflow_dispatch`).
2. **Identificar temas afectados** por las rutas modificadas. No actualizar presentaciones de temas que no hayan cambiado.
3. **Comparar una huella digital de las fuentes** de cada tema con la huella registrada en la última generación. Usar SHA-256 de contenido normalizado o un mecanismo equivalente.
4. **Evitar falsos positivos:** calcular la huella sobre el contenido pedagógico y los recursos efectivos (imágenes, plantillas, generador y configuración), excluyendo elementos que no afectan a las diapositivas, como enlaces de descarga o el propio bloque de control de versiones cuando proceda.
5. **Comprobar versiones:** registrar en los archivos generados la versión y fecha del tema. La versión debe ser coherente, pero **no depender solo del incremento manual de versión**, ya que podría olvidarse.
6. **Regenerar ambos formatos** (HTML y PPTX) únicamente para cada tema afectado y solo si es necesario. Si se modifica un generador común, regenerar los temas a los que afecte ese cambio.
7. **Validar** la generación antes de publicar: archivos existentes, formatos legibles, enlaces, número de diapositivas razonable y coincidencia con la versión de la fuente.
8. **Publicar cambios** mediante un commit únicamente si hay archivos de salida diferentes, evitando commits vacíos y bucles de GitHub Actions.
9. **Registrar los resultados** de la ejecución: temas actualizados, omitidos y fallidos. Si falla un tema, no indicar que su presentación está actualizada.
10. **No desplegar GitHub Pages** como parte de este proceso.

### Flujo de revisión y publicación: dos nombres, dos estados

**Regla para todos los temas:** se puede preparar y compartir el contenido antes de generar diapositivas. El archivo de revisión se llama `REVISION-tema-NN.md`, mientras que la **fuente oficial de presentaciones** se llama exactamente `tema-NN.md`, dentro de su carpeta `temas/tema-NN-nombre/`.

| Estado | Ejemplo del Tema 2 | Comportamiento |
|---|---|---|
| **En revisión** | `temas/tema-02-sistemas-operativos/REVISION-tema-02.md` | Se puede publicar, leer, comentar y modificar en GitHub **sin disparar la generación por ese archivo**. No se crean HTML/PPTX al cambiar solo el borrador. |
| **Aprobado / publicado** | `temas/tema-02-sistemas-operativos/tema-02.md` | Se convierte en fuente oficial. Crear o modificar este archivo en `main` **sí coincide** con el filtro de la Action y permite regenerar HTML y PPTX. |

**Procedimiento para un tema nuevo:**

1. Redactar su contenido completo en `REVISION-tema-NN.md`, con el mismo nivel didáctico, enlaces y estructura que el documento definitivo. No crear todavía `tema-NN.md`.
2. Publicar el archivo de revisión y facilitar al docente su enlace directo. Esperar sus correcciones y su **aprobación expresa para pasar a definitivo**. Que el archivo sea público no significa que esté aprobado.
3. Durante la revisión, modificar únicamente `REVISION-tema-NN.md`; no renombrarlo ni copiarlo a `tema-NN.md` por iniciativa propia.
4. Tras la aprobación, llevar el contenido validado a `tema-NN.md`, actualizar su versión y fecha, incluir los enlaces de materiales cuando proceda y enlazarlo desde el índice `README.md` si todavía no existe.
5. Comprobar la ejecución de GitHub Actions y que se hayan creado o actualizado las presentaciones HTML y PPTX y el manifiesto. Comunicar errores o ejecuciones pendientes con precisión. El borrador puede retirarse **solo si el docente lo autoriza**; evitar confusión entre ambos archivos.

**Detalles técnicos del disparador (verificados en `.github/workflows/actualizar-presentaciones.yml`):**

- La ruta del `push` que activa el flujo para **contenido didáctico Markdown** es `temas/**/tema-*.md`, en la rama `main`. Por ejemplo, `tema-02.md` coincide; `REVISION-tema-02.md` **no** coincide porque empieza por `REVISION-`.
- No basta con escribir «Borrador» o «Aprobado» dentro del documento: es el **nombre y la ruta** del archivo lo que determina si su edición activa este disparador.
- **Excepción importante a la frase «solo se ejecuta con tema-NN.md»:** el workflow también se activa al cambiar `temas/**/img/**`, `temas/**/imagenes/**`, `scripts/generar_presentaciones.py` o el propio workflow, y se puede lanzar manualmente mediante `workflow_dispatch`. Por tanto, evitar modificar esos recursos durante una revisión si se quiere evitar cualquier ejecución automática. Una ejecución por otro motivo no convierte el borrador en fuente: el generador debe usar los archivos oficiales `tema-NN.md`.
- La Action puede ejecutarse sin regenerar nada si la huella de contenido no cambia. **Activación de la Action y generación efectiva de archivos son dos cosas diferentes.**
- **Una vez aprobado un tema**, cualquier petición posterior de añadir o corregir sus contenidos oficiales implica mantener sincronizadas sus presentaciones automáticamente, según el apartado 7.2; el estado de revisión es una excepción deliberada *antes de su primera aprobación*, o cuando el docente pida explícitamente preparar una revisión separada.

**Ejemplo de uso por voz:** «Prepara el tema 3 en revisión» → crear `REVISION-tema-03.md` sin presentación; «Apruebo el tema 3» → publicar `tema-03.md` y comprobar HTML/PPTX; «Añade una explicación al tema 3» → editar el oficial y sincronizar presentaciones. Nunca interpretar «voy a revisarlo» como aprobación.

### Ejemplo de decisión de actualización

| Tema | Contenido actual | Presentación existente | Decisión |
|---|---|---|---|
| 01 | Versión 1.1.0, huella nueva | Versión 1.0.0 | Regenerar HTML y PPTX |
| 02 | Sin cambios detectados | Coincide con la fuente | Mantener archivos |
| 03 | Fuente creada, sin presentación | No existe | Crear presentación |

**Importante:** los números anteriores son ejemplos de funcionamiento, no el estado real de los temas 2 o 3.

Actualmente **ya se utiliza** `presentaciones/manifest.json` en cada tema desarrollado. Mantener esta estructura para que el generador incremental pueda comparar cambios sin depender solo de la versión manual.

## 7.2. SINCRONIZACIÓN AUTOMÁTICA OBLIGATORIA (prioridad alta)

**Regla central: una petición de «añade/corrige/modifica este punto en el Tema N» incluye implícitamente actualizar sus presentaciones HTML y PPTX. El docente NO tiene que solicitar «actualiza la presentación».** Aplica incluso si el cambio se dicta por voz o es una sola línea.

### Cuando la modificación se hace hablando con ChatGPT

1. Leer `AGENTS.md` y localizar `tema-NN.md` y sus recursos existentes.
2. Incorporar la idea en la sección apropiada, manteniendo el nivel didáctico y los contenidos anteriores.
3. Incrementar la versión del tema y actualizar su fecha; si el cambio es pequeño, incrementar PATCH; si añade un apartado, MINOR.
4. Guardar y comprobar el Markdown. **No dar por finalizado el encargo mientras no se haya iniciado/completado correctamente la sincronización de HTML/PPTX**, según permita el acceso al repositorio.
5. Si está configurado el flujo de GitHub Actions, el guardado del Markdown debe dispararlo automáticamente. Verificar su resultado y sus archivos en GitHub si es posible. Si falla o está pendiente, informarlo claramente; no afirmar que ya están actualizadas.
6. Si el flujo no está disponible, regenerar ambas presentaciones durante la misma tarea cuando se disponga de herramientas. Si no es técnicamente posible, explicar con precisión qué queda pendiente. **No pedir al profesor que recuerde indicar «actualiza la presentación».**
7. Evitar generar presentaciones nuevas si solo se han cambiado los enlaces, el historial o la metadata sin afectar al contenido.

### Cuando el docente modifica un Markdown directamente en GitHub

1. Un workflow de `push` para `temas/**/tema-*.md` ejecuta el generador incremental.
2. Se calcula una huella SHA-256 del **contenido pedagógico** (excluyendo cabecera de enlaces y bloque de versiones), más el generador o las plantillas que afecten a las diapositivas.
3. Si la huella coincide con la de la generación anterior y existen ambas salidas, **no hacer nada** en ese tema.
4. Si cambió o no existe alguna salida, actualizar **solo** HTML/PPTX de ese tema.
5. Si el cambio pedagógico no tiene una nueva versión declarada, el generador debe incrementar automáticamente al menos PATCH y actualizar la fecha del Markdown; si el docente ya incrementó la versión, conservarla.
6. Las presentaciones deben indicar la versión, fecha y huella de origen, y el generador debe guardar un manifiesto verificable para futuras comparaciones.
7. El commit automático debe incluir solo archivos realmente modificados, no activar de nuevo el mismo workflow, y dejar trazabilidad del resultado.
8. Si el generador tiene limitaciones para algún contenido (tablas complejas, imágenes, etc.), señalarlas y no afirmar que la presentación refleja exactamente el tema cuando no sea cierto.

**El índice principal `README.md` solo se modifica si aparece un tema nuevo o cambia su ruta; no se reescribe por cada edición didáctica.**

---

## 7.3. Exclusión de secciones opcionales de las presentaciones

**Regla aprobada:** los contenidos de ampliación pueden conservarse en el Markdown del tema sin incorporarse a HTML/PPTX. Rodear los apartados opcionales con comentarios HTML exactos:

```markdown
<!-- PRESENTACION:EXCLUIR -->

## 8. Ampliación

Contenido complementario que no debe aparecer en las diapositivas.

<!-- PRESENTACION:FIN_EXCLUSION -->
```

- El generador `scripts/generar_presentaciones.py` elimina los bloques marcados **antes** de calcular la huella SHA-256 y de crear las diapositivas. Si se altera únicamente un bloque excluido, no se regeneran HTML/PPTX. Se pueden excluir apartados en cualquier lugar del archivo.
- Si se añade o corrige contenido dentro de una ampliación excluida, mantenerlo dentro de las marcas; **no quitar las marcas sin una petición expresa de incluir ese contenido en la presentación**.
- Cuando el profesor dicte por voz «añade una ampliación», colocar automáticamente las marcas; no pedirle que recuerde la sintaxis. Si pide pasar una ampliación a las diapositivas, eliminar las marcas alrededor de esa sección.
- Las dos marcas deben estar equilibradas y no anidadas; un error debe detener el proceso en lugar de producir una presentación incompleta.
- La versión del Markdown puede evolucionar independientemente de la presentación cuando solo cambie una ampliación excluida. El manifiesto de presentación refleja la versión de la última generación, no necesariamente la del documento completo.
- Una modificación del generador común puede requerir una **única regeneración de transición** para adoptar la nueva lógica, aunque no se cambie el temario visible. No atribuir esa transición a la inclusión de la ampliación.

## 7.4. Imágenes en diapositivas independientes

Las carpetas `img/` existen en los 18 temas. Los archivos de imagen deben utilizar **nombres semánticos**, nunca números de diapositiva.

Para añadir una diapositiva independiente de imagen, colocar un comentario HTML en el Markdown, **junto a la explicación asociada**:

```markdown
### Cómo funciona la CPU

La CPU ejecuta instrucciones mediante circuitos.

<!-- IMAGEN: img/funcionamiento-cpu.png | TITULO: Interior de una CPU | POSICION: DESPUES -->
```

- El generador reconoce `IMAGEN:` con ruta relativa dentro de `img/`; admite PNG, JPEG, WebP y SVG; `TITULO` y `POSICION` son opcionales.
- `POSICION: DESPUES` (por defecto) termina primero las diapositivas de texto pendientes y agrega la imagen a continuación. `POSICION: ANTES` crea la diapositiva de imagen antes del texto pendiente en ese punto del documento.
- Si se necesita una imagen **después de la segunda diapositiva de un apartado**, insertar la marca en el Markdown **tras el fragmento concreto que termina esa segunda unidad**. La posición se ancla al contenido, no al número global de diapositiva; no prometer posiciones numéricas fijas tras cambios del texto.
- Cada imagen ocupa una diapositiva propia con título y ajuste de tamaño proporcional, tanto en HTML como en PPTX.
- La imagen debe existir antes de generar; si no existe o la marca es inválida, informar del error y no afirmar que la presentación está actualizada.
- La huella de origen incorpora los bytes de imágenes realmente referenciadas: al cambiar una imagen usada, se actualiza la presentación; una imagen no referenciada no debe obligar a regenerar.
- Las imágenes de apartados excluidos mediante `PRESENTACION:EXCLUIR` no afectan a la generación.
- Al dictar una solicitud por voz, preparar el recurso gráfico y asociarlo en el Markdown con su marca adecuada; el docente no tiene que escribirla. La creación de imágenes didácticas es implícita en el desarrollo y ampliación de temas, conforme al apartado 7.5.
- La modificación del generador común podría provocar una regeneración única de transición, incluso en temas sin imágenes. Evitarlo en las actualizaciones posteriores mediante huellas estables.

## 7.5. Incorporación sistemática de imágenes didácticas

**Regla obligatoria:** desarrollar todos los temas nuevos y las ampliaciones relevantes de los existentes con apoyo visual didáctico, sin esperar una petición explícita del docente. Esta regla se aplica también a las instrucciones breves o dictadas por voz.

- Identificar los conceptos abstractos, componentes, procesos, relaciones y comparativas que se entiendan mejor visualmente. Crear esquemas, diagramas, ilustraciones e infografías originales y técnicamente correctos, no imágenes meramente decorativas.
- Procurar entre 3 y 6 imágenes relevantes por tema completo como orientación, o más cuando la complejidad lo justifique. No imponer una cuota que perjudique la claridad. Al ampliar temas existentes, revisar también si faltan apoyos visuales esenciales.
- Priorizar SVG para esquemas y diagramas por su escalabilidad; usar PNG, JPEG o WebP cuando resulte más adecuado. Mantener estilo coherente, contraste suficiente, textos breves en español, tamaños legibles en proyección y un nivel apropiado para 4.º ESO.
- Guardar los originales en `temas/tema-NN-.../img/` con nombres descriptivos. Las imágenes exclusivas de actividades permanecerán en `actividades/img/` y no se incorporarán a las presentaciones.
- Integrar cada imagen del contenido principal mediante texto alternativo descriptivo en Markdown y una marca junto al apartado correspondiente, por ejemplo:

```markdown
![Esquema de una red local](img/red-local.svg)

<!-- IMAGEN: img/red-local.svg | TITULO: Una red local | POSICION: DESPUES -->
```

- Comprobar que los archivos existen y que las marcas apuntan a rutas válidas; revisar legibilidad, exactitud, ausencia de recortes y duplicaciones en HTML y PPTX. Utilizar recursos propios o con licencia compatible y atribuir los externos cuando corresponda.
- Conservar SVG como fuente vectorial. El generador actual puede rasterizarlo a alta resolución para PowerPoint por compatibilidad; no afirmar que el PPTX contiene vectores nativos sin verificarlo.
- En temas nuevos en revisión, crear las imágenes y sus referencias junto al borrador sin publicar todavía el Markdown oficial. La creación de archivos en `img/` puede activar la Action, pero el borrador no debe convertirse en fuente oficial ni generar su presentación hasta la aprobación expresa.
- En temas aprobados, incrementar la versión cuando se añadan apoyos visuales y sincronizar automáticamente ambas presentaciones según los apartados 7.1 y 7.2. Verificar manifiesto, versión y archivos publicados; informar si la ejecución falla o queda pendiente.
- No regenerar presentaciones por imágenes de actividades ni alterar otros temas sin necesidad.

## 8. Flujo de trabajo para crear o actualizar un tema

1. Leer `AGENTS.md`, `README.md` y los archivos existentes del tema.
2. Aclarar qué contenido o actividad se desea ampliar o corregir. Si la instrucción es suficiente, actuar sin solicitar confirmaciones innecesarias.
3. Editar el Markdown correspondiente al estado del tema (revisión u oficial), conservando enlaces y estructura. Crear e integrar automáticamente los apoyos visuales didácticos según el apartado 7.5.
4. Incrementar su versión de forma proporcionada y actualizar la fecha.
5. **Siempre que se modifica el contenido pedagógico destinado a diapositivas, generar o actualizar automáticamente HTML y PPTX**, aunque no se solicite de manera expresa. Sincronizar versión, fecha y huella. Respetar pestañas nuevas en HTML.
6. Si se solicita actividad, guardarla en `actividades/`, actualizar `actividades/README.md` y enlazar el índice desde el apartado final «Actividades propuestas» del tema, **nunca** desde «Materiales del tema».
7. Actualizar el enlace del `README.md` **solo cuando se cree el contenido de un tema que antes no existía** o cambie su ruta.
8. Comprobar las rutas y visualizar/verificar los resultados en la medida que permitan las herramientas.
9. Resumir exactamente qué se ha publicado, qué se ha conservado y qué queda pendiente. No afirmar que una publicación o Action ha funcionado sin verificarlo.

## 9. Estado de referencia (19/11/2026)

- `README.md`: índice principal simplificado, con título y enlace al contenido del Tema 1.
- Carpetas de **18 temas** y sus subcarpetas `presentaciones/` y `actividades/`: creadas.
- `tema-01.md`: ampliado con transistores y evolución histórica CPU/NVIDIA, versión **1.1.0**, con control de versión al final.
- `tema-01.html`: presentación HTML generada automáticamente, versión **1.1.0**.
- `tema-01-arquitectura-de-ordenadores.pptx`: presentación editable generada automáticamente, versión **1.1.0**.
- El **Tema 2** tiene un contenido de revisión en `REVISION-tema-02.md`, pendiente de aprobación y todavía sin presentaciones. Los temas 3–18 aún no tienen contenido desarrollado.
- El flujo común de regeneración incremental ya está activo: `.github/workflows/actualizar-presentaciones.yml`. La modificación del Tema 1 disparó la Action, que publicó ambas presentaciones en versión **1.1.0**.
- No se utiliza GitHub Pages.
- No generar de nuevo el antiguo PDF ni el PowerPoint del índice principal.

## 9 bis. Ideas de vídeos y actividades por tema

- Cada uno de los **18 temas** incorpora `videos/README.md` como índice vivo de propuestas de vídeos para comprender visualmente conceptos del tema.
- Cada idea se documenta por separado en `videos/video-NN-titulo.md`: objetivo didáctico, duración, conceptos, guion por escenas, narración, instrucciones para una futura herramienta de vídeo con IA, comprobación de exactitud, actividad asociada y estado.
- **Registrar una idea o un guion no significa que el vídeo esté generado.** Los vídeos se generarán más adelante con la herramienta que se elija; solo publicar enlaces a vídeos comprobados.
- Las actividades se documentan en `actividades/actividad-NN-titulo.md`, con pasos realizables en clase y criterios de logro; `actividades/README.md` recoge el índice del tema.
- Una misma propuesta puede tener guion audiovisual y actividad práctica, enlazados entre sí. Ejemplo de Tema 1: viaje de `print("Hola mundo")` por SSD, RAM, CPU/transistores y pantalla, junto a la creación y ejecución de `hola.py`.
- Al proponer nuevas actividades o vídeos por voz, crear el Markdown correspondiente y actualizar su índice **sin esperar que el docente pida expresamente crear el índice**.
- **No modificar `tema-NN.md` ni regenerar HTML/PPTX solo por incorporar propuestas de vídeo o actividades separadas**, salvo que el docente pida incorporar también esos contenidos a las diapositivas o al material principal.
- Mantener enlaces relativos Markdown para GitHub y `target="_blank" rel="noopener noreferrer"` en los enlaces de páginas HTML propias.

## 10. Cómo mejorar este documento

Cuando se apruebe una nueva preferencia, añadirla a su sección correspondiente, actualizar **Versión de estas normas** y **Última actualización**, y conservar una explicación breve del cambio.

### Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 19/11/2026 | Primer documento de normas: estructura de temas, enlaces, contenidos, HTML/PPTX, versiones y diseño de automatización incremental. |
| 1.1.0 | 19/11/2026 | Sincronización obligatoria de presentaciones al añadir o modificar contenidos, incluso por voz y sin petición adicional; autorización para GitHub Actions. |
| 1.2.0 | 19/11/2026 | Registrar el workflow incremental ya operativo, su generador, manifiestos de versiones y la prueba automática del Tema 1. |
| 1.3.0 | 19/11/2026 | Índices de ideas de vídeos para los 18 temas; guiones y actividades enlazados sin regeneración innecesaria de presentaciones. |
| 1.4.0 | 19/11/2026 | Marcas HTML para excluir ampliaciones de HTML/PPTX y de la huella de cambios; inclusión automática al dictarlas por voz. |
| 1.5.0 | 19/11/2026 | Marcas IMAGEN con posición relativa, diapositiva independiente, carpeta IMG y huellas de recursos. |
| 1.6.0 | 20/11/2026 | Procedimiento explícito de revisión mediante REVISION-tema-NN.md, aprobación previa y disparadores reales del workflow. |
| 1.6.1 | 20/11/2026 | Numeración de apartados de automatización como 7.1, 7.2, 7.3 y 7.4 y actualización de referencia interna. |
| 1.6.2 | 20/11/2026 | Actualización de referencias y enlaces tras renombrar el repositorio a digitaliza4. |
| 1.6.3 | 20/11/2026 | Renombrar todas las carpetas IMG a img, actualizar referencias y disparadores del generador. |

| 1.7.0 | 21/11/2026 | Unificar todos los temas: presentaciones y NotebookLM en Materiales; actividades al final del desarrollo, con enlace a índice propio y archivos completos. |
| 1.7.1 | 23/11/2026 | Separar estrictamente actividades y presentaciones: no modificar tema-NN.md por nuevas actividades, mantener las imágenes en actividades/img y excluir las actividades de los disparadores y del contenido de diapositivas. |
| 1.8.0 | 03/12/2026 | Incorporación sistemática de imágenes didácticas, prioridad SVG, integración en Markdown y sincronización HTML/PPTX respetando el flujo de revisión y la separación de actividades. |
