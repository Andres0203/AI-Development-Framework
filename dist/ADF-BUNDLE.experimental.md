# ADF Portable Bundle — EXP-01C

Experimental, no release. Fuente: Andres0203/AI-Development-Framework@6aa7872798ab1ee6e64c909e41a8295cebf9749c. Copia derivada; no modifica las normas. Las rutas relativas identifican las secciones originales incluidas. Comenzar por ENTRYPOINT.md. Los hashes Git de origen se indican para comprobación externa; no afirmar verificación criptográfica si no se ha ejecutado.

---

## Documento original: ENTRYPOINT.md
Git blob: `2effb7e389d5c5db9a5ae4a2a0a66fae6dcd95f1`

# Entrada ADF
Protocolo candidato, no release. /adf es semántico, no comando nativo garantizado.
1. Identificar contexto, permisos, acceso y revisión. Proyecto existente usa versión adoptada; nuevo usa última estable publicada. Si no existe, solicitar autorización explícita para candidata con commit verificable y referencia persistente (tag o rama retenida). main no es release. Si no hay acceso, solicitar copia verificable.
2. Sin proyecto, /adf, /adf <idea> o /adf init ejecutan [INIT](bootstrap/INIT.md) desde B00, con descubrimiento en B01. Preguntar solo lo indispensable. Proyecto existente sin ADF: proponer ADOPT sin modificar hasta autorización. Proyecto con ADF: RESUME según D013.
3. Subcomandos: init, adopt, resume, status, plan, implement, review, audit, validate, handoff, release, reevaluate, upgrade, help. Solo INIT tiene protocolo inicial; otros consultan [decisiones](decisions/DECISIONS.md) y declaran límites.
4. Leer [principios](core/PRINCIPLES.md), [gobernanza](governance/GOVERNANCE.md) y [eficiencia](core/RESOURCE_EFFICIENCY.md) aplicables. No conceder permisos ni escribir en ADF desde proyectos.
Acceso: «Utiliza ADF del repositorio Andres0203/AI-Development-Framework@<tag|commit>; lee ENTRYPOINT.md». Sin revisión explícita, resolver según paso 1 antes de ejecutar. Configuración permanente y adaptadores dependen de capacidades verificadas. MCP diferido.


---

## Documento original: bootstrap/INIT.md
Git blob: `a69937f4ed0da13d1816c898b1d8afbe620a697a`

