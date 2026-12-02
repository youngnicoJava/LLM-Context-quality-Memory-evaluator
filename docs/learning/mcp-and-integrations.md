# MCP e integraciones

## Relevancia para el proyecto

El discovery incluye preguntas sobre integraciones y factibilidad de navegador. HTTP, APIs, webhooks, permisos e interoperabilidad son conocimientos útiles para investigar esas posibilidades. MCP es un estándar de interoperabilidad que conviene entender como una opción del ecosistema, no como una decisión de que el producto lo implementará.

## Progresión de temas

### Esencial — integración general
1. HTTP, JSON, APIs y contratos; métodos, status codes y errores.
2. Webhooks como notificaciones iniciadas por un sistema; autenticidad, reintentos y duplicados.
3. Autenticación frente a autorización; alcance de permisos y manejo de secretos.
4. Datos sensibles, consentimiento, mínimos privilegios y límites de confianza.
5. Integración de navegador frente a API: diferencias de estabilidad, acceso y gobernanza.

### Esencial — conceptos MCP
1. Roles de host, cliente y servidor.
2. Primitivas: tools, resources y prompts.
3. Ciclo de descubrimiento/uso y esquemas de entradas y salidas.
4. Transportes relevantes según la especificación consultada; separar protocolo del SDK.
5. Límites de confianza, autorización y aprobación de acciones.

### Opcional / avanzado
- OAuth, autorización de servidores remotos y modelos de despliegue.
- Notificaciones, sampling, elicitation y extensiones; verificar estado/versiones en la especificación.
- SDKs, conformidad, gateways y hardening operacional.
- Integraciones de navegador específicas a herramientas y sus políticas vigentes.

## Al terminar, poder explicar

- Qué problema de interoperabilidad busca resolver MCP y qué no resuelve automáticamente.
- Cómo difieren una tool que puede actuar, un resource que expone datos y un prompt reutilizable.
- Por qué una llamada de herramienta exige validar entradas, permisos y resultados.
- Qué diferencias prácticas hay entre API directa, webhook, navegador automatizado y protocolo común.
- Qué documentación y permisos se deberían verificar antes de afirmar viabilidad.

## Ejercicio independiente

Crear un diagrama de secuencia para un cliente que descubre una herramienta MCP de suma determinista y llama con datos sintéticos. Anotar esquema, respuesta, errores, permisos y qué información debería mostrarse al usuario. Puede mantenerse en papel; no hace falta escribir un servidor ni conectar herramientas reales.

## Recursos oficiales / primarios

Consultados el **2026-12-02**:
- [MCP: What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro) — objetivo, roles y conceptos.
- [MCP Specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — especificación versionada; revisar revisiones vigentes al estudiar.
- [MCP Architecture](https://modelcontextprotocol.io/docs/learn/architecture) — arquitectura del protocolo.
- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) — consideraciones de seguridad.
- [Official MCP Python SDK](https://py.sdk.modelcontextprotocol.io/) — referencia de implementación Python; estudiar después del protocolo.
- [n8n Docs: MCP Client node](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp/) — ejemplo de integración en una herramienta, no requisito para el proyecto.

## Estado de aprendizaje

**Pendiente.** No se registraron actividades completadas ni resultados de aprendizaje.
