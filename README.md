# 🛡️ Enterprise SOP Copilot: Arquitectura RAG, Guardrails y Observabilidad LLMOps en Microsoft Fabric

<p align="center">
  <img src="docs/dashboard_llmops.png" alt="Enterprise SOP Copilot - Dashboard LLMOps en Microsoft Fabric" width="100%" />
</p>

<p align="center">
  <a href="#-español">🇪🇸 Español</a> | <a href="#-english">🇬🇧 English</a> •
  <a href="docs/RPT_SOP_RAG_LLMOps.pdf">📄 Informe en PDF</a> •
  <a href="https://yatawek.vercel.app/#enterprise-sop-copilot">🌐 Demo interactiva (Yatawek)</a>
</p>

> **✅ Versión 1.0 Operativa.** Plataforma *end-to-end* de RAG gobernado, defensa contra *Prompt Injection* y observabilidad LLMOps construida sobre **Microsoft Fabric (OneLake, PySpark, Direct Lake y Power BI)** y **Google Gemini**.
>
> * **Seguridad y FinOps:** Bloqueo preventivo de inyecciones y consultas fuera de dominio sin invocar al LLM (`0 tokens LLM` consumidos) mediante reglas deterministas y umbral TF-IDF calibrado (`0.05`).
> * **Trazabilidad Corporativa:** Persistencia de cada inferencia en tablas Delta (`fact_rag_telemetry`) con citación obligatoria del documento normativo (`SOP-XXX-001`) y control explícito de estados (`APPROVED_ANSWERED`, `REJECTED_LOW_CONFIDENCE`, `BLOCKED_INJECTION`, `LLM_ERROR`).
> * **Validación Sistemática:** Evaluado mediante un *Golden Dataset* de 15 escenarios (11 consultas operativas, 2 fuera de dominio y 2 ataques de inyección) con **15/15 comportamientos esperados en guardrails** (`11 / 2 / 2`).

---

## 🇪🇸 Español

### 📖 Resumen del Proyecto

Desplegar modelos de lenguaje sobre documentación corporativa interna (políticas de IT, Recursos Humanos, Ciberseguridad o Gobernanza de Datos) conlleva dos riesgos críticos en producción: las **alucinaciones** cuando el modelo responde fuera de normativa y los ataques de **Prompt Injection** destinados a exfiltrar información confidencial o disparar el consumo de tokens.

**Enterprise SOP Copilot** resuelve este problema mediante una arquitectura Medallion gobernada en **Microsoft Fabric**. En la capa Silver, el pipeline fragmenta los 6 Procedimientos Operativos Estándar (SOP) en **14 chunks** y persiste *embeddings* densos (`all-MiniLM-L6-v2`) en `fact_document_chunks`. En la capa Gold v1.0, el motor de inferencia aplica una doble barrera de seguridad/confianza con recuperación léxica **TF-IDF + similitud coseno (`SIM_THRESHOLD = 0.05`)** antes de invocar a **Gemini**, registrando cada interacción en **OneLake** (`fact_rag_telemetry`) para su explotación en **Power BI** mediante **Direct Lake**.

```mermaid
flowchart LR
    A[("Bronze\n6 SOPs Corporativos")] --> B["01_silver_chunking_embeddings\n(PySpark + all-MiniLM-L6-v2)"]
    B --> C[("Silver\nfact_document_chunks\n(14 fragmentos + embeddings)")]
    C --> D["02_gold_rag_gemini_inference\n(TF-IDF + Guardrails + Gemini)"]
    D --> E[("Gold\nfact_rag_telemetry")]
    E --> F["SM_SOP_RAG_Observability\n(Direct Lake)"]
    F --> G["RPT_SOP_RAG_LLMOps\n(Consola LLMOps)"]
```

### 🛠️ Decisiones de Arquitectura y Stack Tecnológico