# INIT — protocolo candidato
Entrada mínima: idea u objetivo. Opcionales: nombre, repositorio, restricciones, presupuesto, plataforma, preferencias. Consultar [entrada](../ENTRYPOINT.md), [principios](../core/PRINCIPLES.md), [gobernanza](../governance/GOVERNANCE.md), [eficiencia](../core/RESOURCE_EFFICIENCY.md) y [decisiones](../decisions/DECISIONS.md). DISCOVERY, FEASIBILITY, RESOURCE_SELECTION y PROJECT_SETUP se integran en INIT (D017.02). Checkpoints, contrato y confidencialidad aplican D017.03, D017.04 y D017.07.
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
## Persistencia previa a B10
Conservar salidas B00–B09 en un único checkpoint acumulativo en ubicación autorizada, local o archivo entregado al usuario para guardar fuera del chat. Actualizar al menos al cerrar B04 y B09, antes de cambio de agente o interrupción prevista, y ante decisión material. Incluir revisión ADF, ID provisional, paso, salidas, propuestas/aprobaciones diferenciadas, evidencias, restricciones, riesgos, pendientes y próxima acción. Sin secretos; si no existe almacenamiento autorizado, entregar checkpoint recuperable al usuario y confirmar conservación antes de avanzar a siguiente grupo. Al reanudar verificar referencia y continuar desde último paso comprobado. Transferir al repositorio en B10 sin duplicar fuentes.
## Contrato documental mínimo v0.1.0
Essential: README (objetivo, alcance, requisitos, arquitectura, recursos, seguridad/riesgos y validación, o enlaces a sus secciones canónicas); AGENTS (instrucciones, límites, referencia ADF y ENTRYPOINT); ROADMAP (entregas, dependencias, aceptación y registro de puertas por entrega según gobernanza); STATUS (fase, entrega, estado, bloqueos, última decisión, próxima acción); docs/DECISIONS.md (ID, texto, estado de decisión, aprobación, fecha, modificaciones y evidencia). CHANGELOG al publicar primera versión.
Standard: Essential más docs/REQUIREMENTS.md, ARCHITECTURE.md, RESOURCES.md, VALIDATION.md; DESIGN, SECURITY y RISKS cuando aplicables; README referencia en vez de duplicar.
Advanced: Standard más SECURITY.md y RISKS.md, contratos y evidencia estructurada adecuados al producto; DESIGN si aplica.
Todos: .adf/project.yaml mínimo con project_id, framework.name, framework.repository, framework.version (literal candidate para desarrollo sin publicación; versión SemVer de tag publicado para prerelease o release), framework.ref (commit verificable), framework.entrypoint, framework.update_policy (manual por defecto), schema_version (1). AGENTS referencia ese archivo y ENTRYPOINT en la revisión adoptada. .adf/policy.yaml y state.yaml estructurados se difieren hasta contrato posterior; mientras tanto política en AGENTS y estado canónico en STATUS. No inventar esquemas adicionales ni crear archivos vacíos. Registrar responsables, agentes, fase, bloque, calidad y revisión verificable donde corresponda. Si se adopta candidata, exigir autorización y referencia persistente (tag o rama retenida con commit verificable).
## Permisos y aceptación
Antes de B02 clasificar confidencialidad; si desconocida, no transmitir datos de proyecto a servicios externos hasta aclarar. Investigación pública genérica permitida dentro de autorización; escrituras solo tras aprobación del alcance. Iterar ante evidencia nueva. No modificar ADF ni iniciar implementación de producto sin autorización. Bloquear ante permisos, referencia o evidencia obligatoria ausentes.
Aceptación: objetivos, requisitos, arquitectura, recursos, riesgos y plan aprobados según impacto; repositorio independiente con instrucciones, decisiones, estado y versión verificables; recuperación sin chat; controles G0–G8 aplicables registrados; sin secretos ni proveedor obligatorio.


---

## Documento original: core/PRINCIPLES.md
Git blob: `a77195796900e358be74db6a26c987cdd7cf4c6e`

# Principios
- P01 evidencia sobre opinión
- P02 simplicidad justificada
- P03 viabilidad antes de implementación
- P04 rigor proporcional al riesgo
- P05 incremental por entregas coherentes
- P06 reproducibilidad
- P07 mantenibilidad
- P08 seguridad por diseño
- P09 independencia de proveedor
- P10 selección adaptativa
- P11 verificación independiente según riesgo
- P12 declarar incertidumbre
- P13 contexto controlado
- P14 autoridad humana
- P15 autonomía delimitada
- P16 responsabilidad verificable
- P17 GitHub fuente canónica de ADF; repositorio Git verificable fuente canónica de cada proyecto (D017.01)
- P18 trazabilidad
- P19 continuidad
- P20 control de cambios
- P21 documentación útil
- P22 recuperabilidad
- P23 confidencialidad
- P24 riesgo explícito
- P25 eficiencia
- P26 automatización progresiva
- P27 reutilización responsable
- P28 mejora continua
- P29 adaptabilidad
- P30 aprendizaje acumulativo.
Precedencia: seguridad/privacidad/integridad > requisitos y restricciones aprobados > corrección/fiabilidad > verificación/trazabilidad > mantenibilidad/simplicidad > UX > eficiencia > velocidad. Adaptable sin eliminar controles críticos.
MUST/MUST NOT obligatorio/prohibido; SHOULD/SHOULD NOT recomendación con justificación de desviación; MAY opcional. Excepciones: ID, regla, justificación, riesgo, mitigación, alcance, vigencia, aprobación autorizada y evidencia.
Aplicar [eficiencia](RESOURCE_EFFICIENCY.md) y [gobernanza](../governance/GOVERNANCE.md).


---

## Documento original: core/RESOURCE_EFFICIENCY.md
Git blob: `491790b418b382435119e26a217d544bbfde851b`

