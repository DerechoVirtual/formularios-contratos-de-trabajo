---
name: indice
description: "Índice de los 54 formularios de Contratos de trabajo y contratación laboral — Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos de trabajo y contratación laboral — Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras: índice de formularios

> Plugin `formularios-contratos-de-trabajo` · 54 formularios · normativa revisada el 25-11-2026.

## Qué es

Para contratar: contratos indefinidos, temporales y formativos tras la reforma de 2021, fijos discontinuos, relaciones laborales especiales (alta dirección, deportistas, artistas, representantes de comercio, hogar), periodo de prueba, pactos y cláusulas del contrato, ETT y cesión de trabajadores, y su información y comunicación.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-de-trabajo:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-de-trabajo-contratos-1`: Contratos y pactos I
- `formularios-contratos-de-trabajo-contratos-2`: Contratos y pactos II
- `formularios-contratos-de-trabajo-contratos-3`: Contratos y pactos III
- `formularios-contratos-de-trabajo-contratos-4`: Contratos y pactos IV

### Recursos (1)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0106 | Recurso del aspirante contra la denegación de su admisión como socio trabajador de cooperativa | `recurso-aspirante-contra-denegacion-admision-como-lab-0106` |
### Estatutos, actas, certificaciones y escrituras (5)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0100 | Anuncio a los trabajadores temporales de las vacantes existentes en la empresa | `anuncio-trabajadores-temporales-vacantes-existentes-lab-0100` |
| LAB-0103 | Certificado de la entidad que acredita las tareas de voluntariado realizadas | `certificado-entidad-acredita-tareas-voluntariado-lab-0103` |
| LAB-0134 | Certificado de la empresa, sin efectos académicos, de las prácticas realizadas por el trabajador | `certificado-empresa-sin-efectos-academicos-practicas-lab-0134` |
| LAB-0137 | Certificado de la empresa al terminar el contrato para la formación y el aprendizaje | `certificado-empresa-terminar-contrato-formacion-lab-0137` |
| LAB-0138 | Certificado de la empresa al terminar el contrato para la obtención de práctica profesional | `certificado-empresa-terminar-contrato-obtencion-lab-0138` |
### Comunicaciones, requerimientos y cartas (9)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0089 | Carta de la empresa al trabajador fijo discontinuo que le comunica la interrupción de la actividad | `carta-empresa-trabajador-fijo-discontinuo-le-comunica-lab-0089` |
| LAB-0104 | Carta de recomendación de la empresa sobre un trabajador | `carta-recomendacion-empresa-sobre-trabajador-lab-0104` |
| LAB-0105 | Aviso de fijeza por superar la duración máxima del contrato por circunstancias de la producción | `aviso-fijeza-superar-duracion-maxima-contrato-lab-0105` |
| LAB-0112 | Comunicación de la contratista a cada trabajador de la empresa principal donde prestará servicios | `comunicacion-contratista-cada-trabajador-empresa-lab-0112` |
| LAB-0116 | Aviso a la persona trabajadora de la prórroga de su contrato acogido a un Real Decreto | `aviso-persona-trabajadora-prorroga-contrato-acogido-lab-0116` |
| LAB-0120 | Solicitud a la autoridad laboral para emplear a menores en trabajos prohibidos | `solicitud-autoridad-laboral-emplear-menores-trabajos-lab-0120` |
| LAB-0127 | Requerimiento al representante de comercio para que entregue sus partes diarios de trabajo | `requerimiento-representante-comercio-entregue-partes-lab-0127` |
| LAB-0141 | Comunicación de la ETT a la empresa usuaria con la documentación de los trabajadores cedidos | `comunicacion-ett-empresa-usuaria-documentacion-lab-0141` |
| LAB-0142 | Comunicación de la empresa usuaria a la ETT de los incumplimientos del trabajador cedido | `comunicacion-empresa-usuaria-ett-incumplimientos-lab-0142` |
### Escritos de trámite y otros (39)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0004 | Información al trabajador sobre los elementos esenciales del contrato | `informacion-trabajador-sobre-elementos-esenciales-lab-0004` |
| LAB-0005 | Información al trabajador sobre los elementos esenciales del contrato (en valenciano) | `informacion-trabajador-sobre-elementos-esenciales-lab-0005` |
| LAB-0006 | Información al trabajador sobre los elementos esenciales del contrato (en euskera) | `informacion-trabajador-sobre-elementos-esenciales-lab-0006` |
| LAB-0007 | Información al trabajador sobre los elementos esenciales del contrato (en gallego) | `informacion-trabajador-sobre-elementos-esenciales-lab-0007` |
| LAB-0008 | Información al trabajador sobre los elementos esenciales del contrato (en catalán) | `informacion-trabajador-sobre-elementos-esenciales-lab-0008` |
| LAB-0009 | Información al trabajador sobre los elementos esenciales del contrato - carta | `informacion-trabajador-sobre-elementos-esenciales-lab-0009` |
| LAB-0010 | Pedir información sobre los elementos esenciales de la relación laboral | `pedir-informacion-sobre-elementos-esenciales-relacion-lab-0010` |
| LAB-0011 | Llamamiento a la actividad del fijo discontinuo - comunicación de la empresa | `llamamiento-actividad-fijo-discontinuo-comunicacion-lab-0011` |
| LAB-0012 | Prórroga del contrato de trabajo acogida al Real Decreto - comunicación (en valenciano) | `prorroga-contrato-trabajo-acogida-real-decreto-lab-0012` |
| LAB-0013 | Prórroga del contrato de trabajo acogida al Real Decreto - comunicación (en euskera) | `prorroga-contrato-trabajo-acogida-real-decreto-lab-0013` |
| LAB-0014 | Prórroga del contrato de trabajo acogida al Real Decreto - comunicación (en gallego) | `prorroga-contrato-trabajo-acogida-real-decreto-lab-0014` |
| LAB-0015 | Prórroga del contrato de trabajo acogida al Real Decreto - comunicación (en catalán) | `prorroga-contrato-trabajo-acogida-real-decreto-lab-0015` |
| LAB-0016 | Llamamiento a la actividad de fijos discontinuos - comunicación (en catalán) | `llamamiento-actividad-fijos-discontinuos-comunicacion-lab-0016` |
| LAB-0017 | Llamamiento a la actividad de fijos discontinuos - comunicación (en gallego) | `llamamiento-actividad-fijos-discontinuos-comunicacion-lab-0017` |
| LAB-0018 | Llamamiento a la actividad de fijos discontinuos - comunicación (en euskera) | `llamamiento-actividad-fijos-discontinuos-comunicacion-lab-0018` |
| LAB-0019 | Llamamiento a la actividad de fijos discontinuos - comunicación (en valenciano) | `llamamiento-actividad-fijos-discontinuos-comunicacion-lab-0019` |
| LAB-0020 | Novación de fijo discontinuo a indefinido ordinario - acuerdo | `novacion-fijo-discontinuo-indefinido-ordinario-acuerdo-lab-0020` |
| LAB-0064 | Plan individual de formación | `plan-individual-formacion-lab-0064` |
| LAB-0069 | Pedir trabajar a distancia | `pedir-trabajar-distancia-lab-0069` |
| LAB-0070 | Plan formativo | `plan-formativo-lab-0070` |
| LAB-0071 | Currículum anónimo | `curriculum-anonimo-lab-0071` |
| LAB-0073 | Pedir que el contrato de trabajo conste por escrito | `pedir-contrato-trabajo-conste-escrito-lab-0073` |
| LAB-0075 | Memoria sobre la organización de una empresa de trabajo temporal | `memoria-sobre-organizacion-empresa-trabajo-temporal-lab-0075` |
| LAB-0077 | Interrupción de actividad del TRADE - comunicación | `interrupcion-actividad-trade-comunicacion-lab-0077` |
| LAB-0079 | Puesta a disposición - contrato | `puesta-disposicion-contrato-lab-0079` |
| LAB-0080 | Registro de contratos de puesta a disposición (CPD) | `registro-contratos-puesta-disposicion-cpd-lab-0080` |
| LAB-0090 | Petición del trabajador para pasar de jornada completa a contrato a tiempo parcial | `peticion-trabajador-pasar-jornada-completa-contrato-lab-0090` |
| LAB-0101 | Respuesta de la empresa que rechaza convertir el contrato a tiempo parcial o a tiempo completo | `respuesta-empresa-rechaza-convertir-contrato-tiempo-lab-0101` |
| LAB-0109 | Petición para ingresar como socio trabajador en una cooperativa | `peticion-ingresar-como-socio-trabajador-cooperativa-lab-0109` |
| LAB-0110 | Cuestionario de calidad de las acciones formativas organizadas por las empresas | `cuestionario-calidad-acciones-formativas-organizadas-lab-0110` |
| LAB-0111 | Cuestionario de calidad de las acciones de formación profesional para el empleo | `cuestionario-calidad-acciones-formacion-profesional-lab-0111` |
| LAB-0117 | Llamamiento a las personas trabajadoras fijas discontinuas para reincorporarse a la actividad | `llamamiento-personas-trabajadoras-fijas-discontinuas-lab-0117` |
| LAB-0118 | Encabezamiento del contrato de trabajo de un menor de edad o de un adulto con capacidad limitada | `encabezamiento-contrato-trabajo-menor-edad-adulto-lab-0118` |
| LAB-0121 | Autorización del representante legal para que trabaje un menor o un adulto con capacidad limitada | `autorizacion-representante-legal-trabaje-menor-adulto-lab-0121` |
| LAB-0128 | Precontrato de trabajo entre la empresa y el candidato | `precontrato-trabajo-entre-empresa-candidato-lab-0128` |
| LAB-0133 | Oferta de contrato tipo del convenio colectivo para jugadores de baloncesto de la Liga ACB | `oferta-contrato-tipo-convenio-colectivo-jugadores-lab-0133` |
| LAB-0135 | Escrito del trabajador cedido ilegalmente que opta por ser fijo en la empresa cesionaria | `escrito-trabajador-cedido-ilegalmente-opta-ser-fijo-lab-0135` |
| LAB-0136 | Copia básica del contrato de trabajo para la representación legal | `copia-basica-contrato-trabajo-representacion-legal-lab-0136` |
| LAB-0139 | Petición al Servicio Público de Empleo de certificado del tiempo trabajado con contratos formativos | `peticion-servicio-publico-empleo-certificado-tiempo-lab-0139` |