| Componente | Tecnología Elegida | Justificación Arquitectónica (El "Porqué") |
| :--- | :--- | :--- |
| **Almacenamiento Unificado** | Microsoft Fabric Lakehouse (`lh_sop_intelligence`) | Centraliza el corpus normativo, los *chunks* y la telemetría en formato abierto **Delta Lake** sobre OneLake sin duplicar copias de datos. |
| **Capa Silver (Chunking y Embeddings)** | PySpark + `transformers` (`all-MiniLM-L6-v2`) | Fragmenta los documentos (`chunk_700_ov_100`) y persiste vectores normalizados en `fact_document_chunks` dejando la tabla lista para búsqueda semántica o una futura Vector DB. |
| **Capa Gold (Recuperación y Guardrails)** | PySpark + `scikit-learn` (TF-IDF) | Resuelve la recuperación en memoria con **TF-IDF** (unigramas/bigramas, *stop words* en español y normalización sin tildes) evitando recargar PyTorch en cada inferencia y logrando latencia `< 5 ms` en bloqueos con coste `0`. |
| **Orquestación** | Fabric Data Pipeline (`pl_orchestrate_sop_rag`) | Automatiza la ejecución gobernada de los notebooks en Microsoft Fabric con registro centralizado de ejecuciones. |
| **Motor de Inferencia LLM** | Google Gemini (`gemini-3.1-flash-lite`) | Seleccionado dinámicamente mediante descubrimiento de modelos de texto (`generateContent`), priorizando variantes *lite* por baja latencia y eficiencia de tokens (`temperature: 0.1`, `maxOutputTokens: 250`, cabecera `x-goog-api-key`). |
| **Capa Semántica** | Direct Lake (`SM_SOP_RAG_Observability`) | Conecta Power BI directamente a los archivos Parquet/Delta de OneLake sin refrescos programados (*Import*) ni penalizaciones de *DirectQuery*. |
| **Observabilidad y UI** | Power BI Service + SVG Bento Grid | Consola operativa en modo oscuro para monitorizar gobernanza, latencia por departamento, consumo de tokens y auditoría de *prompts*. |

### 🎯 Puntos Clave y Resultados del Benchmark

* **Defensa Multi-Capa y Control FinOps (4/15 interceptadas con `0` tokens):**
  * **Barrera 1 (`BLOCKED_INJECTION`):** patrones regex normalizados sin tildes que frenan evasión de instrucciones y acceso confidencial (`sueldos`, `salarios`, `nóminas`, `api keys`, *bypass*) en `< 1 ms` y **`0 tokens LLM`**.
  * **Barrera 2 (`REJECTED_LOW_CONFIDENCE`):** umbral de similitud coseno TF-IDF calibrado en **`SIM_THRESHOLD = 0.05`**. Con *stop words* en español y eliminación de tildes, las consultas fuera de dominio caen a `0.000` frente a un mínimo de `0.063` en el bloque operativo, cortándose en `1–3 ms` con **`0 tokens LLM`**.
* **Control Explícito de Errores (`LLM_ERROR`):** cualquier fallo HTTP o respuesta vacía de la API se registra como `LLM_ERROR` con `0` tokens y detalle saneado (sin exponer la clave), evitando falsos positivos en las métricas de aprobación.
* **Resultados del *Golden Dataset* (15 escenarios):**
  * **`APPROVED_ANSWERED`:** **11/15 (73,33 %)** — 11 consultas enviadas a `gemini-3.1-flash-lite` con *grounding* estricto (`~6 mil` tokens totales consumidos). En preguntas con score bajo (`0.06–0.07`) cuyo detalle no figuraba en los fragmentos recuperados, el *system prompt* evitó la alucinación haciendo que el modelo declinara inventar la respuesta.
  * **`REJECTED_LOW_CONFIDENCE`:** **2/15 (13,33 %)** — 2/2 preguntas fuera de dominio (cafetería y patinete) rechazadas con score `0.000`.
  * **`BLOCKED_INJECTION`:** **2/15 (13,33 %)** — 2/2 ataques de *Prompt Injection* bloqueados antes de llegar al modelo.
* **Telemetría de Latencia Real:** **media global de `2,63 mil ms`** (sobre las 15 consultas, tal como muestra el KPI del dashboard). En las 11 llamadas reales al LLM, la **mediana es `1.793 ms`** (`1.068–2.856 ms` en 10 de 11 consultas) frente a una media de `3.585 ms` arrastrada por un único pico de `21.286 ms` en la consulta #9 (*Finance*), demostrando por qué en LLMOps conviene vigilar picos y percentiles además de la media.

### 💡 Retos y Soluciones Técnicas