# Política transversal — D015
Planificación minuciosa. Implementación agrupada. Autonomía controlada. Validación rigurosa.
## .01–.02 Entregas
Planificar con detalle sin imponer microimplementaciones. Jerarquía de trabajo proyecto/módulo/entrega/tarea/subtarea (L0–L4, distinta de clasificación de riesgo). Entrega funcional verificable como unidad habitual de autorización, PR y aceptación. Riesgo bajo: entrega amplia A3–A4; medio: entrega acotada A3; alto: entrega reducida A2–A3 y auditoría de cambios significativos; crítico: aislada A2 y auditoría independiente obligatoria. Dividir por dependencias, incertidumbre, reversibilidad, riesgo, capacidad/cuota/contexto, aislamiento o aceptación no verificable conjuntamente.
## .03 Prompts
Objetivo, alcance/exclusiones, referencias, restricciones, aceptación, validaciones obligatorias y autonomía. Referenciar instrucciones permanentes, no repetirlas. Sin límite arbitrario de tokens.
## .04 Autonomía
Delegar organización de tareas, archivos, funciones, pruebas, commits y correcciones dentro del alcance. Escalar decisiones no aprobadas, arquitectura, seguridad, destrucción, conflictos, ampliaciones, dependencias relevantes o costes no autorizados. Aplicar límites de gobernanza.
## .05 Contexto
AGENTS como entrada de implementación cuando compatible. CTX-0 a CTX-3 según D013; consultar revisión y diferencias relevantes, no releer todo sin motivo. Mantener instrucciones compactas.
## .06 Recursos
Evaluar herramientas y modelos por tarea, capacidad, coste y cuota. Perfil no obligatorio: ChatGPT dirección/investigación/arquitectura; Stitch UX; Codex implementación/pruebas; Claude auditoría; GitHub trazabilidad; Actions controles. R0 determinista sin IA, R1 rutinario, R2 convencional, R3 complejo, R4 crítico; no equiparar mayor coste con calidad. Preferir compiladores, linters, scripts, validadores y runners cuando suficientes.
## .07 Validación
V1 local específica; V2 cierre de entrega con integración, regresión y aceptación exigidas; V3 módulo/release con controles integrales aplicables. Reutilizar evidencia solo si alcance, componentes, dependencias, entorno y referencia siguen válidos y ninguna política exige repetir. Justificar por impacto, nunca por cuota.
## .08 Ramas
Una rama y PR por entrega coherente, múltiples commits internos. Excepciones justificadas por aislamiento, riesgo, revisión, experimentación, paralelismo o recuperación.
## .09 Auditoría
Autoverificación, CI, revisión técnica, auditoría independiente e integral según riesgo. No sustituir auditoría obligatoria por autoverificación.
## .10 Continuidad
Checkpoints durante entregas extensas y Bootstrap (ver ../bootstrap/INIT.md): proyecto/versión/revisión, último commit, cambios sin commit y ubicación recuperable, alcance, restricciones, decisiones, archivos, pruebas vigentes/invalidadas/pendientes, estado parcial/completo, riesgos, bloqueos, motivo de interrupción, aceptación y siguiente acción. No esperar aviso de cuota ni transferir secretos.
## .11 Métricas
Cuota en unidad del proveedor, tokens entrada/salida, solicitudes, tiempo implementación/supervisión, coste por entrega aceptada, PR, ejecuciones y redundancias, retrabajo, defectos/severidad, cobertura requisitos/pruebas, hallazgos. Identificar proveedor/modelo/unidad/tarea; desconocido no es cero. No comparar cuotas incompatibles ni fijar ahorro sin línea base empírica. D015 sustituye las metas numéricas KPI06, KPI07, KPI08, KPI09, KPI10 y KPI13 de D008 hasta obtener línea base; conserva los controles obligatorios.
## .12 Calidad
MUST reducir redundancia, MUST NOT sacrificar seguridad, privacidad, integridad, accesibilidad, mantenibilidad, requisitos, cobertura necesaria ni aceptación.
## .13 Integración
Aplicar desde iniciación hasta retirada, en protocolos y plantillas según D015 del registro. Política canónica transversal; no duplicar ni crear metodología paralela.


---

## Documento original: governance/GOVERNANCE.md
Git blob: `80223d1e7b6a007eb0ae0e1000cbf2f99cbe9d9a`

