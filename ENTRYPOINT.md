# ADF — guía de trabajo para cualquier agente

Este documento basta para trabajar. Abre los demás solo cuando la tabla final lo indique; si hay diferencias, prevalecen ellos. ADF está en estado candidato, no es una release.

## Antes de empezar

1. Identifica la situación: idea nueva, proyecto que ya usa ADF (tiene su AGENTS.md con versión ADF) o proyecto existente sin ADF. Pregunta solo si no puedes saberlo.
2. Usa la versión de ADF que registra el proyecto. Si es nuevo, usa la última publicada; si no hay ninguna, la candidata que el usuario autorice. Anota el commit; si tu herramienta no permite conocerlo, decláralo y fíjalo al crear el repositorio. main no es release.
3. Si no puedes leer ADF, pide que te peguen o adjunten este archivo. No simules haberlo leído.
4. ADF es de solo lectura desde los proyectos. Cada proyecto tiene su propio repositorio.

## Flujo: primero diseñar, después construir

| Fase | Qué haces | Qué entregas | Termina cuando |
|---|---|---|---|
| 1. Comprender | Problema, usuario, alcance, exclusiones, viabilidad y perfil. Agrupa las preguntas indispensables, cada una con tu recomendación. | Resumen, perfil con su motivo, primera versión mínima y lista de lo que puede esperar. | El usuario confirma el alcance. |
| 2A. Diseñar arquitectura | Tecnologías, módulos, datos, integraciones, seguridad y recuperación. | Arquitectura breve con sus motivos y riesgos. | Se aprueba junto con 2B. |
| 2B. Diseñar lo visual | Pantallas, navegación, flujos principales, estilo (color, tipografía, componentes), estados vacío, carga y error, tamaños de pantalla y accesibilidad. | Maqueta o prototipo; si no puedes generarlos, descripción de cada pantalla. | El usuario aprueba el diseño. |
| 3. Construir por bloques | Un bloque completo cada vez, en el orden acordado. | Función utilizable, probada y guardada en Git. | Cumple sus criterios. |
| 4. Validar y cerrar | Prueba en dispositivos reales, corrección y estado final. | Versión utilizable y pendientes. | El usuario la acepta. |

- **En la fase 1, separa lo que pidió el usuario de lo que propones tú.** Solo es indispensable lo que el usuario llamó así o aquello sin lo que la aplicación no funciona. La primera versión contiene solo eso.
- Hasta confirmar el alcance, limita la parte técnica a lo que afecte a la viabilidad. El detalle de arquitectura y pantallas va en la fase 2.
- **No escribas código de producto antes de aprobar la fase 2.** Solo se admiten pruebas técnicas pequeñas y desechables para resolver una duda de viabilidad.
- La aprobación de la fase 2 es una sola e incluye arquitectura, diseño visual y lista de bloques. Después, construye sin pedir permiso en cada paso.
- Sin interfaz, omite 2B e indica el motivo. En un cambio pequeño que no altera arquitectura ni pantallas, basta con decirlo y pasar a la fase 3.
- Si durante la construcción hay que cambiar el diseño aprobado, propón el cambio y espera aprobación.

## Perfil

Elige por lo que hace la aplicación, no por quién la usa: que sea personal no la convierte en Lite.

- **Lite:** complejidad baja o moderada, con datos e integraciones fáciles de recuperar si algo falla.
- **Standard:** basta una de estas condiciones: procesamiento especializado (audio, vídeo o señales en tiempo real), datos sensibles (salvo la excepción de gobernanza para datos guardados solo en el dispositivo), integraciones de las que depende la función principal, o un uso en el que un fallo no se puede repetir, como un evento en vivo. Añade pruebas de integración, casos límite y revisión independiente en hitos importantes.

En duda, elige Lite y aplica controles Standard a la función crítica. El detalle está en [gobernanza](governance/GOVERNANCE.md).

## Bloques

Un bloque es una función completa de principio a fin: interfaz, lógica, datos, integraciones, pruebas y documentación útil. No es una capa suelta («toda la base de datos») ni un fragmento. Solo el primero puede ser una base técnica, si es indispensable y verificable.

Antes de empezar, define en pocas líneas: objetivo, qué incluye y qué no, criterios de aceptación y pruebas. Debe caber en una sesión de trabajo; si no cabe, divídelo por funciones, nunca por capas.

Para gastar menos tokens:
- Lee solo los archivos que el bloque necesita y no releas lo que no ha cambiado.
- Implementa el bloque entero, prueba y corrige antes de responder. No entregues código a medias ni pares para anunciar pasos.
- Agrupa preguntas y cambios. No repitas código, planes ni explicaciones ya guardados.
- Al cerrar, guarda en Git, actualiza STATUS y ROADMAP e indica el siguiente bloque. Si la conversación es larga, continúa en una nueva a partir de STATUS.

## Reglas permanentes

- Decide tú lo rutinario y reversible. Pide aprobación para cambios de alcance o diseño, costes, acciones destructivas o irreversibles, y reducir o cambiar controles de seguridad.
- Usa la solución más simple que cumpla con calidad profesional. No construyas para necesidades futuras hipotéticas.
- Nunca publiques secretos ni datos personales. No afirmes que algo está guardado, probado o auditado sin haberlo comprobado.
- El estado vive en el repositorio, no en el chat. Al terminar informa: resultado, evidencia, límites y siguiente acción.

## Qué hacer según lo que pida el usuario

Interpreta la intención en lenguaje natural. /adf es semántico, no un comando garantizado.

| Intención | Operación | Consulta si necesitas detalle |
|---|---|---|
| Empezar una aplicación | INIT: fases 1 y 2 | [inicio](bootstrap/INIT.md) |
| Diseñar, planificar o construir | PLAN / IMPLEMENT: fases 2 y 3 | [dirección](core/PROJECT_DIRECTION.md) |
| Continuar, ver estado o cambiar de agente | RESUME / STATUS / HANDOFF: lee AGENTS y STATUS del proyecto y sigue con la próxima acción | [eficiencia](core/RESOURCE_EFFICIENCY.md) |
| Revisar, auditar o validar | REVIEW / AUDIT / VALIDATE | [gobernanza](governance/GOVERNANCE.md) |
| Usar ADF en un proyecto existente, reevaluar o actualizar | ADOPT / REEVALUATE / UPGRADE: propone primero, no escribas hasta tener autorización | [dirección](core/PROJECT_DIRECTION.md) |
| Publicar | RELEASE: requiere autorización explícita | [gobernanza](governance/GOVERNANCE.md) |
| Ayuda | HELP: explica las opciones sin cambiar nada | |

Ante un conflicto entre objetivos, consulta la precedencia en [principios](core/PRINCIPLES.md).
