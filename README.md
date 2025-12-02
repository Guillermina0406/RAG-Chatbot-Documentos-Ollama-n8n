# 🤖 RAG-Chatbot-Documentos-Ollama-n8n

## 🌟 Resumen del Proyecto

Implementación robusta de un Chatbot de Preguntas y Respuestas (Q&A) utilizando la arquitectura **Retrieval-Augmented Generation (RAG)**. Este sistema permite a los usuarios interactuar con documentos extensos (como PDFs o manuales) y obtener respuestas precisas **basadas exclusivamente** en el contenido indexado.

El flujo demuestra el despliegue de soluciones de IA de **código abierto (Open-Source)** en un entorno de automatización (n8n).

---

## 1. El Desafío (*The Challenge*)

El principal desafío era crear un mecanismo para extraer información de documentos no estructurados y de gran tamaño, garantizando la **precisión** de las respuestas. Depender únicamente de Modelos de Lenguaje Grande (LLMs) genéricos puede llevar a la "alucinación" (respuestas inventadas).

El objetivo fue construir un chatbot que:

* Pudiera procesar un documento binario (como un PDF) y hacerlo consultable.
* Respondiera usando *solo* el texto del documento cargado.
* Operara con modelos de IA **autoalojados (self-hosted)** para mayor control y privacidad.

## 2. La Solución (*The Solution*)

Se implementó un flujo de **Generación Aumentada por Recuperación (RAG)** completo y modular en **n8n**, utilizando el conjunto de nodos de **LangChain** para la orquestación.

### Arquitectura del Flujo

1.  **Carga y Procesamiento:** El documento binario se recibe y se procesa.
2.  **Fragmentación (*Splitting*):** El nodo `Token Splitter` divide el texto en "chunks" de **500 caracteres** con un solapamiento de **50**. Esto optimiza la búsqueda semántica.
3.  **Vectorización:** El modelo `nomic-embed-text:latest` (a través de **Ollama**) crea los *embeddings* (representaciones numéricas) de cada fragmento de texto.
4.  **Almacenamiento:** Los *embeddings* se insertan en la base de datos vectorial **Qdrant**, utilizando el ID de la sesión (`sessionId`) como nombre de la colección.
5.  **Consulta (Agente de IA):** Cuando el usuario hace una pregunta, un **AI Agent** orquestador determina si debe usar una **herramienta** para responder.
6.  **Recuperación:** La herramienta (nodo `Answer questions with a vector store`) utiliza el Vector Store de Qdrant y un modelo LLM
