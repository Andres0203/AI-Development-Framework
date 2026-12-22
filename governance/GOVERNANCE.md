# Gobernanza y calidad

El Product Owner (PO) mantiene autoridad sobre objetivos, decisiones materiales y publicación. Asignar funciones de dirección, implementación, revisión u otras solo cuando aporten valor.

## Perfiles (solo dos)

| | Lite | Standard |
|---|---|---|
| Aplicación | Complejidad baja/moderada | Procesamiento especializado, datos sensibles, integraciones de las que depende la función principal o fiabilidad exigente, incluido el uso en vivo |
| Plan y diseño | Esencial y modular sencillo | Estructurado, contratos solo cuando necesarios |
| Pruebas | Lógica relevante, datos y flujos principales, validación real | Además integración, casos límite relevantes e independencia en hitos significativos |
| Documentación | Mínima suficiente | Técnica selectiva |
| Seguridad | Básica proporcional | Adaptada a riesgos específicos |

Mismo objetivo de calidad profesional; Lite puede aplicar controles Standard a una función crítica. Standard no significa empresarial. Clasificar riesgo por mayor impacto plausible: bajo local reversible; medio persistencia/integración recuperable; alto datos sensibles, pérdida material o recuperación difícil; crítico daño físico, pérdida irreversible grave o seguridad crítica. Considerar incertidumbre, exposición y reversibilidad. Aplicar controles críticos en cualquier perfil.

El uso personal no determina el perfil: ambos son para aplicaciones personales. Relación riesgo-perfil: bajo o medio, Lite salvo que se cumpla un criterio de Standard; alto o crítico, Standard. Datos sensibles: salud, financieros, credenciales, biométricos o personales de terceros. Excepción: si solo se guardan en el dispositivo, sin transmisión externa ni conexión con cuentas, puede usarse Lite justificándolo y aplicando controles Standard a su almacenamiento, copia y recuperación. La excepción cambia el perfil, no el riesgo ni las auditorías que este exige.

## Autonomía aprobada

| Nivel | Regla |
|---|---|
| A0 | Decisión operativa rutinaria: ejecutar sin preguntar. |
| A1 | Técnica reversible de bajo riesgo: resolver, ejecutar e informar. |
| A2 | Funcional/arquitectónica significativa: agrupar y solicitar aprobación conjunta. |
| A3 | Crítica, irreversible, destructiva, reducción o cambio de controles de seguridad, coste adicional o fuera de alcance: aprobación explícita. |

Corregir un fallo de seguridad sin reducir ni cambiar controles se clasifica como cualquier corrección (A0–A2). Sustituye escala histórica A0–A4: allí A3 significaba implementación supervisada; aquí, aprobación explícita. Interpretar autorizaciones previas por alcance textual original. Autorización de unidad completa habilita documentación, commits, pruebas, correcciones y comprobación derivadas. No ampliar alcance, permisos o costes unilateralmente; no confundir aprobación de entrega con permiso de merge/release. Escalar riesgo material, conflicto no resoluble, permiso o evidencia indispensable ausente. No volver a pedir autorización de operaciones ya aprobadas.

## Seguridad, calidad y aceptación

Proteger credenciales/claves, datos personales/financieros/de salud, integridad, copias y recuperación, costes inesperados, entradas/respuestas externas y destrucción accidental. Controles adicionales por exposición y riesgo real, no por estándares corporativos por defecto.

- REVIEW: identificar revisión, cambios, criterios, riesgos y evidencia; detectar desviaciones, corregir y verificar regresión relevante.
- AUDIT: independencia real cuando aporte valor, en hitos significativos de Standard, cambios significativos de alto riesgo, entregas críticas y cuando una política/autorización vigente la exija. Registrar revisión, alcance, revisor, hallazgos y límites. Autoevaluación/CI no equivalen a auditoría independiente.
- VALIDATE: comprobar criterios y entorno objetivo; lógica crítica, persistencia, flujos principales, pruebas de integración y límites con impacto, regresión y seguridad aplicables; validar en dispositivos reales. Registrar resultado satisfactorio, fallo, pendiente o no aplicable con motivo; no inventar evidencia.
- INFO opcional; WARNING corregir o justificar riesgo residual; ERROR bloquea cierre; CRITICAL bloquea y escala. Corregir y repetir verificaciones afectadas. Reutilizar evidencia solo mientras revisión, componentes, alcance, dependencias y entorno sean aplicables.
- G0–G8 como comprobaciones agrupables: alcance, criterios, viabilidad/riesgo, diseño aplicable, implementación, verificación, independencia si aplica, validación, aceptación. No nueve aprobaciones ni matriz obligatoria por entrega. Mínimo obligatorio en ambos perfiles: alcance y criterios (G0–G1), viabilidad y riesgo (G2), implementación y verificación (G4–G5), validación (G7) y cierre (G8). G3 si se introduce o modifica diseño relevante: arquitectura y diseño visual aprobados antes de implementar; G6 en los casos de AUDIT. Standard añade las pruebas de su perfil. Registrar en ROADMAP, junto a cada entrega, riesgo, criterios, resultado y evidencia; basta una línea cuando sea suficiente. No aplicable requiere motivo. No cerrar con evidencia obligatoria ausente o ERROR/CRITICAL. Aceptación humana cuando impacto/alcance la requiera; cierre rutinario delegado.

Distinguir propuesta, aprobación, ejecución, persistencia, verificación, aceptación y cierre. Usar estados existentes cuando ayuden a recuperar trabajo: PROPOSED, APPROVED, READY, IN_PROGRESS, BLOCKED, IN_REVIEW, CHANGES_REQUIRED, VERIFIED, ACCEPTED, CLOSED, DEFERRED, CANCELLED, SUPERSEDED. No crear estados paralelos; [integridad](../decisions/DECISIONS.md).

RELEASE: identificar versión candidata, dependencias, criterios, pruebas aplicables, riesgos residuales y recuperación (Git para documentos, respaldo/migración verificados para datos). Requiere autorización explícita de publicación. Diferenciar commit, PR, merge, tag, release, despliegue y activación. Comprobar publicación y registrar resultado real, SemVer y versiones independientes.