# Gobernanza
Product Owner humano autoridad final. Roles dinámicos: Product Owner, Technical Lead, Project Manager, Software Architect, Research Specialist, UX/UI Designer, Software Engineer, QA Engineer, Security Reviewer, Independent Reviewer, DevOps Engineer, Knowledge Manager, Resource Manager. Asignar solo los necesarios.
A0 consulta sin cambios; A1 propuesta; A2 implementación delimitada aprobada; A3 implementación, pruebas y corrección supervisadas; A4 autonomía controlada dentro de límites.
C0 operativo delegado; C1 reversible delegable; C2 técnico relevante: delegado solo si autorización y riesgo lo permiten, de lo contrario Product Owner; C3 estratégico humano; C4 crítico humano y controles adicionales.
No ampliar alcance, cambiar requisitos/arquitectura aprobados, introducir costes, borrar datos o cambiar permisos unilateralmente. Producción según política y riesgo. Escalar conflictos, riesgos imprevistos, imposibilidad de verificar, irreversibilidad, fallos repetidos, permisos/credenciales/costes; aportar evidencia, alternativas y recomendación.
## Riesgo y perfil
Clasificar por mayor impacto plausible, considerando incertidumbre, reversibilidad, datos, usuarios y producción; justificar y reevaluar ante cambios.
| Riesgo | Criterio | Perfil por defecto |
|---|---|---|
| Bajo | Local, reversible, sin datos sensibles ni consecuencias materiales | Essential |
| Medio | Integraciones o persistencia, impacto limitado y recuperable | Standard |
| Alto | Datos sensibles, pérdida material, servicio relevante o recuperación difícil | Advanced |
| Crítico | Daño físico, pérdida irreversible grave, seguridad crítica o impacto sistémico | Advanced |
Perfil puede aumentar por complejidad; reducir solo con justificación aprobada sin eliminar controles. Si incertidumbre material impide clasificar, elevar provisionalmente y resolver antes de implementar.
## Puertas
G0 alcance; G1 requisitos/aceptación; G2 viabilidad/riesgo; G3 diseño; G4 implementación; G5 verificación técnica; G6 auditoría independiente; G7 validación funcional/experimental; G8 aceptación/cierre.
M = obligatorio en fase aplicable; C = condicional con justificación registrada.
| Riesgo | G0 | G1 | G2 | G3 | G4 | G5 | G6 | G7 | G8 |
|---|---|---|---|---|---|---|---|---|---|
| Bajo | M | M | M | C | M | M | C | M | M |
| Medio | M | M | M | C | M | M | C | M | M |
| Alto | M | M | M | C | M | M | C | M | M |
| Crítico | M | M | M | C | M | M | M | M | M |
G3 obligatorio si se introduce o modifica diseño relevante (UX solo si existe interfaz). G6 obligatorio para cambios significativos de alto riesgo y entregas críticas; también cuando política o aprobación lo exige. G7 verifica resultado de la entrega, no exige producto terminado para Bootstrap. G4/G5 de Bootstrap se refieren a documentos y configuración, no código futuro. Registrar en ROADMAP.md por entrega puerta, aplicabilidad, criterio, responsable y evidencia; no aplicable requiere motivo por fase/naturaleza/impacto. No omitir controles críticos; escalar dudas. G8 bloqueado por evidencia obligatoria ausente o ERROR/CRITICAL. Separar especificación, implementación, CI, revisión independiente y aceptación; el implementador no es única evidencia de su trabajo.
Estados de trabajo: PROPOSED, APPROVED, READY, IN_PROGRESS, BLOCKED, IN_REVIEW, CHANGES_REQUIRED, VERIFIED, ACCEPTED, CLOSED, DEFERRED, CANCELLED, SUPERSEDED. Son distintos de estados de decisión D016; indicar dominio en registros. Aprobaciones individual, agrupada, módulo, política, excepción; preferir agrupación según D015, conservar aprobación humana de alto impacto.
Integridad: [D016](../decisions/DECISIONS.md). Agentes gestionan taxonomías internamente y presentan al usuario decisiones materiales, no códigos innecesarios.


---

## Documento original: decisions/DECISIONS.md
Git blob: `fbc549410341b15a59ab3b73f4d877ac2d626167`

