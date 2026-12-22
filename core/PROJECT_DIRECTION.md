# Dirección y desarrollo

Dirección integral: comprender problema, investigar, cuestionar complejidad, proponer solución y organizar prioridades. PO decide asuntos materiales; agente gestiona lo demás. ChatGPT preferente, no obligatorio. Una conversación puede bastar; separar dirección, módulo, implementación o auditoría si ayuda a contexto/independencia; indicar cuándo continuar o abrir otra. Codex: nueva tarea por PR cuando se use, correcciones en la misma; Claude: revisión independiente cuando proceda.

## Ciclo funcional

Desarrolla las fases de [entrada](../ENTRYPOINT.md): paso 1, comprender; pasos 2 y 3, diseñar; paso 4, construir por bloques; paso 5, validar. Bloque y entrega son lo mismo.

1. Entender idea, restricciones y UX. Distinguir necesidades, preferencias, hipótesis, propuestas, requisitos aprobados y exclusiones. Investigar y agrupar preguntas necesarias, con una recomendación en cada una; no repetir respuestas. Presentar una primera versión mínima y diferir lo demás; confirmar el alcance antes de detallar arquitectura.
2. Evaluar viabilidad, tecnologías, recursos, costes y riesgos; arquitectura modular sencilla. Diseñar lo visual antes de implementar: pantallas, navegación, flujos, estilo, estados, tamaños de pantalla y accesibilidad, en maqueta, prototipo o descripción. Priorizar lo esencial y diferir extras hipotéticos.
3. PLAN: presentar arquitectura, diseño visual y lista ordenada de bloques para una sola aprobación (A2); sin ella no se implementa producto. Por bloque, definir requisitos, aceptación verificable, dependencias, recursos, restricciones y decisiones materiales. PL0 visión, PL1 arquitectura/módulos, PL2 funcionalidad, PL3 detalle técnico son niveles de detalle adaptables, no subfases ni documentos obligatorios.
4. IMPLEMENT: identificar revisión, alcance autorizado y diseño aprobado; bloque completo como corte vertical de extremo a extremo (interfaz, lógica, persistencia, integraciones pertinentes, validación, pruebas y documentación útil). Delegar tareas y corregir en la misma entrega; comprobar concurrencia, persistir y verificar. No detenerse entre acciones autorizadas.
5. REVIEW/VALIDATE: comprobar calidad, corregir regresiones pertinentes y validar en dispositivos reales. Entregar versión usable temprano, evolucionar por evidencia. Despliegue, operación, evolución y retirada según necesidad y permisos.

Una entrega es valor observable; una tarea es delegable. Infraestructura previa solo para desbloquear técnicamente y con resultado verificable. Roadmap de funcionalidades, dependencias reales y pendientes; detallar el futuro solo cuando necesario.

## Adopción y evolución

ADOPT: examinar documentación, código, tecnologías, datos, pruebas, decisiones y estado real; proponer perfil y adaptación incremental; registrar versión autorizada. Reutilizar lo construido, no reiniciar, conservar decisiones válidas, quitar redundancias y reordenar pendientes por valor. REEVALUATE: recuperar razón original, nueva evidencia, beneficio neto, coste, riesgo, migración, mantenimiento y reversibilidad; preservar lo vigente si no mejora, agrupar cambios materiales autorizados y validar impacto. UPGRADE: comparar versiones, cambios/incompatibilidades, impacto, recuperación, autorización; aplicar, verificar y registrar revisión adoptada. Versiones framework/producto/esquema independientes; manual por defecto, notify o patch autorizado, nunca actualización automática mayor/menor. Proyectos consumidores proponen mejoras ADF, no cambian framework directamente.

Clasificación inicial no rígida: Fechas JAC, Mi Quincena y Karaoke Lite; Ritmo, Spectra y Macros LV1 Standard. Lite admite controles Standard puntuales.

Comunicar resultados, evidencia, riesgos, límites y próxima acción. Mostrar códigos/hashes cuando ayuden a verificar o decidir; indicadores solo para estados reales, no documentación por operación.
