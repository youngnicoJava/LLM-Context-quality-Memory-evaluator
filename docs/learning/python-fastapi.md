# Python y FastAPI — conceptos antes que framework

## Relevancia para el proyecto

Python aparece en muchas herramientas de datos, ML y LLM; FastAPI es un ejemplo útil para aprender cómo se exponen contratos HTTP en servicios Python. Estos conocimientos permiten leer documentación y prototipos de investigación futuros. No implican que Python o FastAPI se hayan elegido para producción.

## Progresión de temas

### Esencial — Python
1. Valores, tipos, variables, expresiones y estructuras de control.
2. Listas, diccionarios, funciones, argumentos y retorno.
3. Módulos, paquetes y lectura de archivos estructurados como JSON/CSV.
4. Excepciones, validación de entradas y separación de responsabilidades.
5. Tipado gradual y modelos de datos como ayuda para hacer contratos explícitos.

### Esencial — web y FastAPI
1. HTTP: métodos, rutas, headers, status codes y cuerpos JSON.
2. Cliente/servidor, request/response, síncrono y asíncrono en términos generales.
3. API como contrato: esquemas, validación, errores previsibles y documentación OpenAPI.
4. FastAPI como framework: rutas, modelos de entrada/salida, dependencias y pruebas.
5. Diferencia entre servidor local de aprendizaje, servicio desplegado y sistema productivo.

### Opcional / avanzado
- Concurrencia asyncio en profundidad, streaming, middleware y background tasks.
- Autenticación/autorización completa, OAuth, rate limiting y hardening.
- Bases de datos, colas, observabilidad y despliegue.
- Arquitecturas de servicios y escalado.

## Al terminar, poder explicar

- Qué hace el lenguaje y qué agrega un framework web.
- Cómo una petición HTTP se convierte en datos validados y una respuesta.
- Por qué los errores de contrato deben ser explícitos.
- Qué documenta OpenAPI y qué no demuestra acerca de la corrección del servicio.
- Por qué un ejercicio local no equivale a diseñar ni operar una API de producción.

## Ejercicio independiente

Diseñar en papel o en un notebook descartable un contrato JSON hipotético para enviar una pregunta y una lista de fragmentos de contexto, junto con un esquema de respuesta. Después, describir cómo validaría entradas incorrectas y qué status codes serían comprensibles. Opcionalmente recrear el contrato en una API local de juguete sin conexión con el producto y eliminarla al cerrar el ejercicio.

## Recursos oficiales / primarios

Consultados el **2026-12-02**:
- [The Python Tutorial](https://docs.python.org/3/tutorial/) — tipos, control de flujo, funciones, estructuras, módulos, errores y paquetes.
- [Python: asyncio](https://docs.python.org/3/library/asyncio.html) — referencia avanzada para concurrencia asíncrona.
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) — tutorial oficial paso a paso.
- [FastAPI First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/) — endpoints, OpenAPI y primera aplicación.
- [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/) — pruebas de endpoints.

## Estado de aprendizaje

**Pendiente.** No se registraron actividades completadas ni resultados de aprendizaje.