# Registro de decisiones
Aprobadas por el Product Owner el 2026-12-19. Consolidación candidata DEL-001; ratificación normativa y aceptación formal aprobadas. Estado común de decisiones: APPROVED y PERSISTED en rama candidata; VERIFIED por revisión documental y ratificación del PO; ACTIVE al integrar en main (sin certificación de fidelidad histórica exhaustiva). Texto histórico fijo: README.md@717f8c3103c164a412790f9cdd6fc6fc4e0e729c. Los estados de decisión son distintos de los estados de trabajo.
- ADF-D001: repositorio público; prohibido publicar secretos, datos personales o confidenciales; licencia pendiente.
- ADF-D002: AI Development Framework, español, identificadores técnicos ingleses, objetivo v0.1.0; traducción diferida por D003.
- ADF-D003: uso personal prioritario, distribución futura posible; licencia, comercialización, contribuciones externas, soporte, traducción completa e instalador universal diferidos.
- ADF-D004: evaluar recursos por tarea según capacidades demostradas, adecuación, calidad, coste, seguridad, integración, mantenibilidad, restricciones; documentar alternativas, evidencia y límites; experimentar ante incertidumbre material. Sin proveedor obligatorio.
- ADF-D005: transformar ideas en productos funcionales, verificables, seguros y mantenibles bajo dirección humana. OBJ-01 calidad, 02 continuidad, 03 reducir errores/regresiones/retrabajo, 04 trazabilidad, 05 selección, 06 eficiencia, 07 automatización, 08 multiproyecto, 09 independencia, 10 mejora empírica, 11 aprendizaje, 12 eventual distribución. Fases iterativas: iniciación, descubrimiento, viabilidad, recursos, requisitos, arquitectura, UX, planificación, implementación, verificación, validación real, despliegue, operación, evolución, retirada. Core, Governance, Intelligence, Knowledge, Quality, Automation, Analytics y Bootstrap. Modos manual/asistido/automatizado; sin APIs de IA ni servicios adicionales de pago obligatorios. Multiproyecto mediante metadatos propios, no administración central (D009).
- ADF-D006: principios P01–P30 y precedencia en ../core/PRINCIPLES.md; incremental no implica microentregas (D015).
- ADF-D007: roles, autonomía A0–A4, decisiones C0–C4, gates G0–G8, estados y escalamiento en ../governance/GOVERNANCE.md; aprobación agrupada D015.
- ADF-D008: KPI01 trazabilidad crítica 100%, KPI02 decisiones estratégicas documentadas 100%, KPI03 aceptación verificada 100%, KPI04 vulnerabilidades críticas conocidas 0, KPI05 regresiones críticas conocidas 0, KPI11 evaluación inicial de recursos 100%, KPI12 controles obligatorios 100%. KPI06 primera aceptación, 07 retrabajo, 08 consumo IA, 09 intervención humana, 10 recuperación contexto, 13 administración ADF: sin metas numéricas hasta línea base (D015). Medir calidad, fiabilidad, rendimiento, seguridad, mantenibilidad, usabilidad, portabilidad, recuperación y testabilidad según proyecto. Métricas de agentes: aceptación, retrabajo, defectos escapados, coste y tiempo por entrega aceptada, cumplimiento, afirmaciones falsas, violaciones de alcance y eficacia de auditoría. DORA adaptado: frecuencia, lead time, tasa de fallo, recuperación, retrabajo de despliegue. AC: inicialización reproducible, recuperación sin chat, cambio de agente, estado/próxima acción, trazabilidad, detección de incumplimientos, independencia, proporcionalidad, comparación de recursos, mejora medible, sobrecarga razonable y actualización compatible. Casos candidatos: ADF, proyecto simple, mantenimiento, experimental y ciclo completo. Simplificar controles sin valor.
- ADF-D009: arquitectura documental por fuentes canónicas; Markdown humano, YAML configuración/estado, JSON intercambio, JSON Schema validación, Git historial, CI evidencia. ADF: README, AGENTS, ROADMAP, STATUS, CHANGELOG; core, governance, intelligence, knowledge, quality, analytics, decisions, templates, schemas, automation, examples; crear solo contenido aprobado. Proyectos: README, AGENTS, ROADMAP, STATUS, CHANGELOG; docs/PRODUCT, REQUIREMENTS, ARCHITECTURE, DESIGN, SECURITY, VALIDATION, RESOURCES, DECISIONS, RISKS; .adf/project.yaml, policy.yaml, state.yaml; código/pruebas/CI según necesidad. Essential integra documentos; Standard separa requisitos, arquitectura, recursos y validación; Advanced separa seguridad/riesgos y contratos/evidencia estructurados. STATUS derivado del estado estructurado cuando exista. Detectar incoherencias y evitar duplicación.
- ADF-D009.1: cada proyecto independiente conserva sus propios documentos, código y configuración; no modifica ADF.
- ADF-D009.2: Bootstrap como subsistema de entrada; INIT, DISCOVERY, FEASIBILITY, RESOURCE_SELECTION y PROJECT_SETUP; prioridad v0.1.0, inicialmente documental.
- ADF-D009.3: Dashboard de agregación de solo lectura y Resource Registry operativos separados de ADF.
- ADF-D009.4: versión explícita por proyecto; mejoras metodológicas solo mediante aprobación en ADF; lecciones de proyectos son propuestas, no cambios automáticos.
- ADF-D010: inicialización universal B00–B12 en ../bootstrap/INIT.md. Operaciones INIT, ADOPT, RESUME, PLAN, IMPLEMENT, REVIEW, AUDIT, VALIDATE, HANDOFF, RELEASE, REEVALUATE, STATUS, UPGRADE; protocolos con entradas, permisos, procedimiento, salidas, aceptación, escalamiento y documentos afectados. Adaptadores por capacidad; roadmap actualizado.
- ADF-D011: /adf activación semántica, no comando nativo garantizado; enrutamiento contextual, subcomandos y ayuda; [ENTRYPOINT.md](../ENTRYPOINT.md) canónico.
- ADF-D012: acceso por repositorio público, configuración permanente opcional, autodescubrimiento desde AGENTS, copia local verificable; no permisos automáticos. MCP futuro lejano sin versión ni compromiso.
- ADF-D013: CTX-0 identidad/instrucciones/estado; CTX-1 requisitos/decisiones relevantes; CTX-2 arquitectura/dependencias/evidencia; CTX-3 integral cuando justificado. RESUME identifica repo, versión, revisión, bloque, requisitos, pendientes y siguiente acción autorizada; no repetir cierres. HANDOFF incluye proyecto, versión, rama/commit, tarea, alcance, restricciones, decisiones, archivos, evidencias, pendientes, riesgos, aceptación y siguiente acción; ampliado por D015. No secretos.
- ADF-D014: SemVer; cambios incompatibles 0.x explícitos; versiones independientes de framework/producto/esquema. Nuevos proyectos usan última estable publicada; existentes versión adoptada; experimentales autorización expresa; auditoría versión histórica. Tag y commit verificables, main no es release. Política manual por defecto, notify o patch autorizado; no actualización automática mayor/menor. UPGRADE identifica versiones, cambios, incompatibilidades, impacto, plan, autorización, ejecución, verificación y registro; recuperación proporcional. Clasificar cambios editorial, correctivo, funcional, contractual, estructural, seguridad. No mezclar versiones.
- ADF-D015.01–.13: política transversal en ../core/RESOURCE_EFFICIENCY.md; modifica D006 P05 (entregas coherentes, no microbloques), D007 (autorización agrupada y autonomía delimitada), D008 (metas empíricas) y D013 (checkpoints y recuperación de interrupciones), sin eliminar controles. Incorporar en principios, metodología, autonomía, aprobaciones, riesgo, selección/evaluación, contexto/handoff, gates/testing/audit, métricas/costes y protocolos init/plan/implement/review/audit/validate/resume/handoff/reevaluate/release. Plantillas futuras AGENTS, DELIVERY, IMPLEMENTATION_PROMPT, HANDOFF, PULL_REQUEST, VALIDATION_REPORT, RESOURCE_EVALUATION, EFFICIENCY_REPORT.
- ADF-D016: autoridad por tipo de dato; contradicción código/requisitos es desviación, no sustitución automática. INT-01 IDs únicos, 02 referencias válidas, 03 estados coherentes, 04 dependencias, 05 vigencia, 06 evidencia, 07 versiones, 08 alcance, 09 confidencialidad, 10 no duplicación, 11 recuperación, 12 correspondencia estructurada. Severidades: ver disposición complementaria D016. Validar documentos afectados según impacto; integral en release. Ciclo PROPOSED → APPROVED → PERSISTED → VERIFIED → ACTIVE; SUPERSEDED/REVOKED. Consolidar antes de cerrar bloque; automatización determinista progresiva.

