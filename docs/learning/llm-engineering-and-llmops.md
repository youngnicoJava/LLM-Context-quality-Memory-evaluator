# Ingeniería de LLM y LLMOps

## Relevancia para el proyecto

Una evaluación de contexto o memoria puede interactuar con sistemas probabilísticos cuyo comportamiento depende de la entrada, el modelo y la configuración. Comprender tokens, prompts, retrieval, evaluación, trazas, variación, costo y seguridad ayuda a investigar qué se podría medir y cuáles son los límites de una conclusión. No presupone que el proyecto use un proveedor, RAG, embeddings o un modelo propio.

## Progresión de temas

### Esencial — fundamentos
1. Diferenciar modelo, interfaz/API, prompt, contexto de entrada y salida.
2. Tokens y ventanas de contexto: límites y diferencias entre modelos.
3. Muestreo y variabilidad: por qué respuestas pueden cambiar; reproducibilidad práctica.
4. Structured outputs y validación: formato solicitado frente a garantía semántica.
5. Context engineering: selección, orden y procedencia de la información que se envía.
6. Embeddings y retrieval como conceptos; similitud no equivale automáticamente a relevancia o verdad.
7. RAG y memoria: separar datos recuperados, historial de interacción y estado persistente.
8. Evals: tarea, dataset, criterios, baseline, evaluador, análisis de error y límites.
9. LLMOps a nivel conceptual: versionado, trazas, latencia, costos, fallos, privacidad y monitoreo.
10. Seguridad: prompt injection, exposición de datos, salidas no confiables y revisión humana según riesgo.

### Opcional / avanzado
- Fine-tuning y distillation; cuándo investigar antes de proponerlos.
- Evaluadores basados en LLM, agreement y calibración.
- Tests adversariales, red teaming, experimentos estadísticos y evaluación continua.
- Optimización de serving, caching y rendimiento.
- Comparación multi-proveedor y evaluación multimodal.

## Al terminar, poder explicar

- Cómo cambia una solicitud al variar prompt, contexto, modelo o parámetros.
- Qué diferencia hay entre guardar memoria, recuperar documentos y entregar contexto al modelo.
- Por qué una medida automática necesita definición operacional y validación contra tareas relevantes.
- Qué debe contener un conjunto de evaluación y cómo prevenir leakage.
- Qué información puede revelar una traza y por qué gobernar acceso y retención.
- Por qué los ejemplos documentados por un proveedor son guías, no evidencia de que su producto sea apropiado aquí.

## Ejercicio independiente

Preparar un conjunto **sintético y pequeño** de casos de pregunta/contexto, con respuestas esperadas o criterios escritos antes de evaluar. Comparar manualmente dos variantes de prompt o selección de contexto; registrar fallos, variación y límites. Si se usa un servicio de modelo, hacerlo solo con datos públicos/sintéticos, anotar proveedor/modelo/fecha y evitar tratar la muestra como benchmark validado.

## Recursos oficiales / primarios

Consultados el **2026-12-02**:
- [OpenAI: Prompting](https://developers.openai.com/api/docs/guides/prompting) — diseño de prompts.
- [OpenAI: Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) — técnicas y contexto de entrada.
- [OpenAI: Evals](https://developers.openai.com/api/docs/guides/evals) — diseñar y ejecutar evaluaciones.
- [OpenAI: Model optimization](https://developers.openai.com/api/docs/guides/model-optimization) — ejemplos de ciclo prompt/evaluación.
- [OpenAI: Embeddings](https://developers.openai.com/api/docs/guides/embeddings) y [Retrieval](https://developers.openai.com/api/docs/guides/retrieval) — conceptos de búsqueda semántica.
- [Google ML Crash Course: Large Language Models](https://developers.google.com/machine-learning/crash-course/llm) — conceptos de LLM.

## Estado de aprendizaje

**Pendiente.** No se registraron actividades completadas ni resultados de aprendizaje.
