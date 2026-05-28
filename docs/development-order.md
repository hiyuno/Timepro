# Walo Timeline Planner: Orden Ideal de Desarrollo

## Punto de partida

La base actual del repo es documental: existe `PRD.md`, una spec de producto y un agente PM, pero todavia no hay aplicacion, stack, base de datos, autenticacion ni integraciones implementadas.

Por eso el desarrollo debe avanzar de lo mas estructural a lo mas inteligente:

1. modelo de datos y permisos;
2. templates y generacion de timelines;
3. tracking interno;
4. scheduling con Google Calendar;
5. automatizaciones, activity log e IA read-only;
6. mejoras posteriores.

El objetivo es que cada fase deje un producto usable, aunque sea limitado.

## Fase 0: Fundacion tecnica

Esta fase no agrega features visibles grandes, pero evita rehacer todo despues.

### Construir primero

- Estructura base de la app dentro de Walo Panel.
- Autenticacion usando usuarios existentes de Walo Panel.
- Roles internos mapeados a los roles del PRD:
  - Lead.
  - Creative / Designer.
  - Accounts.
  - Creative Director / Head.
  - Admin / Ops.
  - Manager / Leadership.
- Base de datos inicial.
- Sistema basico de permisos por rol.
- Layout principal:
  - lista de proyectos;
  - detalle de proyecto;
  - seccion de templates;
  - espacio futuro para AI Summary.

### Datos minimos

- `User` o referencia al usuario existente de Walo Panel.
- `ProcessTemplate`.
- `TemplateStage`.
- `Project`.
- `ProjectMember`.
- `ProjectStage`.
- `Meeting`.
- `ActivityLog`.

### Por que va primero

Todo el producto depende de saber quien es el usuario, que puede hacer y como se guardan proyectos, etapas y juntas. Sin esto, Calendar, IA, tracking y permisos se vuelven parches.

## Fase 1: Process Templates manuales

Primera feature real para Admin / Ops.

### Construir

- Listado de process templates.
- Crear template.
- Editar template.
- Eliminar o archivar template.
- Agregar etapas ordenadas.
- Definir tipo de etapa:
  - Work Period.
  - Internal Review.
  - Creative Approval.
  - Accounts Approval.
  - Client Review.
  - Final Delivery.
- Definir duracion sugerida entre etapas.
- Definir duracion sugerida de junta.
- Definir roles sugeridos.
- Definir si requiere completion manual.

### Dejar fuera por ahora

- Analytics de templates.
- Sugerencias automaticas.
- Versionado avanzado.

### Criterio de exito

Admin / Ops puede crear un template de Print, Branding o Campaign y guardarlo con sus etapas principales.

## Fase 2: Project Setup desde template

Aqui nace el flujo central del producto.

### Construir

- Crear proyecto nuevo.
- Seleccionar process template.
- Definir:
  - nombre del proyecto;
  - project lead;
  - integrantes;
  - roles de cada integrante;
  - kickoff;
  - deadline / final delivery;
  - notas iniciales.
- Copiar etapas del template al proyecto.
- Crear `ProjectStage` a partir de `TemplateStage`.
- Crear meetings iniciales para etapas que son juntas.
- Mantener independencia entre template y proyecto.

### Logica necesaria

- Generar timeline base desde kickoff y deadline.
- Respetar orden de etapas.
- Asignar owners y attendees sugeridos segun roles.
- Calcular espacios de trabajo entre juntas.

### Dejar simple en esta fase

La generacion puede ser deterministica y basica. No necesita optimizacion perfecta ni disponibilidad real de calendarios.

### Criterio de exito

Un Lead puede crear un proyecto desde un template y obtener un timeline editable con etapas y juntas sugeridas.

## Fase 3: Timeline Planning editable

Esta fase convierte el proyecto generado en una herramienta de planeacion real.

### Construir

- Vista visual del timeline del proyecto.
- Mostrar:
  - kickoff;
  - final delivery;
  - work periods;
  - internal reviews;
  - creative approvals;
  - accounts approvals;
  - client reviews;
  - responsables;
  - asistentes;
  - dias disponibles entre etapas.