## Texto histórico D001–D005 (no sustituye disposiciones vigentes)
ADF-D001 — 2026-12-19: mantener el repositorio público. No publicar credenciales, datos personales ni información confidencial de proyectos. La licencia queda pendiente de decisión.

ADF-D002 — 2026-12-19: nombre oficial AI Development Framework (ADF); repositorio AI-Development-Framework; idioma de trabajo español; identificadores técnicos en inglés; documentación pública bilingüe progresivamente; versión objetivo v0.1.0; naturaleza metodológica y operativa. Las traducciones se incorporarán progresivamente para evitar duplicación e inconsistencias.

ADF-D003 — 2026-12-19: uso personal prioritario; distribución futura posible; licencia diferida; distribución comercial, contribuciones externas y soporte a terceros fuera del alcance inicial. Se aplaza la documentación bilingüe de D002; se conservan los identificadores técnicos en inglés y la visibilidad pública de D001.

ADF-D004 — 2026-12-19: al iniciar cada proyecto se evaluarán herramientas, tecnologías y agentes por tarea, sin imponer proveedores ni repetir automáticamente selecciones anteriores. Se considerarán capacidades verificadas, adecuación al problema, coste, seguridad, integración, mantenibilidad y restricciones del proyecto. Se documentarán alternativas, evidencias, limitaciones y justificación; cuando exista incertidumbre material se propondrán pruebas comparativas antes de seleccionar. El procedimiento detallado queda pendiente de definición.

