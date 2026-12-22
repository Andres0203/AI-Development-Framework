# Roadmap

ADF debe facilitar funcionalidades reales de aplicaciones personales, no convertirse en un producto empresarial. Versiones candidatas condicionadas por evidencia.

| Entrega | Resultado / estado |
|---|---|
| DEL-001 | Fundación, Bootstrap y gobernanza; cerrada e integrada. |
| DEL-002 | Experimentación preliminar; evidencia limitada, validaciones pendientes. |
| DEL-003 | Dirección, recuperación y entrada; integrada con DEL-004 (PR #2 y #3). |
| DEL-004 | Consolidación y simplificación de operaciones según nueva filosofía; integrada en main (PR #3, 1150535). Validaciones operativas pendientes. |
| RELEASE-001 | v0.1.0, primera versión estable; no autorizada. Exige VAL-01, VAL-03, VAL-04, VAL-05 y VAL-06 satisfactorias, ningún ERROR/CRITICAL abierto y autorización explícita del PO. VAL-02 no la condiciona (D022). |

Objetivos de v0.1.0 y v0.2.0 se adaptan a esta consolidación sin multiplicación de protocolos. Continuidad avanzada, adaptadores, plantillas, automatización, CLI, Dashboard, Resource Registry, MCP y métricas históricas quedan bajo demanda, sin versiones ni fechas comprometidas. Historial de criterios, gates y resultados previos: [revisión anterior](https://github.com/Andres0203/AI-Development-Framework/blob/48c41ee5cfc3a5c0908b5693274534db841c5da1/ROADMAP.md).

## DEL-004: criterios vigentes

Diseño previo, bloques completos y uso desde cualquier agente (ADF-D031); coherencia con README; solo Lite/Standard y autonomía A0–A3; cortes verticales; controles y documentación proporcionales; preservar decisiones compatibles y modificaciones trazables; integrar operaciones existentes sin archivos redundantes; verificar referencias, revisión base, concurrencia, persistencia y pendientes. El checkpoint RECOVERED_CONSOLIDATED anterior (AC004-01–14, WP-01–06) se adapta a estos resultados, conservando obligaciones compatibles de integridad, continuidad, autorización, evidencia y publicación. No exigir 26 archivos ni declarar ejecutados los paquetes originales.

### Registro de la entrega

Riesgo medio (documental y recuperable, con efecto en los proyectos que adopten ADF). Aceptación: PO.

| Control | Estado y evidencia |
|---|---|
| G0–G2 alcance, criterios, riesgo | Criterios anteriores; viabilidad documental sin dependencias externas. |
| G3 diseño | Filosofía ADF-D030 y propósito de ADF-D031 aceptados por PO. |
| G4–G5 implementación y verificación | Revisión general de 5a8ab21: CHANGES_REQUIRED, 1 ERROR y 8 WARNING (F-01–F-09). Correcciones incorporadas en la PR #3; comprobación de enlaces e IDs en su descripción. |
| G6 auditoría independiente | Condicional, no exigida por riesgo medio documental. Quien redactó las correcciones hizo también la revisión: no equivale a auditoría independiente. |
| G7 validación | En curso: VAL-01 y VAL-06 parciales; VAL-03–05 pendientes. |
| G8 aceptación | Integración autorizada por PO el 2026-12-22. Cierre pendiente de G7. |

Integrada con merge commit; 48c41ee permanece en la historia de main.

## Validaciones pendientes para v0.1.0

Provienen de DEL-003 y se ejecutan sobre main desde 1150535; cada resultado indica su revisión. Un cambio posterior obliga a repetir solo las afectadas.

| ID | Validación | Estado |
|---|---|---|
| VAL-01 | INIT ChatGPT con el mensaje de README; comprobar que diseña y pide aprobación antes de programar | Parcial: fase 1 probada; falta la aprobación de la fase 2 |
| VAL-02 / EXP-02 | Activación abreviada/configuración permanente | Diferida D022, no cumplida |
| VAL-03 | Recuperación en nueva conversación sin original | Pendiente |
| VAL-04 | Independencia ADF/proyecto y ADF solo lectura | Pendiente |
| VAL-05 | Identificación/persistencia de versión adoptada | Pendiente |
| VAL-06 | Dirección, comunicación, alcance y reducción de redundancias | Parcial: desviaciones corregidas en D032; repetir |

Agrupar T01 (VAL-01/06), T02 (VAL-04/05), T03 (VAL-03), con proyecto ficticio sin implementación de producto; verificar revisión, evidencia, intervenciones, límites y resultados. Comparación/transferencia entre proveedores EXP-03/04 diferidas. No afirmar compatibilidad universal. No release por solo actualizar documentación.

### Primera ejecución — 2026-12-22

ChatGPT con el mensaje de README sobre main (1150535) y una idea real de aplicación con señales en tiempo real y uso en vivo, sin detallar aquí por privacidad. Evidencia: conversación aportada por el PO; no se verificaron sus afirmaciones sobre productos externos.

- Cumplido: fases en orden, sin código, preguntas agrupadas, commit declarado pendiente, sin prometer compatibilidad no comprobada.
- Desviado: eligió Lite cuando correspondía Standard, mezcló lo pedido con lo propuesto, no definió una primera versión y detalló arquitectura antes de confirmar el alcance. Corregido en ADF-D032; falta comprobarlo.
- No probado: aprobación conjunta de arquitectura y diseño visual, construcción por bloques y recuperación.

Avanzar con flujo simplificado en casos representativos y funcionalidades reales autorizadas, sin reiniciar proyectos.