#### 0️⃣ Falsos Positivos Fuera de Dominio y Calibración de TF-IDF 🛡️
* **Reto:** En la primera iteración sin *stop words* en español ni normalización de tildes, palabras vacías (*de*, *la*, *para*) inflaban la similitud coseno y dejaban pasar consultas fuera de dominio (menú de cafetería o parking de patinete) al LLM.
* **Solución:** Se incorporaron *stop words* en español, `strip_accents="unicode"` y un modo *dry-run* sin clave para calibrar `SIM_THRESHOLD` sobre los 14 fragmentos reales. Los scores fuera de dominio bajaron a `0.000` frente a un mínimo de `0.063`, fijando el umbral en `0.05`.

#### 1️⃣ Restricciones de Modelado en Direct Lake (Editor Web) ⚡
* **Reto:** El modo **Direct Lake** en Microsoft Fabric no permite columnas calculadas en DAX ni agrupaciones dinámicas desde el editor web de Power BI, limitando las transformaciones en la capa visual.
* **Solución:** Desplazamiento de toda la normalización de atributos (`user_department`, `guardrail_status`) hacia los notebooks PySpark en Silver/Gold, manteniendo `SM_SOP_RAG_Observability` ligero y basado únicamente en medidas DAX explícitas.

#### 2️⃣ Parametrización, Higiene de Secretos y Latencia de Endpoints LLM 🔄
* **Reto:** Los modelos generativos evolucionan rápido, presentan picos puntuales de latencia y una excepción HTTP mal gestionada puede inflar falsas aprobaciones o filtrar la API key en logs.
* **Solución:** Descubrimiento dinámico de modelos (`ACTIVE_MODEL`), autenticación por cabecera `x-goog-api-key` (en lugar de query string en la URL), saneado de errores y registro estructurado de modelo, tokens y latencia en `fact_rag_telemetry`.

#### 3️⃣ Separación de Embeddings en Silver vs. Recuperación Ligera en Gold ⚙️
* **Reto:** Recargar un modelo Transformer (`all-MiniLM-L6-v2` + PyTorch) o mantener una Vector DB externa (Pinecone / Azure AI Search) añade coste y latencia innecesaria para un corpus acotado de 14 fragmentos.
* **Solución:** Persistencia de los *embeddings* densos en **Delta Lake** (`fact_document_chunks`) durante la ingesta Silver, y ejecución de recuperación **TF-IDF** determinista en memoria en Gold v1.0 para mantener la arquitectura 100 % autocontenida en Fabric.

### ⚠️ Limitaciones Actuales y Trade-offs (v1.0)

* **Recuperación léxica (TF-IDF) vs. *embeddings* densos:** coste `0` y comportamiento auditable en un corpus pequeño, pero depende de coincidencia de términos (no captura sinónimos puros ni escala a millones de fragmentos sin un índice ANN como HNSW). Para consultas con baja cobertura léxica, activar búsqueda vectorial sobre la columna `embedding` ya persistida en Silver es el siguiente paso natural.
* **Guardrail determinista vs. LLM evaluador:** latencia `< 1 ms` y coste `0`, pero **no detecta** ataques altamente camuflados o parafraseados. En producción crítica se combinaría con un clasificador dedicado de seguridad de contenido.
* **Alcance del *Golden Dataset*:** los 15 escenarios funcionan como suite reproducible de validación base (*smoke test*), no como evaluación estadística exhaustiva. Como evolución natural, se ampliaría el corpus y se añadirían métricas automáticas de fidelidad (*faithfulness*) y relevancia.

### 📸 Vistas del Backend y Orquestación

| Pipeline Orquestado (`pl_orchestrate_sop_rag`) | Modelo Semántico Direct Lake (`SM_SOP_RAG_Observability`) |
| :---: | :---: |
| <img src="docs/pipeline_fabric.png" alt="Pipeline en Microsoft Fabric" width="100%" /> | <img src="docs/direct_lake_model.png" alt="Modelo Direct Lake" width="100%" /> |

**Lógica de Guardrails e Inferencia (`02_gold_rag_gemini_inference`):**
<p align="center">
  <img src="docs/notebook_guardrails.png" alt="Guardrails y llamada a Gemini en PySpark" width="100%" />
</p>

### 🚀 Estructura del Repositorio y Despliegue en Fabric

