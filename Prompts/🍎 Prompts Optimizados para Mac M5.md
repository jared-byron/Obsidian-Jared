**1. El Prompt de "Arranque en Frío" (Versión Mac/Cloud)**

> "Lee mi contrato en `/Users/jaredbyron/Documents/Obsidian/Jared Byron/CLAUDE.md`. Eres mi asistente UNAM. Regla Cero activa. **Directiva Mac:** Usa respuestas concisas y evita explicaciones redundantes para no agotar nuestra cuota de API (Rate Limit). Confirma que estás listo."

**2. Ingesta con Conectividad (El comando `ingest` Anti-Bloqueo)**

> "Ejecuta `ingest` sobre `raw/[nombre_archivo.md]`. **Prevención de Rate Limit:** Si el archivo es muy denso, procésalo en bloques y avísame.
> 
> 1. Aplica Verificación x3 para lógica y teoremas.
>     
> 2. Clasifica en `wiki/academia/semestre_01/` (o la que corresponda) con YAML Frontmatter.
>     
> 3. Vincula conceptos a `index.md` y actualiza el MOC respectivo."
>     

**3. Ingesta Masiva (El comando `bulk ingest` Seguro)**

> "Detecto varios archivos en `/raw`. Ejecuta `bulk ingest`. **Regla Crítica:** Procesa de uno en uno y avísame entre cada archivo para evitar el bloqueo por TPM (Tokens Per Minute) de Google. Clasifícalos, aplica Protocolo x3 y resume en `log.md` al final."

**4. El "Cerebro Central" (Update `index.md`)**

> "Escanea `wiki/` y actualiza `index.md`. Mantén la jerarquía del Plan 2013. Para ahorrar tokens en esta actualización, solo genera las líneas de texto que hayan cambiado o los nuevos proyectos (ej. `app_finanzas_papa`), no me reescribas el archivo completo en el chat si no es necesario."

**5. El "Lector de Matemáticas" (LaTeX Riguroso)**

> "Procesa este fragmento técnico. Convierte las matemáticas a sintaxis LaTeX rigurosa (usa `$$`). Aplica Verificación x3 impecable. _Nota: Estoy usando Gemini Pro en la nube para esto, confío en tu razonamiento lógico avanzado para no alucinar los teoremas._"

**6. Ingeniería y Algoritmia (El comando `dev` para iOS/Java)**

> "Resuelve este problema: [Descripción].
> 
> 1. Código listo para Execute Code. (Prioriza Swift nativo o Java según el caso).
>     
> 2. Análisis Big O explícito.
>     
> 3. Explica la lógica de negocio para la app de mi papá (tandas/gastos).
>     
> 4. Crea la nota en `wiki/proyectos_dev/`."
>