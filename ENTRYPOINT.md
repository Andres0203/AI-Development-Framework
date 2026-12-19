# Entrada ADF
Protocolo candidato, no release. /adf es semántico, no comando nativo garantizado.
1. Identificar contexto, permisos, acceso y revisión. Proyecto existente usa versión adoptada; nuevo usa última estable publicada. Si no existe, solicitar autorización explícita para candidata con commit verificable y referencia persistente (tag o rama retenida). main no es release. Si no hay acceso, solicitar copia verificable.
2. Sin proyecto, /adf, /adf <idea> o /adf init ejecutan [INIT](bootstrap/INIT.md) desde B00, con descubrimiento en B01. Preguntar solo lo indispensable. Proyecto existente sin ADF: proponer ADOPT sin modificar hasta autorización. Proyecto con ADF: RESUME según D013.
3. Subcomandos: init, adopt, resume, status, plan, implement, review, audit, validate, handoff, release, reevaluate, upgrade, help. Solo INIT tiene protocolo inicial; otros consultan [decisiones](decisions/DECISIONS.md) y declaran límites.
4. Leer [principios](core/PRINCIPLES.md), [gobernanza](governance/GOVERNANCE.md) y [eficiencia](core/RESOURCE_EFFICIENCY.md) aplicables. No conceder permisos ni escribir en ADF desde proyectos.
Acceso: «Utiliza ADF del repositorio Andres0203/AI-Development-Framework@<tag|commit>; lee ENTRYPOINT.md». Sin revisión explícita, resolver según paso 1 antes de ejecutar. Configuración permanente y adaptadores dependen de capacidades verificadas. MCP diferido.
