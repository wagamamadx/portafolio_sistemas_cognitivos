# Portafolio — Sistemas cognitivos aplicados a industria

Siete proyectos en Python explorando distintas piezas de lo que necesita un sistema
cognitivo empresarial real: procesamiento de lenguaje natural, embeddings, grafos de
conocimiento, razonamiento, y todo lo que hace falta para que algo así sobreviva en
producción, no solo en un notebook.

Cada proyecto ataca un problema genuinamente distinto — no son variaciones del mismo
ejercicio. Todos los datos son ficticios, pensados para un caso de uso industrial
genérico; ninguno está basado en, ni representa, información de una empresa real.

Cada repo tiene su propio README con arquitectura, resultados de evaluación reales, y
las limitaciones que encontré armándolo — documentadas tal como salieron, no maquilladas.

---

## Los proyectos

### 🔍 [siderurgica-cognitive-system](https://github.com/wagamamadx/siderurgica-cognitive-system)
Búsqueda semántica sobre documentación técnica: NLP, embeddings (TF-IDF+SVD) y un grafo
de conocimiento para encontrar la información correcta, no solo texto parecido.

### 🧠 [siderurgica-diagnostic-copilot](https://github.com/wagamamadx/siderurgica-diagnostic-copilot)
Razonamiento multi-hop sobre un grafo causal, más síntesis generativa (LLM) con fallback
extractivo automático, y monitoreo que detecta cuándo la calidad del sistema se degrada
en el tiempo.

### ☁️ [siderurgica-production-api](https://github.com/wagamamadx/siderurgica-production-api)
Servicio expuesto vía API con backend de embeddings intercambiable (con fallback si la
API externa falla) y versionado del conocimiento, para que el sistema nunca responda con
información marcada como no vigente.

### ⚖️ [siderurgica-conflict-resolver](https://github.com/wagamamadx/siderurgica-conflict-resolver)
Detecta cuándo dos fuentes de conocimiento se contradicen entre sí, resuelve por
autoridad de la fuente cuando es posible, y manda a revisión humana cuando no puede
decidir con confianza — en vez de inventar una respuesta.

### 🏷️ [siderurgica-entity-resolver](https://github.com/wagamamadx/siderurgica-entity-resolver)
Reconoce que menciones con nombres distintos ("EAF", "horno de arco eléctrico") se
refieren a la misma entidad, sin confundir dos equipos reales que solo comparten una
palabra en común.

### 💬 [siderurgica-clarification-assistant](https://github.com/wagamamadx/siderurgica-clarification-assistant)
Detecta cuándo una pregunta es genuinamente ambigua y pide aclaración en vez de adivinar
— usando Claude vía API cuando está disponible, con fallback offline si no.

### 📄 [siderurgica-document-ingestion](https://github.com/wagamamadx/siderurgica-document-ingestion)
Extrae y estructura conocimiento desde archivos reales y desordenados: PDF con tablas
mezcladas con texto, Word con formato inconsistente, y exports de texto con
delimitadores que cambian línea a línea.

---

## Cómo está construido cada uno

Python puro o con dependencias mínimas (scikit-learn, networkx, FastAPI según el caso),
sin frameworks de alto nivel que abstraigan la lógica — la idea era entender y poder
explicar cada pieza, no ensamblar componentes de una librería.

Todos incluyen tests automatizados, un script de evaluación con métricas cuantitativas
reales, y una sección de limitaciones conocidas en el README — porque un resultado
perfecto sin matices dice menos que un resultado real con sus límites explicados.
