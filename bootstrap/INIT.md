# INIT — protocolo candidato
Entrada mínima: idea u objetivo. Opcionales: nombre, repositorio, restricciones, presupuesto, plataforma, preferencias. Consultar [entrada](../ENTRYPOINT.md), [principios](../core/PRINCIPLES.md), [gobernanza](../governance/GOVERNANCE.md), [eficiencia](../core/RESOURCE_EFFICIENCY.md) y [decisiones](../decisions/DECISIONS.md). DISCOVERY, FEASIBILITY, RESOURCE_SELECTION y PROJECT_SETUP se integran en INIT (D017.02). Checkpoints, contrato y confidencialidad aplican D017.03, D017.04 y D017.07.
Aplicar [dirección y comunicación](../core/PROJECT_DIRECTION.md): visión y roadmap preliminar en B01, planificación PL0–PL3, preguntas necesarias no redundantes y propuestas separadas de requisitos.
## Procedimiento
| Paso | Acción y salida mínima |
|---|---|
| B00 | Identificar revisión ADF, permisos, confidencialidad y ubicación autorizada de checkpoint; registrar estos datos. |
| B01 | Descubrir problema, usuarios, objetivo, restricciones y exclusiones; ficha de producto. |
| B02 | Investigar alternativas sin exponer información confidencial; registro de fuentes, hipótesis y límites. |
| B03 | Clasificar riesgo y perfil según gobernanza; justificación. |
| B04 | Evaluar viabilidad, dependencias y experimentos; dictamen y bloqueos. |
| B05 | Comparar herramientas, tecnologías y agentes por tarea según D004/D015; alternativas, coste, seguridad, evidencia y selección justificada. |
| B06 | Requisitos identificados y criterios de aceptación verificables. |
| B07 | Arquitectura propuesta, contratos, alternativas y riesgos. |
| B08 | Roles, autonomía, aprobaciones, controles aplicables y excepciones. |
| B09 | Plan de entregas, dependencias, pruebas y siguiente acción. |
| B10 | Tras aprobación, preparar repositorio independiente y [contrato documental mínimo](#contrato-documental-mínimo-v010). |
| B11 | Verificar integridad, referencias, permisos, alcance y recuperabilidad según D016; leer de vuelta cambios y registrar evidencia. |
| B12 | Presentar evidencia, límites y estado; solicitar aceptación y activar solo tras puertas aplicables de gobernanza. |
## Criterios de salida (D020)
| Paso | Criterio |
|---|---|
| B00 | Revisión verificable, permisos, confidencialidad y ubicación de persistencia identificados; separar ADF solo lectura, proyecto y checkpoint. |
| B01 | Problema, usuarios, objetivo, alcance y restricciones suficientemente definidos; visión y roadmap preliminar. |
| B02 | Alternativas relevantes investigadas, fuentes y límites declarados. |
| B03 | Riesgo y perfil justificados. |
| B04 | Viabilidad evaluada, experimentos y bloqueos identificados; checkpoint recuperable. |
| B05 | Recursos comparados y selección justificada. |
| B06 | Requisitos y criterios de aceptación aprobados. |
| B07 | Arquitectura aprobada y riesgos identificados. |
| B08 | Gobernanza y autonomía definidas. |
| B09 | Roadmap y entregas suficientemente planificados; checkpoint recuperable. |
| B10 | Repositorio independiente y contrato documental preparados con autorización. |
| B11 | Integridad y recuperabilidad verificadas. |
| B12 | Aceptación formal y activación. |
Agrupar e iterar pasos compatibles respetando dependencias; no declarar cierre con controles obligatorios pendientes. Antes de avanzar a siguiente grupo, confirmar conservación de checkpoint cuando corresponda.
## Persistencia previa a B10
Conservar salidas B00–B09 en un único checkpoint acumulativo en ubicación autorizada, local o archivo entregado al usuario para guardar fuera del chat. Actualizar al menos al cerrar B04 y B09, antes de cambio de conversación o agente con trabajo no persistido, o interrupción prevista, y ante decisión material. Incluir revisión ADF, ID provisional, paso, salidas, propuestas/aprobaciones diferenciadas, evidencias, restricciones, riesgos, pendientes y próxima acción. Sin secretos; si no existe almacenamiento autorizado, entregar checkpoint recuperable al usuario y confirmar conservación antes de avanzar a siguiente grupo. Al reanudar verificar referencia y continuar desde último paso comprobado. Transferir al repositorio en B10 sin duplicar fuentes. Si Git contiene toda la información recuperable y verificada, no crear checkpoint redundante; conservar cambios no persistidos según D015.
## Contrato documental mínimo v0.1.0
Essential: README (objetivo, alcance, requisitos, arquitectura, recursos, seguridad/riesgos y validación, o enlaces a sus secciones canónicas); AGENTS (instrucciones, límites, referencia ADF y ENTRYPOINT); ROADMAP (entregas, dependencias, aceptación y registro de puertas por entrega según gobernanza); STATUS (fase, entrega, estado, bloqueos, última decisión, próxima acción); docs/DECISIONS.md (ID, texto, estado de decisión, aprobación, fecha, modificaciones y evidencia). CHANGELOG al publicar primera versión.
Standard: Essential más docs/REQUIREMENTS.md, ARCHITECTURE.md, RESOURCES.md, VALIDATION.md; DESIGN, SECURITY y RISKS cuando aplicables; README referencia en vez de duplicar.
Advanced: Standard más SECURITY.md y RISKS.md, contratos y evidencia estructurada adecuados al producto; DESIGN si aplica.
Todos: .adf/project.yaml mínimo con project_id, framework.name, framework.repository, framework.version (literal candidate para desarrollo sin publicación; versión SemVer de tag publicado para prerelease o release), framework.ref (commit verificable), framework.entrypoint, framework.update_policy (manual por defecto), schema_version (1). AGENTS referencia ese archivo y ENTRYPOINT en la revisión adoptada. .adf/policy.yaml y state.yaml estructurados se difieren hasta contrato posterior; mientras tanto política en AGENTS y estado canónico en STATUS. No inventar esquemas adicionales ni crear archivos vacíos. Registrar responsables, agentes, fase, bloque, calidad y revisión verificable donde corresponda. Si se adopta candidata, exigir autorización y referencia persistente (tag o rama retenida con commit verificable).
## Permisos y aceptación
Antes de B02 clasificar confidencialidad; si desconocida, no transmitir datos de proyecto a servicios externos hasta aclarar. Investigación pública genérica permitida dentro de autorización; escrituras solo tras aprobación del alcance. Iterar ante evidencia nueva. ADF es solo lectura desde proyectos usuarios, incluso si existe permiso técnico de escritura. No iniciar implementación de producto sin autorización. Bloquear ante permisos, referencia o evidencia obligatoria ausentes.
Aceptación: objetivos, requisitos, arquitectura, recursos, riesgos y plan aprobados según impacto; repositorio independiente con instrucciones, decisiones, estado y versión verificables; recuperación sin chat; controles G0–G8 aplicables registrados; sin secretos ni proveedor obligatorio.