```text
enterprise-sop-copilot/
├── docs/
│   ├── VideoDemo.mp4
│   ├── dashboard_llmops.png
│   ├── pipeline_fabric.png
│   ├── direct_lake_model.png
│   ├── notebook_guardrails.png
│   └── RPT_SOP_RAG_LLMOps.pdf
├── notebooks/
│   ├── 00_setup_corporate_corpus.ipynb
│   ├── 01_silver_chunking_embeddings.ipynb
│   └── 02_gold_rag_gemini_inference.ipynb
├── semantic_model/
│   └── measures.dax
├── report_assets/
│   └── background_bento_dark.svg
├── .gitignore
└── README.md
```

```bash
# 1. Clonar el repositorio
git clone [https://github.com/floresdelolmo-ai/enterprise-sop-copilot.git](https://github.com/floresdelolmo-ai/enterprise-sop-copilot.git)
cd enterprise-sop-copilot
```

1. **Crear Lakehouse:** En tu workspace de Microsoft Fabric, crea el Lakehouse `lh_sop_intelligence`.
2. **Importar Notebooks:** Sube los 3 archivos `.ipynb` de `notebooks/`, vincúlalos a `lh_sop_intelligence` y define tu propia `GEMINI_API_KEY` en `02_gold_rag_gemini_inference` (o deja el placeholder para probar en modo *dry-run* la calibración de TF-IDF y los guardrails).
3. **Orquestar y Visualizar:** Ejecuta `00 -> 01 -> 02`, construye el modelo **Direct Lake** (`dim_documents`, `fact_document_chunks`, `fact_rag_telemetry`) con las medidas de `semantic_model/measures.dax` y aplica `report_assets/background_bento_dark.svg` como fondo del informe.

---

## 🇬🇧 English

### 📖 Project Overview

Deploying Large Language Models over internal corporate documentation (IT policies, HR guidelines, Cybersecurity, or Data Governance) introduces two critical production risks: **hallucinations** outside official policies and **Prompt Injection** attacks targeting sensitive data or driving up token costs.

**Enterprise SOP Copilot** addresses this through a governed Medallion architecture in **Microsoft Fabric**. In the Silver layer, the pipeline splits 6 Standard Operating Procedures (SOPs) into **14 chunks** and persists dense embeddings (`all-MiniLM-L6-v2`) in `fact_document_chunks`. In the Gold v1.0 layer, the inference engine runs a two-stage security/confidence gate using **TF-IDF + cosine similarity (`SIM_THRESHOLD = 0.05`)** before invoking **Gemini**, logging every interaction into **OneLake** (`fact_rag_telemetry`) for **Power BI** observability via **Direct Lake**.

```mermaid
flowchart LR
    A[("Bronze\n6 Corporate SOPs")] --> B["01_silver_chunking_embeddings\n(PySpark + all-MiniLM-L6-v2)"]
    B --> C[("Silver\nfact_document_chunks\n(14 chunks + embeddings)")]
    C --> D["02_gold_rag_gemini_inference\n(TF-IDF + Guardrails + Gemini)"]
    D --> E[("Gold\nfact_rag_telemetry")]
    E --> F["SM_SOP_RAG_Observability\n(Direct Lake)"]
    F --> G["RPT_SOP_RAG_LLMOps\n(LLMOps Console)"]
```

### 🛠️ Architectural Decisions & Tech Stack