- Editar fechas de etapas y juntas.
- Editar responsables.
- Editar asistentes.
- Validaciones suaves:
  - fecha fuera de rango;
  - etapa sin owner;
  - junta sin asistentes;
  - poco margen antes de la siguiente etapa.

### Incluir aqui

- Change Impact Preview basico.

Ejemplos:

- mover una junta deja pocos dias antes del approval;
- mover una etapa empuja etapas posteriores;
- una fecha queda despues del deadline.

### Criterio de exito

Un Lead puede revisar el timeline antes de agendar, modificarlo y entender el impacto basico de sus cambios.

## Fase 4: Tracking interno basico

Antes de integrar Calendar, el producto debe funcionar como fuente de verdad interna.

### Construir

- Internal View del proyecto.
- Timeline View grafica.
- Tracker View tipo hoja.
- Calendar View interno, sin depender de Google Calendar.
- Estado de cada etapa:
  - Planned.
  - In Progress.
  - Completed.
  - Delayed.
- Estado de proyecto:
  - On Track.
  - Delayed.
  - Conflict.
  - Completed.
- Calculo de etapa actual.
- Calculo de dias restantes.
- Next Action / Who's On Deck.

### Reglas clave

- Completed de proyecto solo puede marcarlo Accounts.
- Delayed se calcula automaticamente cuando una etapa o junta clave pasa su fecha sin completarse.
- Conflict se marca manualmente.
- Un proyecto puede estar Delayed y Conflict al mismo tiempo.

### Criterio de exito

Cualquier usuario interno puede abrir un proyecto y responder rapido:

- donde estamos;
- quien tiene la pelota;
- que sigue;
- si hay retraso o conflicto.

## Fase 5: Comentarios y Meeting Output basico

Esta fase agrega contexto operativo sin convertir la app en task management.

### Construir

- Comentarios en proyecto o etapa.
- Meeting Output por junta:
  - decision;
  - cambios pedidos;
  - responsable siguiente;
  - siguiente paso;
  - comentario opcional.
- Permisos:
  - participantes pueden agregar output;
  - Lead y Accounts pueden editar segun contexto;
  - otros roles pueden ver si pertenecen al proyecto.

### Criterio de exito

Despues de una junta, el equipo puede registrar que se decidio y quien sigue, sin crear subtareas granulares.

## Fase 6: Activity Log automatico

Debe entrar antes de Calendar e IA, porque ambas features necesitan trazabilidad confiable.

### Construir

- Registro automatico para:
  - proyecto creado;
  - timeline generado;
  - junta creada;
  - junta movida;
  - asistentes modificados;
  - etapa marcada como completed;
  - project status cambiado;
  - conflict agregado o removido;
  - proyecto marcado como Completed;
  - template usado;
  - Google Calendar event creado cuando exista integracion.
- Vista de activity log dentro del proyecto.

### Datos clave

- actor;
- accion;
- entidad;
- valor anterior;
- valor nuevo;
- fecha y hora.

### Criterio de exito

El equipo puede reconstruir que cambio, cuando y quien lo hizo.

## Fase 7: Google Calendar Scheduling

Calendar debe llegar cuando Timeline Planner ya tiene fuente de verdad propia.

### Construir

- Conexion OAuth con Google Calendar.
- Seleccion de calendarios disponibles por usuario.
- Buscar disponibilidad de asistentes requeridos.
- Proponer horarios por junta.
- Confirmar horarios.
- Crear eventos en Google Calendar.
- Guardar:
  - `googleCalendarEventId`;
  - link del evento;
  - fecha/hora confirmada;
  - asistentes enviados.

### Reglas

- Google Calendar agenda, no gobierna el proyecto.
- Cambios hechos en Google Calendar no modifican automaticamente Timeline Planner en MVP.
- Si luego se detectan cambios externos, deben entrar como sugerencia o warning, no como sync automatico.

### Criterio de exito

Un Lead puede tomar juntas ya planeadas, buscar disponibilidad real y crear eventos confirmados en Google Calendar.

## Fase 8: AI Project Reader read-only

La IA debe llegar despues de tener datos estructurados, estados, outputs y activity log.

### Construir

