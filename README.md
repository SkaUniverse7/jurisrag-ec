# jurisrag-ec
RAG + extracción estructurada sobre expedientes SATJE (Ecuador)

# JurisRAG-EC: Extracción estructurada y QA sobre expedientes SATJE (Ecuador)

[![Open In Colab (Drive)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Rip5P5h3MwzbuTy8-8SJGfEUELI57Xvo?usp=sharing)
[![Open In Colab (GitHub)](https://img.shields.io/badge/Open%20from-GitHub-black?logo=googlecolab)](https://colab.research.google.com/github/SkaUniverse7/jurisrag-ec/blob/main/notebooks/Proyecto_Final_Scarlett_Abalco.ipynb)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red.svg)
![FAISS](https://img.shields.io/badge/FAISS-cpu-orange.svg)

**JurisRAG-EC** convierte expedientes **PDF** del **SATJE** en una base consultable con:
1) **RAG**: búsqueda semántica + lector de respuestas en español,  
2) **Extracción estructurada**: jueces, fiscales, defensores, procesados, fechas y bloque **RESUELVE**,  
3) **Clasificación** de la decisión (*culpable / favorable / indeterminado*) con un **MLP** ligero.

**Conjunto**: 10 PDFs → 89 casos → 6 875 *chunks* (MiniLM 384d).  
**Métricas (test 25 % estratificado)**: Accuracy **0.75**, Precision **0.75**, Recall **1.00**, F1 **0.857** (clase “culpable”).

---

## Reproducir en 1 clic
1. Abre **Open In Colab (Drive)** (arriba) para ejecutar el notebook original.  
   > Alternativa: **Open In Colab (GitHub)** abre la copia en este repositorio.
2. (Opcional) `Entorno de ejecución → Cambiar tipo de entorno → GPU`.  
3. **Ejecuta todo**: instala dependencias, procesa PDFs, crea índice **FAISS**, corre **RAG** + reglas y entrena el **MLP**.  
4. Artefactos en `/content/jurisrag_ec/` (Colab): `faiss.index`, `chunks.jsonl`, `casos_estructurados.csv/jsonl`, `clf_minilm.pt`, `clf_meta.json`.

---

## Arquitectura (resumen)
- **Preprocesamiento**: PyPDF2; separación en *casos* por “No. de proceso” con ~600 caracteres de contexto.  
- **Indexación**: *chunks* ~1024 chars (overlap 160), **MiniLM** multilingüe (384d), **FAISS** `IndexFlatIP`.  
- **RAG**: consulta → top-k pasajes → **BERT-es (SQuAD2)** extrae **span** exacto + contexto y metadatos (doc/proceso).  
- **Reglas**: regex robustas para actores/fechas; captura del bloque **RESUELVE**.  
- **Clasificador**: **MLP** (384→128→1, Dropout 0.2) sobre *embeddings* del **RESUELVE**.

---

## Preguntas de ejemplo (RAG)
- “¿Quién fue el juez o jueza?”  
- “¿Quiénes fueron los procesados?”  
- “¿Cuál fue la sentencia?”  
- “¿Fecha de la primera citación?”

Cada respuesta entrega **span + contexto + metadatos** para auditoría.

---

## Datos, ética y licencia
- Documentos de **fuentes públicas del SATJE** (Consejo de la Judicatura).  
- Este repo **no** incluye PDFs; el usuario los aporta al ejecutar.  
- Recomendado en uso real: anonimización, trazabilidad y revisión humana (*human-in-the-loop*).  
- **Licencia:** MIT (ver `LICENSE`).

---

### Citar
> Abalco, A. *JurisRAG-EC: Extracción estructurada y respuestas sobre expedientes judiciales en PDF del SATJE (Ecuador)*, 2025.

