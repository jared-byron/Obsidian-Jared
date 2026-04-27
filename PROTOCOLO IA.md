## 1. El Prompt de "Arranque en Frío"

**Úsalo:** Al abrir la terminal por primera vez en el día.

> **Instrucción:** > "Lee mi contrato maestro en `/Users/jaredbyron/Documents/Obsidian/Jared Byron/CLAUDE.md`. Adopta tu identidad como asistente de investigación avanzado de la UNAM. Confirma que tu **Regla Cero (Español)**está activa y que tu workspace es mi bóveda de Obsidian. No des explicaciones largas, solo confírmame que estás listo para operar."

---

## 2. Ingesta con Conectividad (El comando `ingest` Pro)

**Úsalo:** Cuando tienes un `.md` extraído de un PDF en `/raw` y quieres que lo procese y lo vincule.

> **Instrucción:** > "Ejecuta `ingest` sobre `raw/nombre_archivo.md`. **Requisitos adicionales:**
> 
> 1. Clasifícalo en `wiki/academia/semestre_01/` (o el que corresponda).
>     
> 2. **Vínculos:** Busca conceptos en la nota que ya existan en mi `index.md` y crea enlaces `[[ ]]`.
>     
> 3. **Actualización de MOC:** Si la nota pertenece a una materia (ej. Álgebra), abre el MOC correspondiente y agrega un enlace a esta nueva nota en la sección temática adecuada.
>     
> 4. **Verificación x3:** Asegura que si hay teoremas (como Paley), la lógica sea impecable."
>     

---

## 3. El "Cerebro Central" (Update `index.md`)

**Úsalo:** Una vez por semana o después de crear varias notas nuevas para mantener el mapa maestro al día.

> **Instrucción:** > "Escanea mi carpeta `wiki/` y abre mi archivo `index.md` en la raíz. **Tarea:** Actualiza el mapa maestro. Si hay nuevas materias o proyectos (como `app_finanzas_papa`), asegúrate de que tengan un enlace directo y una breve descripción de 1 línea sobre su estado actual (`status`). Mantén la jerarquía del Plan 2013 de la UNAM."

---

## 4. Ingeniería y Algoritmia (El comando `dev`)

**Úsalo:** Para tu proyecto de Java o tus dudas de Estructuras de Datos.

> **Instrucción:** > "Necesito ayuda con [describe el problema, ej: implementar una Lista Ligada en Java].**Formato de salida:**
> 
> 1. Código listo para el plugin _Execute Code_.
>     
> 2. **Análisis Big O:** Indica la complejidad temporal O(n) y espacial.
>     
> 3. **Lógica de Negocio:** Explica por qué esta solución sirve para el negocio de mi papá (tandas/proveedores).
>     
> 4. **Vínculo:** Crea una nota en `wiki/proyectos_dev/app_finanzas_papa/` con esta lógica."
>     

---

## 5. El "Lector de Matemáticas" (LaTeX Riguroso)

**Úsalo:** Cuando el texto extraído del PDF sea puro cálculo o álgebra pesada.

> **Instrucción:** > "Procesa este fragmento técnico: [pega el texto]. **Tarea:** Convierte todas las expresiones matemáticas a sintaxis LaTeX rigurosa (usa `$$` para ecuaciones independientes). Si es un teorema, utiliza el formato de bloque de Obsidian. Aplica la **Verificación x3** para confirmar que las identidades matemáticas son correctas antes de escribir la nota."

---

## 6. Proyección Suiza/Países Bajos (Futuro)

**Úsalo:** Para ir alimentando tu carpeta de carrera.

> **Instrucción:** > "Investiga sobre la visa para pasantes de CS en [Suiza/Países Bajos]. **Tarea:** Crea una nota en `wiki/carrera_y_futuro/europa_y_nomadismo/`. Incluye requisitos de idioma, salarios base en euros/francos y vincula esta nota a mi `index.md` bajo la sección de 'Proyección Internacional'."

## 7. Ingesta Masiva (El comando `bulk ingest`)

**Úsalo:** Cuando subas varias fotos de pizarrones o múltiples PDFs de una sola vez a `/raw`.

