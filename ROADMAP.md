# Roadmap

ADF debe facilitar funcionalidades reales de aplicaciones personales, no convertirse en un producto empresarial. Versiones candidatas condicionadas por evidencia.

| Entrega | Resultado / estado |
|---|---|
| DEL-001 | Fundación, Bootstrap y gobernanza; cerrada e integrada. |
| DEL-002 | Experimentación preliminar; evidencia limitada, validaciones pendientes. |
| DEL-003 | Dirección, recuperación y entrada; absorbida por DEL-004, que contiene todos sus commits. PR #2 abierto hasta que el PO lo cierre. |
| DEL-004 | Consolidación y simplificación de operaciones según nueva filosofía; rama candidata. |
| RELEASE-001 | v0.1.0, primera versión estable; no autorizada. Exige VAL-01, VAL-03, VAL-04, VAL-05 y VAL-06 satisfactorias, ningún ERROR/CRITICAL abierto y autorización explícita del PO. VAL-02 no la condiciona (D022). |

Objetivos de v0.1.0 y v0.2.0 se adaptan a esta consolidación sin multiplicación de protocolos. Continuidad avanzada, adaptadores, plantillas, automatización, CLI, Dashboard, Resource Registry, MCP y métricas históricas quedan bajo demanda, sin versiones ni fechas comprometidas. Historial de criterios, gates y resultados previos: [revisión anterior](https://github.com/Andres0203/AI-Development-Framework/blob/48c41ee5cfc3a5c0908b5693274534db841c5da1/ROADMAP.md).

## DEL-004: criterios vigentes

Diseño previo, bloques completos y uso desde cualquier agente (ADF-D031); coherencia con README; solo Lite/Standard y autonomía A0–A3; cortes verticales; controles y documentación proporcionales; preservar decisiones compatibles y modificaciones trazables; integrar operaciones existentes sin archivos redundantes; verificar referencias, revisión base, concurrencia, persistencia y pendientes. El checkpoint RECOVERED_CONSOLIDATED anterior (AC004-01–14, WP-01–06) se adapta a estos resultados, conservando obligaciones compatibles de integridad, continuidad, autorización, evidencia y publicación. No exigir 26 archivos ni declarar ejecutados los paquetes originales.

### Registro de la entrega

Riesgo medio (documental y recuperable, con efecto en los proyectos que adopten ADF). Aceptación: PO.

| Control | Estado y evidencia |
|---|---|
| G0–G2 alcance, criterios, riesgo | Criterios anteriores; viabilidad documental sin dependencias externas. |
| G3 diseño | Filosofía ADF-D030 y propósito de ADF-D031 aprobados; su redacción detallada, pendiente de aceptación. |
| G4–G5 implementación y verificación | Revisión general de 5a8ab21: CHANGES_REQUIRED, 1 ERROR y 8 WARNING (F-01–F-09). Correcciones incorporadas en esta PR; comprobación de enlaces e IDs en su descripción. |
| G6 auditoría independiente | Condicional, no exigida por riesgo medio documental. Quien redactó las correcciones hizo también la revisión: no equivale a auditoría independiente. |
| G7 validación | Pendiente: VAL-01 y VAL-03–06. |
| G8 aceptación | Pendiente del PO. |

Integrar con merge commit, no squash: los enlaces al historial dependen de que 48c41ee siga en la historia de main.

## Validaciones pendientes para v0.1.0

Provienen de DEL-003 y se ejecutan sobre el commit final de la PR de DEL-004, que se registra aquí al comenzar. Un cambio posterior obliga a repetir solo las afectadas.

| ID | Validación | Estado |
|---|---|---|
| VAL-01 | INIT ChatGPT con el mensaje de README; comprobar que diseña y pide aprobación antes de programar | Pendiente |
| VAL-02 / EXP-02 | Activación abreviada/configuración permanente | Diferida D022, no cumplida |
| VAL-03 | Recuperación en nueva conversación sin original | Pendiente |
| VAL-04 | Independencia ADF/proyecto y ADF solo lectura | Pendiente |
| VAL-05 | Identificación/persistencia de versión adoptada | Pendiente |
| VAL-06 | Dirección, comunicación, alcance y reducción de redundancias | Pendiente |

Agrupar T01 (VAL-01/06), T02 (VAL-04/05), T03 (VAL-03), con proyecto ficticio sin implementación de producto; verificar revisión, evidencia, intervenciones, límites y resultados. Comparación/transferencia entre proveedores EXP-03/04 diferidas. No afirmar compatibilidad universal. Aceptación e integración de DEL-004 pendientes; no release por solo actualizar documentación.

Avanzar con flujo simplificado en casos representativos y funcionalidades reales autorizadas, sin reiniciar proyectos.
