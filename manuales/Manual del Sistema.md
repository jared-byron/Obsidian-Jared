# 🧠 Manual Operativo del Sistema PKM 

Este documento describe la arquitectura y el flujo de trabajo del Sistema de Gestión de Conocimiento gestionado por IA, diseñado para la carrera de Ciencias de la Computación (UNAM), proyectos de desarrollo y vida personal.

## ⚙️ Arquitectura de Dos Frentes
El sistema funciona con dos motores que comparten la misma bóveda (`/Ciencias de la Computacion`):
1. **El Motor de Back-End (Terminal + Claude Code):** Se encarga de la automatización, mover archivos, crear carpetas y procesar datos en bruto. Funciona con `Gemini 3.1 Pro` para razonamiento avanzado o `Gemma 4` para tareas locales.
2. **El Motor de Front-End (Obsidian + Copilot):** Es la interfaz gráfica. Sirve para leer, escribir, conectar ideas y chatear con los apuntes usando el sistema de recuperación RAG (`vault QA`).

---

## 🚀 Cómo arrancar el día de trabajo

1. **Abre Obsidian:** Tu entorno visual siempre debe estar abierto para ver los cambios en tiempo real.
2. **Abre tu Terminal de Mac:** Navega a la carpeta de la bóveda (`cd ruta/a/tu/boveda`).
3. **Despierta al Agente:** Escribe `claude-pro` para iniciar la IA de alto rendimiento.

---

## 📥 El Flujo de Trabajo (Ingesta de Información)

Todo comienza en la carpeta `/raw`. Aquí es donde "arrojas" la información desordenada. 

* **Texto Simple/Código:** Pega fragmentos de Java, Swift o apuntes de clase en un archivo `.txt` o `.md` dentro de `/raw`.
* **Imágenes/Pizarrón:** Guarda tus capturas de pantalla o fotos de diagramas y ecuaciones directamente en `/raw`.
* **PDFs/Libros:** Arrastra el PDF a `/raw`.
* **Audios/Videos (YouTube/Udemy):** Si tienes el enlace, pásaselo al agente. Si tienes el archivo `.mp3`/`.mp4`, ponlo en `/raw`.

**Una vez que la información está en `/raw`, ve a la terminal y ejecuta el comando maestro:**
> `ingest [nombre_del_archivo]` 
*(Ejemplo: "Ejecuta un ingest de raw/foto_pizarron.jpg y extrae las fórmulas a LaTeX")*

El agente aplicará el protocolo de Verificación x3, extraerá la información, le pondrá etiquetas YAML y la moverá sola a la carpeta correcta de `/wiki` (ej. `/wiki/academia/semestre_02/`).

---

## 💻 Comandos Disponibles en la Terminal

Cuando estés en la terminal hablando con el agente, puedes pedirle cualquiera de estas acciones pre-programadas:

* **`bulk ingest`**: "Procesa todos los archivos que dejé en la carpeta raw y ordénalos". Ideal para después de un día largo de clases donde solo guardaste cosas sin orden.
* **`scaffold [nombre]`**: "Haz un scaffold para el proyecto 'Calculadora iOS'". El agente creará las carpetas, el `README.md` y la estructura inicial de código en `/wiki/proyectos_dev/`.
* **`flashcards [nota]`**: "Genera flashcards de mi nota de Álgebra Superior". Leerá la nota y creará preguntas/respuestas para estudiar para tus exámenes de abril.
* **`review weekly`**: "Haz un review semanal". El agente leerá todo lo que modificaste en la semana y te hará un resumen de tu avance en la UNAM, tus cursos y tus hábitos.
* **`lint`**: "Ejecuta un lint". El agente limpiará enlaces rotos y actualizará tus índices principales (`index.md`).
* **`sync`**: Guarda todo tu progreso automáticamente en GitHub.

---

## 🔍 Consultas en Obsidian (Modo Estudio)

Cuando no estés organizando archivos sino **estudiando** o **programando**:
1. Abre el panel de Copilot en Obsidian.
2. Asegúrate de estar en modo `vault QA`.
3. Haz preguntas sobre tu bóveda. Ejemplos:
   * *"Explícame paso a paso la demostración matemática que tengo en mi nota actual."*
   * *"¿Cuál es la complejidad $O(n)$ del método de pagos que escribí ayer en Java?"*
   * *"Busca en mis notas qué características de Swift lo hacen mejor que las alternativas multiplataforma."*

Al usar `vault QA`, la IA no inventa respuestas; busca en tus carpetas de `/wiki`, lee los metadatos YAML que el agente creó, y te da respuestas fundamentadas estrictamente en tus propios apuntes y proyectos.