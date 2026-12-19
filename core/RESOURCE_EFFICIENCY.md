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

## Refinamientos D019–D021
Aplicar [dirección](PROJECT_DIRECTION.md): reutilizar respuestas, agrupar decisiones materiales, investigar incertidumbre verificable y ejecutar unidades completas autorizadas sin pedir permisos repetidos. No introducir controles/documentos sin beneficio justificable en riesgo, calidad, trazabilidad, recuperación, retrabajo o eficiencia. Checkpoint obligatorio en B04/B09, decisión material no persistida, cambio de conversación/agente con trabajo no persistido o interrupción prevista; repositorio verificado sustituye checkpoint redundante. Preguntas y ajustes menores no requieren archivo adicional. Recuperar contexto mínimo y ampliar por dependencias, contradicción o riesgo.