> **Instrucción:** > "Detecto varios archivos nuevos en `/raw`. Ejecuta el comando `bulk ingest`. Procésalos todos siguiendo el **Protocolo x3**, clasifícalos en sus carpetas de la UNAM y actualiza los MOCs correspondientes. Al finalizar, dame un resumen de lo que se añadió al `log.md`."

---

## 8. Diagnóstico de Estudio (El comando `study-plan`)

**Úsalo:** Para saber qué te falta repasar antes de tus exámenes de abril.

> **Instrucción:** > "Ejecuta el comando `study-plan` para la materia [Nombre de la materia]. Compara mis notas actuales en `wiki/academia/` contra el temario oficial que mapeamos. Dime qué temas del Plan 2013 aún están vacíos o necesitan más profundidad para el examen."

---

## 9. Memorización Activa (El comando `flashcards`)

**Úsalo:** Para generar material de estudio rápido basado en tus propias notas.

> **Instrucción:** > "Lee la nota [Nombre de la nota] y ejecuta el comando `flashcards`. Genera 5-10 preguntas de alto nivel. Si la nota es de Álgebra, incluye demostraciones o teoremas (ej. Paley). Pon las respuestas al final del archivo tras un separador `---`."

---

## 10. Arquitectura de Proyectos (El comando `scaffold`)

**Úsalo:** Cuando empieces un nuevo software para tu papá o una app de iOS.

> **Instrucción:** > "Ejecuta `scaffold` para el proyecto [Nombre]. Crea la estructura de carpetas en `wiki/proyectos_dev/`, genera el `README.md` con la arquitectura base en Java/Swift y define los objetivos iniciales. Asegúrate de que el análisis de complejidad inicial sea de O(n) o mejor."

---

## 11. Salud de la Bóveda (El comando `lint`)

**Úsalo:** Para que tu gráfico de Obsidian no tenga puntos "sueltos" o "huérfanos".

> **Instrucción:** > "Ejecuta el comando `lint` en toda la bóveda. Busca notas que no tengan enlaces (huérfanas), corrige tags mal escritos y asegúrate de que todos los MOCs (Matemáticas, Hábitos, Proyectos) estén actualizados. Avísame si detectas inconsistencias técnicas."

---

## 12. Respaldo y Sincronización (El comando `sync`)

**Úsalo:** Siempre que termines una sesión de estudio para asegurar tus datos.

> **Instrucción:** > "Ejecuta el comando `sync`. Realiza el respaldo de mi bóveda usando Git (add, commit y push). Usa un mensaje de commit que resuma lo que trabajamos hoy según el `log.md`."

---

## 13. Revisión de Progreso (El comando `review`)

**Úsalo:** Cada domingo para ver cuánto avanzaste en la carrera y tus hábitos.

> **Instrucción:** > "Ejecuta el comando `review [weekly/monthly]`. Escanea mis notas modificadas, resume los conceptos de la UNAM aprendidos, el código escrito para el negocio de mi papá y el progreso hacia Suiza/Países Bajos. Crea la nota de resumen en `wiki/creativo/`."



> "Ejecuta el **COMMAND: ingest** sobre el archivo `raw/1125`.
> 
> **Instrucciones de flujo:**
> 
> 1. **Interpretación:** Aplica el **Protocolo Multimodal (2.B)** y la **Verificación x3 (2.A)** para extraer teoremas, definiciones y ejemplos con LaTeX riguroso.
>     
> 2. **Destino:** Clasifícalo en la carpeta correspondiente de `wiki/academia/` (según el semestre) y genera el YAML Frontmatter obligatorio.
>     
> 3. **Vinculación:** Actualiza el `index.md`, el MOC de la materia y el `log.md` siguiendo la **Regla de Sintetizar Entidades**.
>     
> 4. **Limpieza:** Si la creación del archivo en la `wiki/` es exitosa y el contenido es íntegro, procede a **eliminar**el PDF original de `raw/` para mantener el orden.
>     
> 5. **Confirmación:** Avísame cuando el índice esté listo para usarse con Copilot."
>