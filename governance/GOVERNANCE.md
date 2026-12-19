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

## Refinamientos D021
Separar ámbito framework (solo lectura desde proyectos), proyecto (escrituras autorizadas) y checkpoint (ubicación autorizada). Permiso técnico no equivale a autorización; mejoras ADF solo por mantenimiento separado aprobado. Mantener revisión adoptada hasta upgrade autorizado. Aprobación de entrega habilita implementación, pruebas, correcciones y documentación dentro de autonomía; escalar cambios materiales, costes, permisos, riesgos y conflictos según reglas existentes. Distinguir propuesta, aprobación, ejecución, persistencia, verificación, aceptación y cierre como hitos de evidencia, no nueva máquina de estados. No afirmar escritura sin éxito y comprobación. Fallo de herramienta: alternativa o bloqueo; falta de ADF o evidencia obligatoria: no simular ni cerrar. Recuperación según D013/D015 y [dirección](../core/PROJECT_DIRECTION.md).
