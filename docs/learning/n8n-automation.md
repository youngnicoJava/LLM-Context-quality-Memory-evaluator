# Automatización con n8n

## Relevancia para el proyecto

n8n permite estudiar visualmente workflows e integraciones, lo cual puede ayudar a entender triggers, APIs, transformaciones y manejo de fallos relevantes para investigaciones de factibilidad. Evaluarlo como tema de aprendizaje no significa que se seleccione para el producto, ni que se vaya a automatizar un proceso de producción.

## Progresión de temas

### Esencial — fundamentos
1. Workflow, trigger, acción y datos que pasan entre nodos.
2. Ejecución secuencial, ramas, condiciones y sub-workflows.
3. HTTP Request, JSON, mapeo/transformación y webhooks.
4. Manejo de errores, reintentos, ejecuciones y depuración.
5. Credenciales, permisos, manejo de datos sensibles y revisión humana.
6. Diferencias generales entre servicio alojado y autohospedado; evaluar implicaciones sin elegir modalidad.

### Opcional / avanzado
- Nodos AI, agents y herramientas; primero comprender el flujo que encapsulan.
- Nodos personalizados, expresiones complejas y código embebido.
- Source control, entornos, escalado, colas, observabilidad y hardening de instancia.
- Conectores MCP disponibles en n8n y limitaciones de versión.

## Al terminar, poder explicar

- Cómo un evento inicia una ejecución y cómo los datos se transforman entre nodos.
- Cómo distinguir error de datos, fallo temporal y fallo de configuración.
- Por qué credenciales y datos de ejecución requieren controles.
- Qué parte aporta la automatización visual y qué parte sigue siendo una decisión de negocio.
- Qué evidencia haría falta para recomendar o descartar n8n en cualquier escenario futuro.

## Ejercicio independiente

En una instancia local o un diseño de papel, modelar un flujo de juguete que tome un evento manual, valide un JSON sintético y lo envíe a un destino simulado. Añadir una rama de error y documentar qué datos quedan en el historial de ejecución. No usar credenciales de trabajo, datos personales, webhooks públicos ni servicios productivos. El ejercicio puede ser solo un diagrama si no corresponde instalar herramientas.

## Recursos oficiales / primarios

Consultados el **2026-12-02**:
- [n8n Documentation](https://docs.n8n.io/) — conceptos, quickstarts, integraciones y AI.
- [n8n Academy](https://learn.n8n.io/) — cursos de workflows esenciales, integraciones, AI y testing.
- [n8n: Data mapping](https://docs.n8n.io/data/data-mapping/) — estructura y mapeo de datos.
- [n8n: Error handling](https://docs.n8n.io/flow-logic/error-handling/) — tratamiento de errores en workflows.

## Estado de aprendizaje

**Pendiente.** No se registraron actividades completadas ni resultados de aprendizaje.