- AI Summary View.
- Endpoint read-only para consultar proyectos activos.
- Context builder que incluya:
  - proyectos activos;
  - estados;
  - etapas actuales;
  - fechas;
  - responsables;
  - comentarios relevantes;
  - meeting outputs;
  - conflicts;
  - delays;
  - activity log.
- Guardrails:
  - no editar;
  - no mover juntas;
  - no crear eventos;
  - no marcar completed;
  - no modificar templates.
- Excluir Completed de resumenes generales.
- Permitir buscar Completed solo si el usuario lo pide explicitamente.

### Preguntas MVP

- Proyectos delayed.
- Proyectos en conflict.
- Client reviews esta semana.
- Quien tiene la responsabilidad activa.
- Quien movio una junta.
- Que proyectos necesitan atencion.

### Criterio de exito

Leadership o managers pueden preguntar por el estado del portafolio activo y recibir respuestas confiables sin riesgo de mutaciones.

## Fase 9: Portfolio y filtros de management

Esto ya es mejora despues del MVP funcional, pero tiene alto valor para managers.

### Construir

- Dashboard de proyectos activos.
- Filtros por:
  - lead;
  - status;
  - tipo de template;
  - fecha de deadline;
  - delayed;
  - conflict;
  - client review proxima.
- Indicadores de salud:
  - proyectos on track;
  - proyectos delayed;
  - proyectos en conflict;
  - proximas juntas importantes.

### Criterio de exito

Managers pueden entender el estado general sin abrir proyecto por proyecto.

## Fase 10: Notificaciones

Agregar solo cuando tracking y calendario ya sean confiables.

### Construir

- Notificaciones por Slack o email.
- Recordatorios de:
  - siguiente junta;
  - etapa por vencer;
  - proyecto delayed;
  - conflict nuevo;
  - meeting output pendiente.

### Criterio de exito

La app empieza a empujar informacion accionable sin convertirse en ruido.

## Fase 11: Mejoras posteriores

Estas features deben esperar hasta validar uso real.

### V1.1

- Project health signals mas avanzados.
- Filtros por rol mas finos.
- Template analytics basicos.
- Portfolio dashboard mas completo.

### Later

- Client View.
- Sugerencias para mejorar templates.
- Advanced AI insights.
- Workload / capacity planning.
- Stronger approval workflows.
- Exportable reports.
- Sync bidireccional con Google Calendar, si el equipo lo necesita.

## Orden resumido

1. Fundacion tecnica, usuarios, roles, permisos y datos.
2. Process Templates.
3. Project Setup desde template.
4. Timeline Planning editable.
5. Tracking interno.
6. Meeting Output y comentarios.
7. Activity Log.
8. Google Calendar Scheduling.
9. AI Project Reader read-only.
10. Portfolio dashboard y filtros.
11. Notificaciones.
12. Mejoras V1.1 y Later.

## MVP recomendado

El MVP mas sano debe incluir hasta la Fase 8, pero se puede lanzar internamente en dos cortes.

### MVP Alpha

- Fundacion tecnica.
- Templates.
- Project Setup.
- Timeline Planning.
- Tracking interno.
- Meeting Output simple.
- Activity Log.

Este alpha valida si el proceso y tracking realmente ayudan, aun sin Calendar ni IA.

### MVP Beta

- Google Calendar Scheduling.
- AI Project Reader read-only.
- Ajustes de permisos y estados.
- Mejoras de UX segun uso del alpha.

Este beta valida coordinacion real y visibilidad ejecutiva.

## Riesgos principales

- Meter Google Calendar demasiado pronto puede ocultar problemas del modelo interno.
- Meter IA demasiado pronto puede producir respuestas pobres si los datos todavia no estan bien estructurados.
- Convertir Meeting Output en task management puede inflar el producto.
- No definir permisos desde el inicio puede obligar a reescribir flujos.
- No separar template de proyecto puede romper historiales y procesos activos.

## Decision recomendada

Construir primero un Alpha interno sin Google Calendar ni IA. Si el equipo puede crear templates, generar timelines, ajustar fechas y hacer tracking con claridad, entonces Calendar e IA tendran una base confiable.