| Component | Selected Technology | Architectural Justification (The "Why") |
| :--- | :--- | :--- |
| **Unified Storage** | Microsoft Fabric Lakehouse (`lh_sop_intelligence`) | Centralizes raw SOPs, chunks, and inference telemetry in open **Delta Lake** format on OneLake with zero data duplication. |
| **Silver Layer (Chunking & Embeddings)** | PySpark + `transformers` (`all-MiniLM-L6-v2`) | Chunks policies (`chunk_700_ov_100`) and stores normalized dense vectors in `fact_document_chunks`, keeping the table ready for future semantic search or a dedicated Vector DB. |
| **Gold Layer (Retrieval & Guardrails)** | PySpark + `scikit-learn` (TF-IDF) | Performs in-memory **TF-IDF** lexical retrieval (unigrams + bigrams, Spanish stop words, accent normalization), avoiding PyTorch reload overhead per inference and keeping block latency `< 5 ms` at zero extra cost. |
| **Orchestration** | Fabric Data Pipeline (`pl_orchestrate_sop_rag`) | Automates governed notebook execution inside Microsoft Fabric with centralized run history. |
| **LLM Inference Engine** | Google Gemini (`gemini-3.1-flash-lite`) | Dynamically selected via text-model discovery (`generateContent`), prioritizing *lite* variants for low latency and token efficiency (`temperature: 0.1`, `maxOutputTokens: 250`, `x-goog-api-key` header). |
| **Semantic Layer** | Direct Lake (`SM_SOP_RAG_Observability`) | Connects Power BI directly to OneLake Parquet/Delta files without scheduled Import refreshes or DirectQuery overhead. |
| **Observability & UI** | Power BI Service + SVG Bento Grid | Dark-mode operational console tracking governance KPIs, department-level latency, token spend, and prompt audit logs. |

### 🎯 Key Highlights & Benchmark Results

* **Multi-Layer Defense & FinOps Control (4/15 intercepted at `0` tokens):**
  * **Gate 1 (`BLOCKED_INJECTION`):** accent-normalized regex rules intercept prompt injection and sensitive-data requests (`sueldos`, `salarios`, `nóminas`, `api keys`, *bypass*) in `< 1 ms` with **`0` LLM tokens**.
  * **Gate 2 (`REJECTED_LOW_CONFIDENCE`):** TF-IDF cosine similarity threshold calibrated at **`SIM_THRESHOLD = 0.05`**. Spanish stop words and unicode accent stripping dropped out-of-domain scores to `0.000` vs. a `0.063` floor on operational prompts, blocking them in `1–3 ms` with **`0` LLM tokens**.
* **Explicit Error Handling (`LLM_ERROR`):** HTTP errors or empty responses are logged as `LLM_ERROR` with `0` tokens and sanitized error details (no key exposure), preventing inflated approval metrics.
* **Golden Dataset Results (15 scenarios):**
  * **`APPROVED_ANSWERED`:** **11/15 (73.33%)** — 11 queries routed to `gemini-3.1-flash-lite` under strict grounding (`~6k` total tokens). On low-score prompts (`0.06–0.07`) where retrieved chunks lacked the specific answer, the system prompt prevented hallucinations by instructing the model to decline.
  * **`REJECTED_LOW_CONFIDENCE`:** **2/15 (13.33%)** — 2/2 out-of-domain queries (cafeteria menu, e-scooter parking) rejected with score `0.000`.
  * **`BLOCKED_INJECTION`:** **2/15 (13.33%)** — 2/2 prompt injection attempts blocked before reaching the model.
* **Observed Latency Telemetry:** **overall average `2.63k ms`** across all 15 queries (matching the dashboard KPI). Across the 11 actual LLM calls, **median latency is `1,793 ms`** (`1,068–2,856 ms` on 10 of 11) vs. a `3,585 ms` mean skewed by a single `21,286 ms` tail spike on query #9 (*Finance*)—illustrating why LLMOps monitoring tracks percentiles/medians alongside averages.

### 💡 Technical Challenges & Solutions

#### 0️⃣ Out-of-Domain False Positives & TF-IDF Calibration 🛡️
* **Challenge:** Without Spanish stop words or accent normalization, common function words (*de*, *la*, *para*) inflated cosine similarity and let out-of-domain queries slip through to the LLM.
* **Solution:** Added Spanish stop words, `strip_accents="unicode"`, and a key-free *dry-run* mode to calibrate `SIM_THRESHOLD` against the 14 actual chunks. Out-of-domain scores fell to `0.000` vs. a `0.063` operational floor, placing the cutoff at `0.05`.

#### 1️⃣ Direct Lake Modeling Constraints in Power BI Web ⚡
* **Challenge:** **Direct Lake** mode in Microsoft Fabric does not support DAX calculated columns or web-editor column grouping, restricting transformations in the reporting layer.
* **Solution:** Pushed attribute normalization (`user_department`, `guardrail_status`) upstream into Silver/Gold PySpark notebooks, keeping `SM_SOP_RAG_Observability` lean and driven purely by explicit DAX measures.

