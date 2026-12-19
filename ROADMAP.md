# Roadmap
Roadmap vigente según D010, refinado por D011–D015 y D017; sustituye objetivos de versión históricos de D005.
- v0.1.0: núcleo, gobernanza, eficiencia, Bootstrap integrado en INIT (D017), entrada semántica y autodescubrimiento, versión verificable.
- v0.2.0: protocolos operativos, subcomandos, plantillas, upgrade.
- v0.3.0: continuidad avanzada y adaptadores.
- v0.4.0: automatización de calidad e integridad.
- v0.5.0: CLI y migraciones.
- v0.6.0: métricas históricas y Resource Registry separado.
- v0.7.0: coordinación semiautónoma.
- v1.0.0: estabilidad validada en proyectos reales.
MCP futuro lejano, sin compromiso ni versión. Dashboard separado, no administración central.
DEL-001 fundación documental; DEL-002 pruebas con agentes independientes; DEL-003 auditoría/correcciones; RELEASE-001 publicación tras aceptación. No hay release todavía.

## Criterios de aceptación de DEL-001
Criterios específicos de entrega, distintos de los criterios globales D008.
- AC-001: Preservar decisiones aprobadas y modificaciones vigentes.
- AC-002: Eliminar contradicciones normativas.
- AC-003: Identificar fuentes canónicas.
- AC-004: Interpretar la entrada semántica /adf.
- AC-005: Definir inicialización independiente de proyectos.
- AC-006: Impedir modificaciones automáticas al repositorio ADF desde proyectos.
- AC-007: Aplicar eficiencia sin reducir calidad.
- AC-008: Persistir los diez documentos fundacionales.
- AC-009: Permitir recuperación sin la conversación original; validación experimental en DEL-002.
- AC-010: Mantener MCP fuera del roadmap activo.

## Registro de puertas — DEL-001 / R3
Riesgo medio; autonomía A3. Responsable de aceptación: Product Owner.
| Puerta | Aplicabilidad y criterio | Responsable | Evidencia / estado |
|---|---|---|---|
| G0 | M: alcance fundacional aprobado | PO | DEL-001 aprobado |
| G1 | M: AC-001–010 | PO / Lead | criterios de entrega aprobados; AC-009 experimental pendiente |
| G2 | M: viabilidad documental y riesgo | Lead | revisión documental; experimentos DEL-002 pendientes |
| G3 | C: diseño UX no aplica, arquitectura documental sí | Lead / PO | D009–D017 aprobadas |
| G4 | M: diez documentos y correcciones | Implementador | PR #1, R1 83d017ae; R2 revisada; R3 documental |
| G5 | M: referencias, IDs, persistencia | Implementador | R2 bdcc861: 28/28 enlaces, 10/10 archivos; R3: 10 criterios definidos y lectura exacta verificada en 125a35f |
| G6 | C: auditoría independiente exigida por PO | Independent Reviewer (Claude Code) | R2 bdcc861: APPROVED_WITH_CONDITIONS, 0 ERROR/CRITICAL; W-06 ratificado por PO; R2-01 corregido en 125a35f |
| G7 | M: validación documental de entrega | Lead | R2 revisión diferencial sin regresiones; ratificación normativa aprobada; G8 aprobada por PO; INIT experimental DEL-002 |
| G8 | M: aceptación humana | PO | G8 aprobada explícitamente por PO; integración autorizada |

## Repriorización D018
DEL-002: evidencia preliminar de URL, RAW y bundle; comparación y transferencia entre proveedores diferidas a v0.3.0. DEL-003: consolidación de dirección y comunicación, alcance, B00, recuperación y eficiencia. Antes de RELEASE-001: validar INIT en ChatGPT, EXP-02, recuperación sin conversación original dentro de ChatGPT y EXP-05; no declarar compatibilidad universal. Bundle oficial diferido; prototipo conservado en rama experimental.

## DEL-003 — Criterios aprobados
Riesgo medio, A3, una entrega y PR. AC-003-01 preservar D001–D018; 02 incorporar 27 disposiciones D019–D021; 03 política canónica de dirección; 04 salidas B00–B12; 05 PL0–PL3; 06 evitar redundancia y ampliación no autorizada; 07 separar ámbitos; 08 recuperación entre conversaciones; 09 coherencia y referencias; 10 independencia y selección adaptativa; 11 evitar administración redundante; 12 explicitar pruebas pendientes/diferidas.
Validación previa a release: VAL-01 INIT ChatGPT; VAL-02 /adf configurado; VAL-03 recuperación nueva conversación; VAL-04 independencia repositorios; VAL-05 versión; VAL-06 dirección/comunicación. Comparación y transferencia entre proveedores diferidas.
| Puerta | Aplicabilidad y criterio | Responsable | Estado |
|---|---|---|---|
| G0 | M alcance DEL-003 | PO | aprobado |
| G1 | M AC-003-01–12 | PO | aprobado |
| G2 | M riesgo medio, viabilidad documental | Lead | aprobado; pruebas operativas pendientes |
| G3 | C diseño documental relevante | PO | D019–D021 aprobadas |
| G4 | M diez documentos | Implementador | verificar PR |
| G5 | M integridad y referencias | Implementador | pendiente |
| G6 | C revisión independiente según impacto | Lead | determinar antes de cierre |
| G7 | M validación documental y pruebas aplicables | Lead | pendiente |
| G8 | M aceptación | PO | pendiente |
