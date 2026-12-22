# Eficiencia y continuidad

Planificación precisa, implementación agrupada, autonomía controlada, validación rigurosa y proporcional. Reducir redundancia, nunca controles necesarios.

- Una rama y PR por entrega funcional coherente cuando se use PR; commits internos. Dividir solo por dependencia, riesgo, aislamiento, incertidumbre, reversibilidad, cuota o imposibilidad de validar conjuntamente. Comprobar revisión base y concurrencia antes de persistir; no sobrescribir cambios ajenos. Revalidar evidencia afectada.
- Desarrollar por bloques completos según [entrada](../ENTRYPOINT.md): una instrucción con todo lo necesario, implementación, pruebas y corrección en la misma ejecución, sin entregas a medias. Evitar tanto microbloques, que repiten contexto, como bloques que no caben en una sesión.
- Prompts concisos: objetivo, revisión/referencias, alcance/exclusiones, restricciones, criterios, pruebas necesarias y autonomía. Referenciar instrucciones permanentes. No pedir aprobación por tarea rutinaria.
- Elegir recursos por capacidad, coste/cuota, dificultad, seguridad y calidad. Herramientas deterministas cuando suficientes. ChatGPT dirección/investigación, Stitch UX, Codex principalmente implementación/depuración/pruebas, Claude revisión especializada/independiente; sin proveedor ni servicio de pago obligatorio.
- V1 verificación local; V2 entrega; V3 módulo/release cuando proceda. Reusar evidencia solo si alcance, revisión/componentes, dependencias y entorno vigentes y ninguna obligación exige repetir. No perseguir cobertura artificial ni auditorías reiterativas; ver [gobernanza](../governance/GOVERNANCE.md).

## Continuidad

Git y fuentes canónicas contienen requisitos, decisiones, instrucciones, estado, código y evidencia; chat auxiliar. STATUS: verificar revisión, estado, pendientes, bloqueos y siguiente acción; actualizar fuente existente solo al cambiar situación material. RESUME: identificar proyecto, versión adoptada, revisión y estado recuperable, alcance y autorización. CTX-0 identidad/instrucciones/estado; CTX-1 requisitos/decisiones pertinentes; CTX-2 arquitectura/dependencias/evidencia; CTX-3 integral si necesario. Continuar sin repetir cierres.

HANDOFF: proyecto, versión/revisión, objetivo, alcance, restricciones, decisiones, archivos/cambios no persistidos, pruebas vigentes/invalidadas/pendientes, riesgos y próxima acción autorizada. Checkpoint antes de agotamiento de cuota, interrupción o cambio de conversación/agente cuando exista información material no recuperable de Git; no duplicar lo comprobado ni incluir secretos. Probar alternativa autorizada ante fallo de herramienta; si bloqueado, informar evidencia y punto exacto de recuperación.

## Progreso real

Medir funcionalidades usables, estabilidad cotidiana, integridad de datos, UX, rendimiento, defectos relevantes, tiempo, cuota por funcionalidad, retrabajo e intervenciones humanas. Número de pruebas, documentos, commits, PR y decisiones son secundarios. Medir solo lo útil; identificar proveedor/modelo/unidad en comparaciones, desconocido no es cero. Sin metas numéricas de ahorro sin línea base.