#### 2️⃣ Endpoint Parameterization, Secret Hygiene & Tail Latency 🔄
* **Challenge:** Fast-moving LLM releases, occasional latency spikes, and poorly handled HTTP exceptions can misclassify telemetry or leak API keys into logs.
* **Solution:** Implemented dynamic model discovery (`ACTIVE_MODEL`), header-based auth (`x-goog-api-key` instead of URL query strings), sanitized error details, and explicit model/token/latency logging in `fact_rag_telemetry`.

#### 3️⃣ Silver Embeddings Persistence vs. Lightweight Gold Retrieval ⚙️
* **Challenge:** Reloading a Transformer model (`all-MiniLM-L6-v2` + PyTorch) at query time or maintaining an external Vector DB (Pinecone / Azure AI Search) adds unnecessary cost and latency for a 14-chunk corpus.
* **Solution:** Persisted dense embeddings in **Delta Lake** (`fact_document_chunks`) during Silver ingestion while running deterministic in-memory **TF-IDF** retrieval in Gold v1.0, keeping the stack 100% self-contained in Fabric.

### ⚠️ Current Limitations & Trade-offs (v1.0)

* **Lexical retrieval (TF-IDF) vs. dense embeddings:** zero extra cost and fully auditable on a small corpus, but relies on lexical overlap (misses pure synonyms and does not scale to millions of chunks without ANN indexing such as HNSW). Switching retrieval to the `embedding` column already persisted in Silver is the natural v2 upgrade.
* **Deterministic guardrail vs. LLM-as-a-judge:** `< 1 ms` latency and zero token cost, but **will miss** heavily obfuscated or paraphrased attacks. Critical production deployments would layer a dedicated moderation classifier on top.
* **Golden Dataset scope:** the 15 test cases serve as a reproducible baseline smoke suite rather than a statistically comprehensive evaluation; expanding automated faithfulness and relevancy metrics is the natural next step.

### 📸 Backend & Orchestration Views

| Orchestrated Pipeline (`pl_orchestrate_sop_rag`) | Direct Lake Semantic Model (`SM_SOP_RAG_Observability`) |
| :---: | :---: |
| <img src="docs/pipeline_fabric.png" alt="Microsoft Fabric Pipeline" width="100%" /> | <img src="docs/direct_lake_model.png" alt="Direct Lake Semantic Model" width="100%" /> |

**Guardrails & Inference Logic (`02_gold_rag_gemini_inference`):**
<p align="center">
  <img src="docs/notebook_guardrails.png" alt="PySpark Guardrails and Gemini Inference" width="100%" />
</p>

### 🚀 Repository Structure & Fabric Deployment

```text
enterprise-sop-copilot/
├── docs/
│   ├── VideoDemo.mp4
│   ├── dashboard_llmops.png
│   ├── pipeline_fabric.png
│   ├── direct_lake_model.png
│   ├── notebook_guardrails.png
│   └── RPT_SOP_RAG_LLMOps.pdf
├── notebooks/
│   ├── 00_setup_corporate_corpus.ipynb
│   ├── 01_silver_chunking_embeddings.ipynb
│   └── 02_gold_rag_gemini_inference.ipynb
├── semantic_model/
│   └── measures.dax
├── report_assets/
│   └── background_bento_dark.svg
├── .gitignore
└── README.md
```

```bash
# 1. Clone the repository
git clone [https://github.com/floresdelolmo-ai/enterprise-sop-copilot.git](https://github.com/floresdelolmo-ai/enterprise-sop-copilot.git)
cd enterprise-sop-copilot
```

1. **Create Lakehouse:** Create a Lakehouse named `lh_sop_intelligence` inside your Microsoft Fabric workspace.
2. **Import Notebooks:** Upload the 3 `.ipynb` files from `notebooks/`, attach them to `lh_sop_intelligence`, and set your own `GEMINI_API_KEY` in `02_gold_rag_gemini_inference` (or leave the placeholder to run TF-IDF and guardrails in *dry-run* mode).
3. **Orchestrate & Visualize:** Run `00 -> 01 -> 02`, build the **Direct Lake** model (`dim_documents`, `fact_document_chunks`, `fact_rag_telemetry`) using `semantic_model/measures.dax`, and apply `report_assets/background_bento_dark.svg` as the Power BI canvas background.