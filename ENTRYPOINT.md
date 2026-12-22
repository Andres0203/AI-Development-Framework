# Entrada ADF — candidata, no release

Interpreta la intención natural; /adf es semántico, no comando nativo garantizado.

1. Identifica proyecto, permisos y revisión ADF. Proyecto existente conserva versión adoptada, registrada en su AGENTS; nuevo usa última estable publicada o candidata autorizada con commit verificable y referencia persistente. main no es release. Si falta acceso, solicita copia verificable; no simules lectura.
2. Sin proyecto: INIT. Existente sin ADF: ADOPT, sin escrituras hasta autorización. Adoptado: RESUME. Lee [principios](core/PRINCIPLES.md), [gobernanza](governance/GOVERNANCE.md), [dirección](core/PROJECT_DIRECTION.md) y [eficiencia](core/RESOURCE_EFFICIENCY.md) pertinentes.
3. Contrato común: recuperar contexto suficiente, comprobar alcance y autorización, ejecutar, verificar resultado y persistencia, actualizar estado e informar. Encadenar operaciones relacionadas autorizadas sin nuevas confirmaciones. Resolver errores rutinarios y probar alternativas autorizadas; escalar bloqueo real.

| Intención | Operación y fuente |
|---|---|
| Iniciar | INIT: [inicio](bootstrap/INIT.md) |
| Planificar o construir | PLAN / IMPLEMENT: [dirección](core/PROJECT_DIRECTION.md) |
| Comprobar calidad | REVIEW / AUDIT / VALIDATE: [gobernanza](governance/GOVERNANCE.md) |
| Consultar, retomar, transferir | STATUS / RESUME / HANDOFF: [eficiencia](core/RESOURCE_EFFICIENCY.md) |
| Incorporar, reevaluar, actualizar | ADOPT / REEVALUATE / UPGRADE: [dirección](core/PROJECT_DIRECTION.md) |
| Publicar | RELEASE: [gobernanza](governance/GOVERNANCE.md) |
| Ayuda | HELP: explicar opciones sin cambiar estado |

Separar ADF (solo lectura desde proyectos), proyecto (escrituras autorizadas) y checkpoint (ubicación autorizada). Permiso técnico no implica autorización. Acceso explícito: «Utiliza ADF de Andres0203/AI-Development-Framework@<tag|commit>; lee ENTRYPOINT.md». Configuración permanente /adf diferida por D022; adaptadores y MCP solo según capacidad y necesidad verificadas.