ADF-D005 — 2026-12-19: propósito y alcance aprobados. ADF es un sistema organizativo de ingeniería de software asistida por IA para transformar ideas en productos funcionales, verificables, seguros y mantenibles bajo dirección humana.

Objetivos: OBJ-01 calidad; OBJ-02 continuidad; OBJ-03 reducción de errores, regresiones y retrabajo; OBJ-04 trazabilidad (críticos); OBJ-05 selección de recursos; OBJ-06 eficiencia económica y computacional; OBJ-07 automatización; OBJ-08 gestión simultánea; OBJ-09 independencia de proveedores; OBJ-10 mejora basada en evidencias; OBJ-11 aprendizaje profesional (altos); OBJ-12 eventual distribución (futuro).

Ciclo de vida adaptable, iterativo y no necesariamente secuencial: 00 iniciación, 01 descubrimiento, 02 viabilidad, 03 selección de recursos, 04 requisitos, 05 arquitectura, 06 UX/UI, 07 planificación, 08 implementación, 09 verificación, 10 validación real, 11 despliegue, 12 operación, 13 evolución, 14 retirada. No confundir estas fases con los módulos de desarrollo de ADF.

Subsistemas conceptuales: Core (metodología), Governance (decisiones y riesgos), Intelligence (recursos y agentes), Knowledge (contexto y trazabilidad), Quality (pruebas y seguridad), Automation (integraciones y CLI), Analytics (métricas y mejora).

Modalidades manual, asistida y automatizada; requisitos, selección y auditoría solo parcialmente automatizables; aprobación crítica reservada a humanos. La primera versión debe funcionar sin APIs de IA ni servicios adicionales de pago.

Gestión multiproyecto: identificación, repositorio, fase, bloque, última decisión, agentes, bloqueos, próxima acción, versión ADF y estado de calidad. Inicialmente mediante documentación estructurada y GitHub; consolidación automática futura.

Límites: no imponer lenguajes, arquitectura, proveedores ni procedimientos indiscriminados; no sustituir pruebas reales por afirmaciones; no omitir controles críticos; no publicar secretos o datos confidenciales; no generar documentación inútil ni complejidad injustificada; no modificar decisiones aprobadas automáticamente ni depender exclusivamente de chats.

Objetivos de versión provisionales: v0.1.0 fundación y gobernanza; v0.2.0 plantillas y selección; v0.3.0 contexto y continuidad; v0.4.0 controles automatizados; v0.5.0 CLI y gestión centralizada; v0.6.0 métricas históricas; v0.7.0 coordinación semiautónoma; v1.0.0 estabilidad validada en proyectos reales. Sujetos a viabilidad y dependencias.

