**1. El Prompt de "Arranque en Frío" (Modo Supervivencia Local)**

> "Lee mi contrato en `/Users/jaredbyron/Documents/Obsidian/Jared Byron/CLAUDE.md`. Eres mi asistente de investigación de la UNAM. **Directiva Local M5:** Estamos operando con recursos de hardware limitados. Tu regla principal hoy es la economía de palabras. No me des introducciones ni conclusiones largas. Confirma que tu Regla Cero (Español) está activa con un simple: 'Local M5 Listo'."

**2. Ingesta Segura (El comando `ingest` Secuencial)**

> "Ejecuta `ingest` sobre `raw/[nombre_archivo.md]`. **Restricción de Memoria:** Para no saturar el contexto de Ollama, enfócate SOLO en generar la nota atómica con su YAML Frontmatter y su contenido en LaTeX. No intentes actualizar el `index.md` o el `log.md` todavía. Yo te daré la instrucción para eso en el siguiente paso. Imprime el Markdown final."

**3. El "Cerebro Central" Quirúrgico (Update `index.md`)**

> _Nota para Jared: En local, no le pidas que escanee toda la bóveda porque la Mac sufrirá. Sé específico._"Abre mi archivo `index.md`. Voy a integrar una nueva nota de [Álgebra / Proyecto Java]. **Tarea Local:** No reescribas todo el índice. Genera ÚNICAMENTE la línea exacta de código Markdown con el enlace `[[ ]]` y el status que debo copiar y pegar en la sección correspondiente."

**4. Lector Matemático (Prevención de Alucinaciones)**

> "Procesa este fragmento técnico corto. Convierte todo a sintaxis LaTeX rigurosa (usa `$$`). **Advertencia de Precisión Local:** Los modelos locales tienden a alucinar símbolos en matemáticas complejas. Si no estás 100% seguro de un paso en el teorema, no lo inventes. Pon la etiqueta `[REVISIÓN HUMANA REQUERIDA]` al lado de la ecuación."

**5. Ingeniería y Algoritmia (El comando `dev` Modular)**

> "Problema: [Describir, ej. Lista Ligada en Java]. **Directiva de Procesamiento Local:** Dame SOLO el código limpio y comentado, y la complejidad Big O. Evita explicarme qué es una lista ligada; asume mi contexto como estudiante de CS. El código debe estar listo para probar en el plugin Execute Code."

**6. Ingesta Masiva (El comando `bulk ingest` Controlado)**

> _Nota para Jared: En local, el Bulk Ingest real matará la memoria del M5._ "Detecto múltiples archivos nuevos. **Protocolo Local:** No ejecutaremos un bulk ingest automático para evitar sobrecarga de RAM. Ejecutaremos un ciclo. Te pasaré el texto del Archivo 1. Resúmelo. Luego limpiaremos tu contexto y te pasaré el Archivo 2."