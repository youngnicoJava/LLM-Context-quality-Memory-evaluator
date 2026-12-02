# Ruta de aprendizaje técnico — Sprint 01

## Propósito y estado

Esta ruta acompaña Research & Discovery y sirve para que la persona responsable del proyecto construya criterio técnico mientras investiga el problema. Es un plan propuesto: no implica que las actividades ya se hayan realizado ni que exista una solución técnica validada. Los ejercicios son artefactos aislados de aprendizaje; no forman parte del sistema de producción.

Las tecnologías aparecen como temas para entender y evaluar. Su inclusión aquí no es una decisión sobre la arquitectura del producto.

## Orden sugerido

| Etapa | Tema | Dependencias de aprendizaje | Resultado de aprendizaje |
|---|---|---|---|
| 0 | Fundamentos de Python y datos | Ninguna; ajustar profundidad a experiencia previa | Explicar tipos, funciones, estructuras, errores, módulos y lectura de datos simples. |
| 1 | Fundamentos de ML | Python básico, estadística elemental | Explicar datos, modelos, generalización, clasificación, métricas y límites. |
| 2 | Python para servicios y FastAPI | Python básico, HTTP y JSON | Explicar request/response, validación, contratos, errores y documentación de API. |
| 3 | Ingeniería de LLM y LLMOps | Conceptos de ML; APIs y evaluación | Explicar tokens, contexto, prompts, retrieval, evaluaciones, observabilidad, costo y riesgo. |
| 4 | Agentes, LangChain y LangGraph | Ingeniería de LLM y control de flujo | Distinguir llamada al modelo, workflow y agente; explicar estado, herramientas, límites y persistencia. |
| 5 | Automatización con n8n | APIs, webhooks y nociones de workflow | Explicar eventos, transformaciones, credenciales, errores y revisión humana. |
| 6 | MCP e integraciones | HTTP/JSON, herramientas y seguridad básica | Explicar clientes, servidores, tools, resources, prompts, transportes y límites de permisos. |

La secuencia es pedagógica, no una dependencia de producto. Python/FastAPI y n8n/MCP pueden estudiarse en paralelo si la experiencia previa lo permite. El orden puede adaptarse al tiempo disponible y a las preguntas que surjan del discovery.

## Esencial y opcional

**Esencial para el sprint:** vocabulario ML, fundamentos de Python/HTTP, cómo se comportan y evalúan los LLM, conceptos de workflow/agente, integraciones y seguridad básica. El objetivo es poder hacer preguntas y revisar evidencia, no construir un producto.

**Opcional o avanzado:** derivaciones matemáticas profundas, entrenamiento o fine-tuning, serving de modelos, despliegue y escalado, grafos multiagente, características avanzadas de cada framework, automatizaciones persistentes, OAuth completo y operación de servidores remotos MCP. Estudiarlos solo si una pregunta de discovery lo justifica.

## Método de estudio

Para cada módulo, registrar: fecha de inicio cuando ocurra, conceptos estudiados, respuestas propias a “qué es / qué no es”, ejercicio independiente, dudas y recursos consultados. Mantener las observaciones separadas de hipótesis y decisiones. No marcar una actividad como completada hasta realizarla.

## Criterio de aprendizaje

Al finalizar cada módulo, la persona debería poder explicar los conceptos en sus propias palabras, contrastar al menos una limitación y resolver el ejercicio propuesto. Esto mide comprensión de aprendizaje, no valida una necesidad de producto ni una hipótesis de investigación.

## Recursos y fecha de consulta

URLs oficiales o primarias revisadas el **2026-12-02**; las versiones y contenidos pueden cambiar.

- [Python Tutorial](https://docs.python.org/3/tutorial/) — lenguaje y conceptos base.
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course/) — conceptos, ejercicios, embeddings y sistemas ML.
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) — rutas, datos, validación y pruebas.
- [OpenAI API: Prompting](https://developers.openai.com/api/docs/guides/prompting) y [Evals](https://developers.openai.com/api/docs/guides/evals) — prompts y evaluación.
- [LangChain / LangGraph Learn](https://docs.langchain.com/oss/python/learn) — tutoriales y guías conceptuales.
- [n8n Docs](https://docs.n8n.io/) y [n8n Academy](https://learn.n8n.io/) — workflows e integraciones.
- [MCP: What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro) y [Specification](https://modelcontextprotocol.io/specification/2026-07-28) — protocolo y conceptos centrales.

## Seguimiento

- Estado del plan: **Propuesto; pendiente de ejecución.**
- Progreso: [Pendiente; actualizar solo a partir de actividades efectivamente realizadas.]
- Ajustes al orden: [Pendiente; documentar motivo y aprendizaje observado.]
