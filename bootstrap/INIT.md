# INIT — iniciar una aplicación personal

Entrada: idea u objetivo. Recuperar información disponible, preguntar solo lo indispensable; aplicar [entrada](../ENTRYPOINT.md), [dirección](../core/PROJECT_DIRECTION.md), [gobernanza](../governance/GOVERNANCE.md) y [eficiencia](../core/RESOURCE_EFFICIENCY.md).

B00–B05 corresponden a la fase 1 de la entrada, B06–B09 a la fase 2 y B10–B12 preparan la fase 3. B00–B12 son actividades de referencia agrupables, iterables y adaptables según necesidad, no trece fases ni aprobaciones separadas.

| Actividad | Resultado suficiente |
|---|---|
| B00–B01 | Identidad, revisión ADF, permisos, problema, usuario, objetivo, alcance, restricciones y roadmap preliminar. |
| B02–B05 | Alternativas pertinentes, perfil/riesgo, viabilidad, recursos adecuados y experimentos solo ante incertidumbre material. |
| B06–B09 | Requisitos y criterios observables, arquitectura modular, diseño visual de pantallas y flujos (o motivo si no hay interfaz), decisiones materiales, lista ordenada de bloques y pruebas pertinentes. Aprobación conjunta del PO antes de escribir código de producto. |
| B10–B12 | Repositorio independiente, documentación mínima, persistencia y recuperación comprobadas, pendientes y primera entrega autorizada. |

Antes de investigar externamente proteger confidencialidad; sin exponer datos privados si se desconoce autorización. No construir infraestructura para funciones futuras; solo resolver bloqueos indispensables.

## Documentación mínima

Lite: objetivo/alcance, requisitos y arquitectura suficientes, recursos/riesgos pertinentes, instrucciones, perfil y revisión adoptada, roadmap con criterios y evidencia por entrega, decisiones materiales, estado y siguiente acción. AGENTS es obligatorio; README, ROADMAP, STATUS y DECISIONS son ubicaciones recomendadas; consolidar si es fácil recuperar información. Standard: separar requisitos, arquitectura, diseño, seguridad, riesgos, recursos, validación o decisiones solamente cuando complejidad y riesgo lo justifiquen. No generar archivos vacíos. CHANGELOG al publicar cuando sea útil.

Ambos: AGENTS del proyecto es obligatorio y registra siempre perfil, versión ADF (candidate si no publicada), commit verificable con referencia persistente, entrypoint y política de actualización (manual por defecto). Si además se emplea .adf/project.yaml, AGENTS prevalece ante diferencias; conservar project_id, framework.name/repository/version/ref/entrypoint/update_policy, schema_version compatible; candidate si no publicada. YAML/JSON adicionales no obligatorios; no migrar formatos sin beneficio.

### AGENTS del proyecto

Es lo que permite continuar con cualquier agente y desde cualquier dispositivo. Crear en la raíz del repositorio y completar:

```markdown
# Instrucciones para agentes

Este proyecto usa ADF. Lee y sigue la guía en esta revisión:
https://raw.githubusercontent.com/Andres0203/AI-Development-Framework/<commit>/ENTRYPOINT.md

- Versión ADF: candidate (<commit>)
- Actualización de ADF: manual
- Perfil: <Lite o Standard, y motivo>
- Diseño aprobado: <enlace a arquitectura y diseño visual, y fecha>
- Comandos: <instalar, ejecutar, probar>
- Límites propios: <datos sensibles, servicios, restricciones>

Antes de trabajar lee STATUS.md. Desarrolla un bloque completo cada vez.
Al terminar actualiza STATUS.md y ROADMAP.md y guarda en Git.
```

STATUS contiene último bloque cerrado, bloque actual, pendientes, bloqueos y próxima acción. Si una herramienta no lee AGENTS.md por sí sola, crear el archivo que use (por ejemplo CLAUDE.md o GEMINI.md) con la única línea `@AGENTS.md`, sin duplicar contenido.

Antes del repositorio, conservar en un checkpoint autorizado solo información material que no pueda recuperarse ante interrupción; sin secretos. No duplicar una vez persistido. Después de aprobar decisiones relevantes, ejecutar acciones derivadas autorizadas y comenzar la primera funcionalidad cuando esté incluida en alcance. No repetir actividades cerradas ni iniciar cambios fuera del permiso.
