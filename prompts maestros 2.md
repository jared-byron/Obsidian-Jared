### 🏛️ 1. Mapeo Curricular (El Arquitecto de Carpetas)

**Comando:** `map-syllabus` **Cuándo usarlo:** Cuando inicies un nuevo semestre o descargues un temario oficial de la UNAM.

> /ingest raw**[NOMBRE_DEL_TEMARIO]**.md
> 
> Ejecuta el **COMMAND: map-syllabus** siguiendo mi Configuración Central. Estás operando en un entorno WINDOWS.
> 
> 1. Extrae las unidades temáticas de este documento.
>     
> 2. Usa tu herramienta `exec` para crear las subcarpetas usando PowerShell: `mkdir -Force "wiki\academia\semestre_**[NUMERO]**\**[MATERIA]**\**[nombre_unidad]**"`
>     
> 3. Genera un MOC (Map of Content) con YAML Frontmatter, emojis, Objetivos de Aprendizaje Globales y Bibliografía.
>     
> 4. Usa tu herramienta `write` para guardar este MOC en `wiki\academia\semestre_**[NUMERO]**\**[MATERIA]**\MOC_**[Materia]**.md`.
>     
> 5. Usa `exec` para escribir en `wiki\log.md`: "## [YYYY-MM-DD] map-syllabus | [Materia] | Estructura creada exitosamente".
> 
> 6.  Una vez que hayas verificado con el comando `dir` que el nuevo MOC existe en `wiki\`, usa `exec` para ejecutar `Remove-Item -Path 'raw\archivo_original.md' -Force`. Esto mantendrá mi carpeta de entrada limpia y sin duplicados

---

### 🧠 2. Procesamiento de Conocimiento (El Creador de Apuntes)

**Comando:** `ingest` **Cuándo usarlo:** Tras limpiar un PDF, tomar notas de clase o transcribir un video.

> /ingest raw**[NOMBRE_DEL_ARCHIVO]**.md
> 
> Ejecuta el **COMMAND: ingest** bajo el Protocolo de Verificación Triple (x3).
> 
> 1. Analiza el texto. Si encuentras código (Java/Swift), incluye comentarios del "por qué" y análisis Big O. Si hay matemáticas, usa formato LaTeX estricto.
>     
> 2. Genera una Nota Atómica con YAML Frontmatter (tags correspondientes al semestre/materia).
>     
> 3. Al final de la nota, crea la sección de bibliografía (APA/IEEE) y genera de 5 a 10 flashcards de estudio.
>     
> 4. Usa tu herramienta `write` para guardar el archivo `.md` en la carpeta correcta dentro de `wiki\academia\semestre_**[NUMERO]**\**[MATERIA]**\**[UNIDAD]**\`.
>     
> 5. Actualiza `wiki\log.md` registrando esta ingesta.
>     

_(Nota: Para el **COMMAND: bulk ingest**, simplemente cambia la primera línea a "Ejecuta un bulk ingest sobre todos los archivos `.md` en la carpeta `raw\`" y la IA iterará el proceso)._

---

### 💻 3. Inicialización de Software (El Tech Lead)

**Comando:** `scaffold` **Cuándo usarlo:** Para empezar a programar la app de finanzas de tu papá, tu app nativa en Swift o tareas de la carrera.

> Ejecuta el **COMMAND: scaffold** para un nuevo proyecto llamado "**[NOMBRE_PROYECTO]**". Entorno: WINDOWS.
> 
> 1. Usa `exec` para crear la estructura: `mkdir -Force "wiki\proyectos_dev\**[NOMBRE_PROYECTO]**\docs"`, `mkdir -Force "wiki\proyectos_dev\**[NOMBRE_PROYECTO]**\src"`
>     
> 2. Genera un archivo `README.md` robusto con: Arquitectura propuesta, Stack tecnológico, To-Do list inicial y enlaces de interés.
>     
> 3. Usa `write` para guardar este README en `wiki\proyectos_dev\**[NOMBRE_PROYECTO]**\README.md`.
>     
> 4. Registra la creación en `wiki\MOC_Proyectos.md` y en `wiki\log.md`.
>     

---

### 🤔 4. Resolución de Dudas y Persistencia

**Comando:** `query-save` **Cuándo usarlo:** Cuando le hagas una pregunta técnica profunda a la IA y quieras que la respuesta se guarde en tu bóveda para el futuro.

> Ejecuta el **COMMAND: query-save**. Pregunta: "**[INSERTA AQUÍ TU DUDA, ej. ¿Cuál es la diferencia entre un Grafo Dirigido y un Árbol en Java?]**"
> 
> 1. Responde mi duda aplicando la Verificación x3.
>     
> 2. Una vez que me des la respuesta en el chat, conviértela en una nota en formato Markdown con su YAML Frontmatter.
>     
> 3. Usa `write` para guardar esta nota en la carpeta más relevante dentro de `wiki\academia\` o `wiki\proyectos_dev\`.
>     
> 4. Actualiza `wiki\log.md` con el registro de esta nueva nota.
>     

---

### 🧹 5. Mantenimiento del Sistema (El DevOps)

**Comando:** `sync` & `lint` **Cuándo usarlo:** Al final del día o de la semana para asegurar tus datos y limpiar tu bóveda.

> Ejecuta los **COMMAND: lint** y **COMMAND: sync**. Entorno: Consola de PowerShell en WINDOWS.
> 
> 1. Revisa si existen notas huérfanas o rutas rotas en el workspace y repórtamelo en el chat.
>     
> 2. Genera un reporte rápido de mi progreso.
>     
> 3. Usa tu herramienta `exec` para ejecutar la secuencia de respaldo en Git: `git add .` `git commit -m "Auto-sync: Mantenimiento y actualización de bóveda"` `git push`
>     
> 4. Confírmame en el chat cuando el push sea exitoso y anótalo en `wiki\log.md`.
>