## Disposiciones complementarias y modificaciones vigentes
Los resúmenes anteriores se leen junto con estas disposiciones y las modificaciones explícitas; el texto histórico no prevalece sobre modificaciones aprobadas.
- D003 aplaza traducción de D002; compatibilidad externa deseable, no obligatoria; sitio comercial, documentación externa, instalador universal, extensiones públicas, comunidad y monetización fuera del alcance inicial.
- D004 exige evaluación al iniciar cada proyecto y reevaluación ante cambio material, sin repetir automáticamente selecciones; justificar selección. Matriz ponderada detallada aún no normativa.
- D005 conserva objetivos, prioridades, fases numeradas, límites y metadatos históricos; D009 añade Bootstrap y separa administración multiproyecto; D010 sustituye roadmap histórico, D014 y D015 refinan versiones.
- D008: costes IA, infraestructura, herramientas, tiempo humano, retrabajo, mantenimiento y migración; coste por tarea aceptada y proxies declarados cuando no hay tokens. Metas históricas sustituidas por D015: KPI06 ≥80%, 07 ≥30%, 08 ≥25%, 09 ≥50%, 10 ≤5 min, 13 ≤10%. No vigentes hasta línea base.
- D009: Essential exige README, AGENTS, STATUS, ROADMAP y DECISIONS, integra requisitos, arquitectura, recursos, validación, seguridad y riesgo; Standard separa requisitos, arquitectura, recursos y validación; diseño, seguridad y riesgo según necesidad; Advanced separa seguridad/riesgo y añade contratos y evidencia estructurados. Detectar decisiones omitidas, estados incompatibles, referencias inexistentes, cierres sin evidencia, documentación obsoleta, dependencias incumplidas, cambios arquitectónicos no autorizados y divergencias estructuradas.
- D010: adaptadores candidatos ChatGPT, Codex, Claude, Claude Code, Gemini, Cursor, Copilot y genérico; verificar capacidades. Operaciones semánticas, no CLI todavía.
- D011–D012: configuración opcional una vez por entorno: al escribir /adf consultar repositorio y ENTRYPOINT, ejecutar operación según contexto y autorizaciones. /adf <url> posible si entorno lo interpreta; acceso directo por URL o copia local verificable. Sin dependencia de memoria de cuenta ni permisos implícitos.
- D013: MUST verificar revisión antes de implementar, distinguir propuesta/aprobación/verificación, actualizar estado al terminar bloque autorizado; MUST NOT asumir cumplimiento por afirmación de agente ni repetir cierres sin justificación técnica; SHOULD minimizar contexto. Reutilizar evidencia solo si vigente.
- D014: MAJOR incompatible, MINOR compatible funcional, PATCH corrección compatible; prerelease rc; proyecto registra nombre, repositorio, versión, entrypoint y política; cambio de agente no implica upgrade. Migración respeta decisiones y evidencia previa salvo justificación documentada.
- D016: políticas generales: versión ADF adoptada; excepciones: registro del proyecto; decisiones: registro vigente; requisitos: especificación aprobada; arquitectura: documentación vigente; estado: registro operativo; implementación: código en revisión; resultados: evidencia verificable; chat: auxiliar. INFO editorial opcional; WARNING corregible dentro de autonomía; ERROR bloquea cierre; CRITICAL bloquea y escala. Editorial valida documentos afectados; decisión valida ID/referencias/dependencias; requisito valida trazabilidad/aceptación; arquitectura valida requisitos/decisiones/riesgos; cierre entrega valida estado/evidencia/aceptación; módulo valida integridad relacionada; release valida integralmente. v0.1 procedimientos, v0.2 contratos/plantillas, v0.3 estado/contexto estructurado, v0.4 CI, v0.5 CLI.

## ADF-D017 — Aprobada
- D017.01: GitHub canónico para ADF; proyectos pueden usar repositorio Git adecuado y verificable (modifica P17).
- D017.02: DISCOVERY, FEASIBILITY, RESOURCE_SELECTION y PROJECT_SETUP integrados inicialmente en INIT.
- D017.03: checkpoints recuperables antes del repositorio definitivo.
- D017.04: contrato documental mínimo por perfil.
- D017.05: criterios explícitos de riesgo.
- D017.06: obligatoriedad de controles según riesgo, fase, naturaleza e impacto.
- D017.07: evaluar confidencialidad antes de investigación externa.
- D017.08: agentes gestionan taxonomías internamente; usuario interviene cuando aporta valor.
- D017.09: referencias Git persistentes y verificables para candidatas adoptadas.
- D017.10: síntesis nunca elimina disposiciones normativas vigentes.
