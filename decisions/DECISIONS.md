# Registro de decisiones vigente

La filosofía aprobada el 19 de diciembre de 2026 (ADF-D030), incorporada en [README](../README.md) en 48c41ee5cfc3a5c0908b5693274534db841c5da1, sustituye reglas anteriores incompatibles. Los IDs anteriores se conservan y el [texto íntegro D001–D022](https://github.com/Andres0203/AI-Development-Framework/blob/48c41ee5cfc3a5c0908b5693274534db841c5da1/decisions/DECISIONS.md) permanece en Git, incluida la ratificación histórica sin certificación de fidelidad textual exhaustiva. Lista cerrada: están vigentes las disposiciones de este registro y de las políticas que enlaza; el texto anterior es referencia histórica. ADF-D030 enumera lo derogado. Una omisión no enumerada es un defecto que se resuelve por control de cambios, no por interpretación del agente. No declarar candidata integrada, estable o validada experimentalmente.

## D001–D022

| ID | Disposición vigente |
|---|---|
| ADF-D001 | ADF público; no publicar secretos, datos personales ni confidenciales; licencia pendiente. |
| ADF-D002 | AI Development Framework; español, identificadores técnicos ingleses, traducción diferida. |
| ADF-D003 | Aplicaciones exclusivamente personales; acceso futuro de pocas personas solo cuando surja necesidad; comercialización, distribución masiva, comunidad, soporte e instalador universal fuera de alcance por defecto. |
| ADF-D004 | Evaluar recursos por tarea según capacidad, adecuación, calidad, coste, seguridad, integración, mantenimiento y restricciones; evidencia y alternativas relevantes; experimentar ante incertidumbre material. Sin proveedor obligatorio. |
| ADF-D005 | Producto funcional, estable, verificable, mantenible, seguro y con buena UX; ciclo iterativo adaptable. Sin APIs IA ni servicios de pago obligatorios, sin gestión multiproyecto central. Objetivos históricos compatibles OBJ-01–11; distribución OBJ-12 no es objetivo activo. Límites: no imponer lenguajes, arquitectura ni procedimientos indiscriminados; no sustituir pruebas reales por afirmaciones, incluidas las de un agente; no modificar decisiones aprobadas automáticamente. |
| ADF-D006 | P01–P30 en [principios](../core/PRINCIPLES.md); incremental por cortes verticales no microentregas. |
| ADF-D007 | [Gobernanza](../governance/GOVERNANCE.md): autoridad humana, riesgo, escalamiento, estados y calidad aplicable; nueva autonomía A0–A3 sustituye A0–A4, sin taxonomía C0–C4 paralela obligatoria. G0–G8 comprobaciones agrupables, no aprobaciones independientes. |
| ADF-D008 | Medir funcionalidades usables, estabilidad, integridad, UX, rendimiento, defectos, tiempo, cuota, retrabajo e intervenciones. Preservar controles críticos KPI01–05,11–12 según aplicabilidad; KPI06–10,13 sin metas de eficiencia hasta línea base; métricas administrativas secundarias. |
| ADF-D009 | Fuentes canónicas Markdown/Git, YAML/JSON/esquemas/CI solo por necesidad; Lite/Standard, contrato mínimo en [INIT](../bootstrap/INIT.md); no separación rígida ni archivos vacíos. |
| ADF-D009.1–.4 | Repositorios independientes; Bootstrap integrado en INIT; Dashboard/Resource Registry separados y bajo demanda; versión explícita por proyecto, propuestas de mejora ADF separadas. |
| ADF-D010 | INIT, ADOPT, RESUME, PLAN, IMPLEMENT, REVIEW, AUDIT, VALIDATE, HANDOFF, RELEASE, REEVALUATE, STATUS, UPGRADE; contrato en [entrada](../ENTRYPOINT.md), profundidad adaptable sin archivo obligatorio por operación. |
| ADF-D011 | /adf semántico y enrutamiento contextual, no comando nativo garantizado. |
| ADF-D012 | Acceso por repositorio, AGENTS o copia verificable; configuración opcional diferida; sin permisos automáticos ni dependencia de memoria. MCP sin compromiso. |
| ADF-D013 | CTX-0–3 progresivo; RESUME/HANDOFF verificables, sin reabrir cierres ni transferir secretos. |
| ADF-D014 | SemVer, incompatibilidad 0.x explícita, versiones framework/producto/esquema independientes; estable publicada para nuevos, adoptada para existentes, candidata con autorización y referencia persistente; main no es release; manual por defecto, notify o patch autorizado, sin actualización automática mayor/menor. Verificar migración y recuperación. Cambiar de agente no implica upgrade. |
| ADF-D015.01–.13 | [Eficiencia](../core/RESOURCE_EFFICIENCY.md): planificación precisa, entregas, prompts, autonomía, contexto, recursos, V1–V3, Git, auditoría, continuidad, métricas, calidad e integración transversal. Eliminar repetición administrativa, preservar controles necesarios. |
| ADF-D016 | Autoridad por dato, integridad, severidades (abajo); verificar impacto, integral al publicar. Automatización por necesidad. |
| ADF-D017.01–.10 | GitHub canónico ADF/Git de proyectos; INIT integra descubrimiento, viabilidad, recursos, setup; checkpoint recuperable no redundante; contrato por perfil; riesgo/controles aplicables; confidencialidad; taxonomías internas; candidatas persistentes; preservar decisiones compatibles. |
| ADF-D018 | ChatGPT preferente dirección, no obligatorio; experimentos preliminares y bundle no oficial; validaciones pendientes en [ROADMAP](../ROADMAP.md), comparación/transferencia entre proveedores diferidas. |
| ADF-D019.01–.08 | Dirección integral, visión y roadmap temprano, conversaciones proporcionales, planificación suficiente e implementación agrupada, comunicación adaptada, administración interna, indicadores reales. |
| ADF-D020.01–.09 | Descubrimiento adaptativo sin repetición, distinguir hipótesis/propuestas/requisitos, evaluar beneficio y complejidad, PL0–3 como detalle, roadmap adaptable, B00–B12 agrupables con los resultados suficientes de INIT como criterios de salida, aprobaciones por unidades completas, evitar redundancia. |
| ADF-D021.01–.10 | Separar ADF/proyecto/checkpoint; ADF solo lectura desde proyectos; autorización acumulativa; ejecución real; recuperación mínima; checkpoints y transiciones útiles; gestionar interrupciones y permisos; distinguir persistencia/verificación/aceptación; justificar administración. |
| ADF-D022 | VAL-02/EXP-02 diferida hasta estabilidad; INIT explícito, recuperación, independencia y versión permanecen pendientes según ROADMAP. |

D016: política de versión adoptada; excepciones registradas; decisiones/requisitos/arquitectura vigentes como especificación; código de revisión como implementación; estado persistido como operación; pruebas verificables como resultado; chat auxiliar. Contradicción código/requisito es desviación, no cambio automático. INT-01 IDs únicos; 02 referencias; 03 estados coherentes; 04 dependencias; 05 vigencia; 06 evidencia; 07 versiones; 08 alcance; 09 confidencialidad; 10 no duplicación; 11 recuperación; 12 correspondencia estructurada si aplica. Severidades en gobernanza. Estados de decisión PROPOSED, APPROVED, PERSISTED, VERIFIED, ACTIVE, SUPERSEDED, REVOKED, distintos de estado operativo; no exigir registro de cada transición rutinaria.

## D023–D029 — consolidación compatible del checkpoint DEL-004

Estado: APPROVED mediante el checkpoint y ACTIVE desde la integración en main (PR #3, 1150535, 2026-12-22).

Origen: checkpoint aprobado RECOVERED_CONSOLIDATED, fidelidad textual histórica no certificada. Se condensan los 62 identificadores y propósitos compatibles, integrándolos en políticas existentes. No se certifica literalidad ni ejecución de pruebas/paquetes anteriores. Referencias: [entrada](../ENTRYPOINT.md), [dirección](../core/PROJECT_DIRECTION.md), [gobernanza](../governance/GOVERNANCE.md), [eficiencia](../core/RESOURCE_EFFICIENCY.md).

### ADF-D023
- D023.01 contrato común de operaciones.
- D023.02 agrupar operaciones por finalidad, no cinco bloques obligatorios.
- D023.03 reutilizar políticas sin duplicar.
- D023.04 administración delegada, interacción material.
- D023.05 planificación precisa e implementación agrupada.
- D023.06 consolidación candidata sin declarar validaciones o publicación.

### ADF-D024
- D024.01 enrutamiento por intención/contexto.
- D024.02 identidad, revisión, objetivo, alcance, permisos, dependencias, restricciones y resultados/evidencia aplicables.
- D024.03 recuperar, comprobar, ejecutar, verificar, persistir, informar.
- D024.04 autorización acumulativa dentro de límites.
- D024.05 corregir incidencias rutinarias, usar alternativas autorizadas y escalar bloqueos materiales.
- D024.06 encadenar implementación, revisión, correcciones, validación y estado sin nueva aprobación redundante.
- D024.07 comunicar resultado, evidencia, límites y siguiente acción.

### ADF-D025
- D025.01 PL0–PL3 como niveles adaptables.
- D025.02 distinguir propuesta, aprobación, preparación y ejecución.
- D025.03 PLAN recupera requisitos, delimita entrega, criterios, riesgo/dependencias, recursos y autorización.
- D025.04 tarea delegada frente a entrega verificable; división justificada.
- D025.05 recursos seleccionados dinámicamente por adecuación, coste y riesgo.
- D025.06 IMPLEMENT sobre revisión y alcance, prueba, corrige, persiste y verifica.
- D025.07 instrucciones con objetivo, alcance, revisión, restricciones y aceptación/pruebas.
- D025.08 rama/PR coherente; commits relacionados; excepciones justificadas.
- D025.09 continuidad verificable ante interrupción.

### ADF-D026
- D026.01 distinguir verificación técnica, revisión, auditoría independiente, validación y aceptación.
- D026.02 V1–V3 según impacto.
- D026.03 REVIEW: revisión exacta, diferencias, requisitos, hallazgos, evidencia.
- D026.04 AUDIT: independencia, revisión, alcance, evidencia.
- D026.05 independencia proporcional; cambios significativos de alto riesgo, críticos y exigidos; Standard en hitos significativos.
- D026.06 severidades INFO/WARNING/ERROR/CRITICAL.
- D026.07 VALIDATE criterios, entorno, resultados reales y pendientes.
- D026.08 corrección, regresión pertinente y control de alcance.
- D026.09 reutilizar evidencia vigente, repetir por impacto.
- D026.10 no declarar preparada entrega con ERROR/CRITICAL o evidencia obligatoria pendiente.

### ADF-D027
- D027.01 fuentes canónicas por dato, chat auxiliar.
- D027.02 conversaciones adaptables.
- D027.03 CTX0–3 progresivo.
- D027.04 STATUS comprueba revisión, estado, evidencia, bloqueo y acción.
- D027.05 RESUME versión, revisión, contexto y autorización; continuar.
- D027.06 HANDOFF suficiente, verificable, sin reabrir decisiones.
- D027.07 checkpoint solo ante información material no recuperable.
- D027.08 interrupción, cuota, herramientas y alternativas.
- D027.09 dirección conserva visión/dependencias; módulos alcance delegado.
- D027.10 coherencia estado/revisión, decisión/autorización, requisito/implementación y evidencia.

### ADF-D028
- D028.01 ADOPT estado real, perfil, brechas y adaptación autorizada.
- D028.02 preservar historial válido, distinguir requisitos inferidos, no reiniciar.
- D028.03 REEVALUATE evidencia, alternativas, impacto y autorización.
- D028.04 beneficio neto, coste, riesgo, reversibilidad.
- D028.05 UPGRADE versiones, compatibilidad, impacto, autorización, ejecución, verificación, registro.
- D028.06 versiones ADF/producto/esquema independientes.
- D028.07 RELEASE candidata, dependencias, validación, autorización y recuperación.
- D028.08 distinguir commit, PR, merge, tag, release, despliegue y activación.
- D028.09 recuperación proporcional al cambio.
- D028.10 mejoras ADF como propuestas separadas; upgrade autorizado.

### ADF-D029
- D029.01 fuente única por responsabilidad.
- D029.02 verificar revisión, archivos y concurrencia, evitar sobrescritura y reevaluar evidencia.
- D029.03 cambios materiales de alcance mediante PLAN autorizado.
- D029.04 evidencia vinculada a alcance, revisión, entorno y dependencias; vigente/invalidada/pendiente.
- D029.05 operaciones especializadas diferidas hasta necesidad.
- D029.06 requisito → entrega → criterio → prueba → evidencia → aceptación; Markdown suficiente.
- D029.07 administración consolidada sin archivos, informes ni aprobaciones redundantes.
- D029.08 sustituir conteo rígido de 26 documentos (12 protocolos y 3 políticas nuevas) por integración en los existentes.
- D029.09 agrupación, verificaciones pertinentes y revisión integral documental, sin WP independientes obligatorios.
- D029.10 conservar validaciones DEL-003; consolidación no autoriza merge/release.

## ADF-D030 — Filosofía de aplicaciones personales

Filosofía aprobada por PO el 2026-12-19; texto en [README](../README.md). La relación detallada de esta sección se redactó el 2026-12-22 para corregir F-01, F-02 y F-08 de la revisión general. Aceptada por PO al autorizar la fusión de la PR #3; ACTIVE desde 1150535 (2026-12-22).

| Modifica | Antes | Ahora |
|---|---|---|
| D003 | Uso personal prioritario, distribución futura posible | Uso exclusivamente personal; distribución fuera de alcance por defecto |
| D005 | Fases 00–14, subsistemas y metadatos multiproyecto | Ciclo funcional de [dirección](../core/PROJECT_DIRECTION.md); OBJ-12 inactivo |
| D006 | P05 por entregas coherentes | P05 por cortes verticales; los demás principios no cambian |
| D007 | Autonomía A0–A4, decisiones C0–C4, trece roles, matriz riesgo × G0–G8 | A0–A3, funciones según necesidad, mínimo obligatorio y puertas condicionales en [gobernanza](../governance/GOVERNANCE.md) |
| D008 | Métricas de agentes, DORA y criterios globales AC exigibles | Métricas opcionales; para v0.1.0 rigen las validaciones de [ROADMAP](../ROADMAP.md) |
| D009, D017.04 | Essential/Standard/Advanced y conjunto fijo de archivos | Lite/Standard y documentación mínima de [INIT](../bootstrap/INIT.md) |
| D010, D016 | Roadmap por versiones v0.2.0–v1.0.0 | Evolución bajo demanda |
| D015 | Tamaño de entrega y autonomía por riesgo, jerarquía L0–L4, recursos R0–R4 | Criterios de división y selección en [eficiencia](../core/RESOURCE_EFFICIENCY.md) |
| D017.03, D021.06 | Checkpoint obligatorio en B04 y B09 | Checkpoint cuando haya información material no recuperable |
| D017.10 | Síntesis nunca elimina normas vigentes | Se mantiene; toda eliminación debe figurar en una decisión, como en esta tabla |
| D019.07 | Leyenda de indicadores visuales | Indicadores solo para estados reales, sin leyenda fija |
| D020.07 | Trece criterios de salida, uno por paso | Tres resultados suficientes agrupados en INIT |

También se derogan la semántica MUST/SHOULD/MAY, que las políticas ya no emplean, el formulario fijo de excepciones y el conteo fijo de documentos de DEL-004.

Se conservan expresamente la precedencia de [principios](../core/PRINCIPLES.md), la accesibilidad como calidad que no se sacrifica, los límites de D005, los requisitos críticos, la seguridad, la integridad, los límites de autorización, la recuperación y los experimentos pendientes. Las autorizaciones históricas se interpretan por su alcance textual, no por la nueva numeración.

## ADF-D031 — Diseño previo, bloques completos y uso universal

Solicitada por PO el 2026-12-22 y aceptada al autorizar la fusión de la PR #3; ACTIVE desde 1150535.

- D031.01 arquitectura y diseño visual se completan y aprueban juntos antes de escribir código de producto; excepciones proporcionales en [entrada](../ENTRYPOINT.md).
- D031.02 desarrollo por bloques concretos y completos; bloque equivale a entrega vertical (P05, D025).
- D031.03 el tamaño del bloque y la lectura selectiva reducen tokens sin omitir pruebas ni controles.
- D031.04 ENTRYPOINT es suficiente por sí solo; los demás documentos aportan detalle bajo demanda.
- D031.05 uso desde cualquier agente o dispositivo mediante mensaje copiable, archivo adjunto y AGENTS del proyecto. No garantiza compatibilidad no probada ni activa la configuración diferida por D022.

## ADF-D032 — Ajustes de la fase 1 tras la primera prueba

Aprobada por PO el 2026-12-22; ACTIVE al integrar en main. Origen: primera ejecución de VAL-01, registrada en [ROADMAP](../ROADMAP.md).

- D032.01 [entrada](../ENTRYPOINT.md) explica cómo elegir perfil; el uso personal no implica Lite.
- D032.02 la fase 1 separa lo pedido de lo propuesto y define una primera versión mínima.
- D032.03 cada pregunta incluye una recomendación; el detalle de arquitectura espera a que se confirme el alcance.
