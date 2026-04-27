Este es el **Manual de Operaciones Estructurales (Doctrina Mac M5 Local)**. Está diseñado como un diagrama de flujo lógico. Cada paso que completas con éxito te da el "token" para desbloquear las funciones del siguiente nivel, asegurando que tu hardware no se sature y tu bóveda de Obsidian se mantenga inmaculada.

---

# 🧠 Manual de Flujo Maestro: Entorno Mac M5 (Gemma Local)

## NIVEL 1: El Arranque del Sistema (Boot Sequence)

_Objetivo: Despertar el motor de IA en tu Mac asegurando que opere estrictamente bajo las reglas locales para no agotar la RAM._

1. **Apertura de Terminal:** Inicias tu sesión en la terminal de macOS.
    
2. **Llamada al Gateway:** Ejecutas `openclaw chat --new` para iniciar con la memoria RAM totalmente en blanco.
    
3. **Verificación de Cerebro:** Miras la barra inferior. Si dice `ollama/gemma4:e4b`, procedes. Si dice Google, usas el comando `/model ollama/gemma4:e4b`.
    
4. **Inyección del Contrato:** Pegas tu prompt de Arranque en Frío Local:
    
    > "Lee mi contrato en `/Users/jaredbyron/Documents/Obsidian/Jared Byron/CLAUDE.md`. Eres mi asistente de investigación de la UNAM. **Directiva Local M5:** Estamos operando con recursos de hardware limitados. Tu regla principal hoy es la economía de palabras. Confirma que tu Regla Cero (Español) está activa con un simple: 'Local M5 Listo'."
    

**[PUERTA LÓGICA 1]** * **SI** el modelo responde con un texto largo o en inglés ➔ Ejecutas `/clear` y repites el Paso 4.

- **SI** el modelo responde "Local M5 Listo" ➔ **Desbloqueas el NIVEL 2.**
    

---

## NIVEL 2: Adquisición y Pre-Procesamiento (FOSS Agents)

_Objetivo: Transformar la información del mundo real en texto plano (Markdown) usando los núcleos de la Mac, sin involucrar a Gemma todavía._

**Condición de Entrada:** Tienes material nuevo de la facultad o investigación personal. Elige tu ruta según el tipo de archivo:

- **Ruta A (Documentos y Tareas):** Tienes un PDF de Álgebra Superior.
    
    - _Acción:_ Ejecutas `pdf2md [nombre_archivo.pdf]`
        
- **Ruta B (Clases Grabadas):** Tienes un video de YouTube o un audio.
    
    - _Acción 1:_ `dl_audio "[URL]"` (Si es de internet).
        
    - _Acción 2:_ `transcribe -f [archivo.wav] -otxt` (Para extraer el texto).
        
- **Ruta C (Investigación Web):** Quieres guardar los requisitos de visa para Suiza.
    
    - _Acción:_ `web2md "[URL]" > suiza_visa.md`
        
- **Ruta D (Apuntes Físicos):** Tomaste una foto del pizarrón.
    
    - _Acción:_ `ocr_spa foto.jpg apunte`
        

**[PUERTA LÓGICA 2]**

- **SI** la terminal marca error ➔ Revisas que el archivo esté en la ruta correcta.
    
- **SI** tienes un archivo nuevo terminado en `.md` o `.txt` dentro de tu carpeta `raw/` ➔ **Desbloqueas el NIVEL 3.**
    

---

## NIVEL 3: El Núcleo de Ingesta (Procesamiento Gemma)

_Objetivo: Pasar el texto limpio por el filtro de razonamiento lógico de la IA para aplicar tu Protocolo x3._

**Alerta de Entorno Local:** Antes de cualquier ingesta, si ya hiciste una consulta previa en esta sesión, debes ejecutar `/clear` en OpenClaw para liberar los 8GB de memoria unificada de la Mac.

1. **Ingesta Atómica (El Comando Seguro):**
    
    > "Ejecuta `ingest` sobre `raw/[tu_archivo.md]`. Restricción de Memoria: Enfócate SOLO en generar la nota atómica con su YAML Frontmatter. Imprime el Markdown final."
    
2. **Traducción Matemática (Si aplica):**
    
    Si el texto extraído del PDF o foto contiene teoremas (ej. demostraciones de estructuras algebraicas), aplicas el filtro de rigor:
    
    > "Procesa este fragmento. Convierte a sintaxis LaTeX rigurosa. Advertencia de Precisión Local: Si no estás 100% seguro de un paso, pon `[REVISIÓN HUMANA REQUERIDA]`."
    

**[PUERTA LÓGICA 3]**

- **SI** Gemma alucina un concepto técnico ➔ Le indicas la corrección basándote en tus libros de texto y exiges que regenere el bloque.
    
- **SI** la nota en Markdown es perfecta, con su YAML y matemáticas correctas ➔ Copias el texto, lo pegas en Obsidian dentro de la carpeta `wiki/academia/semestre_02/` (o la correspondiente) y **Desbloqueas el NIVEL 4.**
    

---

## NIVEL 4: Arquitectura y Desarrollo (El Modo Constructor)

_Objetivo: Integrar el nuevo conocimiento al mapa maestro y construir código._

1. **Actualización Quirúrgica del Cerebro Central:**
    
    Para no saturar a Gemma pidiéndole que lea todo el `index.md`, le das la instrucción focalizada:
    
    > "Abre mi archivo `index.md`. Voy a integrar una nueva nota de Álgebra. Tarea Local: Genera ÚNICAMENTE la línea exacta de código Markdown con el enlace `[[ ]]` que debo pegar."
    
2. **Desarrollo de Software (`dev` / `scaffold`):**
    
    Si estás trabajando en la aplicación financiera en Java o nativa en iOS, aislas el problema:
    
    > "Problema: Implementar el registro de proveedores. Directiva Local: Dame SOLO el código Java limpio, comentado para la lógica del negocio de tandas, y la complejidad temporal. Evita explicaciones redundantes."
    

**[PUERTA LÓGICA 4]**

- **SI** el código tiene errores de compilación o no es compatible con el enfoque nativo ➔ Usas el plugin _Execute Code_de Obsidian para debugear y le devuelves el error a Gemma.
    
- **SI** tu `index.md` está actualizado y el código está documentado en `wiki/proyectos_dev/` ➔ **Desbloqueas el NIVEL 5.**
    

---

## NIVEL 5: Mantenimiento y Cierre (Fin de Sesión)

_Objetivo: Preparar el material para tus evaluaciones, limpiar la estructura y asegurar la información en la nube._

1. **Preparación de Exámenes (`study-plan` & `flashcards`):**
    
    Con tus apuntes ya procesados, llamas a Gemma para estudiar:
    
    > "Ejecuta `flashcards` sobre la nota que acabamos de crear. Extrae 5 preguntas de alto nivel con sus respuestas separadas por `---`."
    
2. **Higiene de la Bóveda:**
    
    Sales de OpenClaw. Desde la terminal normal del Mac, ejecutas tu alias para que el linter repare cualquier formato roto:
    
    - Comando: `clean_md ~/Documents/Obsidian/Jared\ Byron/wiki/`
        
3. **Sincronización Final (`sync`):**
    
    Para terminar tu día de estudio, aseguras tu trabajo en el repositorio remoto de GitHub (a través del plugin de Obsidian o la terminal).
    

**[ESTADO FINAL ALCANZADO]**

El ciclo concluye exitosamente. Tu bóveda ha crecido en valor, tu conocimiento técnico está interconectado, el código de desarrollo está documentado y tu MacBook Air M5 permanece con temperaturas bajas y memoria optimizada para la siguiente sesión.