# Agentes, LangChain y LangGraph

## Relevancia para el proyecto

Investigar memoria y contexto puede llevar a examinar sistemas que llaman modelos, herramientas y flujos con estado. Entender primero los conceptos de workflow, control, estado y límites ayuda a evaluar ejemplos de agentes sin confundir una librería con el problema que se quiere resolver. LangChain y LangGraph son referencias de estudio, no decisiones de arquitectura.

## Progresión de temas

### Esencial — conceptos antes que frameworks
1. Llamada a un modelo frente a workflow determinista frente a agente con decisiones dinámicas.
2. Herramientas, argumentos, resultados y efectos secundarios.
3. Estado explícito, historial de conversación y datos persistentes: diferencias.
4. Control de flujo, condiciones, límites de iteración y condiciones de parada.
5. Errores, reintentos, idempotencia y límites de confianza.
6. Revisión humana, permisos mínimos y pruebas de tareas completas.

### Esencial — conocer las abstracciones
1. LangChain: componentes y abstracciones para conectar modelos, prompts, parsers y tools.
2. LangGraph: nodos, aristas, estado compartido y ejecución como grafo.
3. Inspección del estado, persistencia/checkpointing y reanudación como conceptos.
4. Evaluar trazas y resultados sin asumir que un flujo con más agentes es mejor.

### Opcional / avanzado
- Multi-agent, subgraphs, memoria de largo plazo y stores.
- Streaming, ejecución durable, interrupciones y human-in-the-loop.
- Observabilidad, tracing y despliegue gestionado.
- Frameworks alternativos y sus trade-offs.

## Al terminar, poder explicar

- Por qué no toda llamada a un LLM es un agente.
- Qué decisiones toma el modelo y qué control conserva el programa.
- Qué datos pertenecen al estado de ejecución, al historial y a una memoria de largo plazo.
- Qué puede salir mal con herramientas que producen efectos externos.
- Qué aportan LangChain/LangGraph y qué conceptos siguen siendo independientes del framework.

## Ejercicio independiente

Dibujar un workflow hipotético de evaluación de una pregunta y un conjunto de fragmentos usando nodos escritos en lenguaje natural. Marcar entradas, estado, salidas, puntos de fallo, límites de iteración y pasos que requerirían aprobación humana. Luego comparar el diagrama con una guía oficial de LangGraph; no conectar herramientas reales ni datos del producto.

## Recursos oficiales / primarios

Consultados el **2026-12-02**:
- [LangChain / LangGraph Learn](https://docs.langchain.com/oss/python/learn) — tutoriales y guías conceptuales, incluidas memoria y context engineering.
- [LangGraph: Thinking in LangGraph](https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph) — descomposición de un proceso en nodos, estado y transiciones.
- [OpenAI API: Agents](https://developers.openai.com/api/docs/guides/agents) — conceptos de agentes, herramientas, estado y evaluación en una implementación de proveedor.

## Estado de aprendizaje

**Pendiente.** No se registraron actividades completadas ni resultados de aprendizaje.
