# PRD: Walo Timeline Planner

## 1. Resumen

Walo Timeline Planner es una app interna dentro de Walo Panel para planear, coordinar y seguir proyectos creativos usando los procesos reales de Walo.

La app convierte un process template, un equipo, un kickoff y un deadline en un timeline operativo con reviews, approvals, espacios de trabajo, responsables, estados, tracking y juntas agendadas en Google Calendar.

Google Calendar se usa solo para agendar juntas confirmadas. La fuente de verdad del proyecto vive dentro de Timeline Planner.

## 2. Problema

Los proyectos creativos en Walo tienen varias etapas: kickoff, internal reviews, creative approvals, accounts approvals, client reviews, espacios de trabajo y final delivery.

Hoy la coordinacion depende de trabajo manual:

- recordar el proceso correcto por tipo de proyecto;
- calcular fechas hacia atras desde el deadline;
- revisar disponibilidad de varias personas;
- saber quien debe asistir a cada junta;
- entender en que etapa esta el proyecto;
- saber quien tiene la responsabilidad activa;
- detectar si algo esta atrasado o en conflicto;
- reconstruir quien movio una fecha o marco algo como terminado.

Esto genera friccion para leads, designers, accounts y managers, especialmente cuando hay varios proyectos activos.

## 3. Objetivo

Crear una herramienta interna que permita:

- definir procesos creativos reutilizables;
- crear timelines desde templates;
- visualizar el avance de proyectos;
- coordinar juntas con Google Calendar;
- dar visibilidad clara por rol;
- consultar proyectos activos mediante IA read-only;
- guardar historial automatico de cambios.

## 4. Usuarios

### Lead

Persona que lidera el proyecto. Necesita crear el timeline, ajustar fechas, confirmar juntas, ver riesgos y saber quien tiene la pelota.

### Creative / Designer

Persona que ejecuta trabajo creativo. Necesita saber en que etapa esta el proyecto, cuantos dias tiene antes de la siguiente junta y que le toca hacer ahora.

### Accounts

Persona que valida expectativas del cliente, approvals y cierre del proyecto. Necesita ver el estado, comentarios relevantes, client reviews, approvals y marcar proyectos como Completed.

### Creative Director / Head

Persona que participa en reviews importantes y approvals. Necesita visibilidad de estado, riesgos y proximas decisiones.

### Admin / Ops

Persona que mantiene process templates, configuracion base y reglas internas.

### Manager / Leadership

Persona que necesita una vista general de proyectos activos, delays, conflicts, carga del equipo y estado del portafolio.

## 5. Principios de producto

- La app debe explicar el proceso, no solo mostrar meetings.
- Google Calendar agenda juntas, pero no gobierna el proyecto.
- La fuente de verdad vive en Timeline Planner.
- La IA debe ser confiable porque no modifica nada.
- El tracking debe responder rapido: donde estamos, quien tiene la pelota y que sigue.
- Los templates deben ser manuales al inicio y mejorar con datos reales despues.
- Evitar task management granular en MVP.
- Client View queda para una fase posterior.

## 6. Alcance MVP

### Incluido

- Process Templates manuales.
- Crear y editar templates desde una pantalla dedicada.
- Crear proyectos desde un template.
- Seleccionar equipo del proyecto desde Walo Panel.
- Definir kickoff y deadline/final delivery.
- Generar timeline base con reviews, approvals y work periods.
- Ajustar timeline antes de agendar.
- Buscar disponibilidad en Google Calendar para juntas confirmadas.
- Enviar juntas confirmadas a Google Calendar.
- Internal tracking views.
- Estados: On Track, Delayed, Conflict, Completed.
- Delayed automatico cuando una etapa o junta clave pasa su fecha sin completarse.
- Conflict manual.
- Completed solo por Accounts.
- Activity Log automatico.
- AI Project Reader read-only.
- Next Action / Who's On Deck.
- Meeting Output basico.
- Change Impact Preview basico.

### Fuera del MVP

- Client View.
- IA que edite proyectos.
- Aprendizaje automatico real de templates.
- Task management granular.
- Motivos obligatorios para cambios.
- Roles completamente configurables por cliente externo.
- Chat interno.
- Kanban completo.
- Files/document management.
- Time tracking.
- Facturacion.

## 7. Modulos

### 7.1 Process Templates

Pantalla para crear y editar procesos manuales de Walo por tipo de servicio.

Ejemplos:

- Print.
- Print Letter.
- Branding.
- Campaign.
- Pitch Deck.

Cada template debe definir:

- nombre del proceso;
- descripcion opcional;
- etapas;
- tipo de etapa;
- orden;
- duracion sugerida entre etapas;
- cantidad sugerida de reviews;
- roles sugeridos por etapa o junta;
- duracion sugerida de cada junta;
- si la etapa requiere completion manual.

Tipos de etapa iniciales:

- Work Period.
- Internal Review.
- Creative Approval.
- Accounts Approval.
- Client Review.
- Final Delivery.

Regla: los cambios hechos dentro de un proyecto no modifican el template original automaticamente.

### 7.2 Project Setup

Flujo para crear un proyecto nuevo.

Campos:

- nombre del proyecto;
- process template;
- project lead;
- integrantes del proyecto;
- kickoff;
- deadline/final delivery;
- ajustes de cantidad de reviews o approvals;
- notas iniciales opcionales.

Resultado:

- la app genera un timeline base editable;
- la app sugiere asistentes por etapa usando roles del equipo;
- la app muestra espacios de trabajo entre juntas.

### 7.3 Timeline Planning

Vista visual para planear antes de agendar.

Debe mostrar:

- kickoff;
- deadline/final delivery;
- internal reviews;
- creative approvals;
- accounts approvals;
- client reviews;
- espacios de trabajo;
- responsables sugeridos;
- asistentes sugeridos;
- dias disponibles entre etapas;
- warning si un cambio deja muy poco margen.

El usuario puede ajustar fechas y asistentes antes de confirmar.

### 7.4 Google Calendar Scheduling

Google Calendar se usa para disponibilidad y envio de juntas.

Flujo:

1. El usuario revisa el timeline.
2. Solicita busqueda de disponibilidad.
3. La app revisa calendars de asistentes requeridos por junta.
4. La app propone horarios disponibles.
5. El usuario selecciona horarios.
6. El usuario confirma.
7. La app crea eventos en Google Calendar.

Reglas:

- Google Calendar no determina el estado del proyecto.
- Cambios en Google Calendar no deben modificar automaticamente la fuente de verdad sin confirmacion.
- La app debe guardar el link/id del evento creado cuando aplique.

### 7.5 Project Tracking

Vistas internas para proyectos vivos.

#### Internal View

Vista completa del proyecto para el equipo interno.

Incluye:

- estado del proyecto;
- etapa actual;
- siguiente junta;
- dias restantes;
- responsable activo;
- timeline completo;
- comentarios;
- activity log;
- conflicts;
- delays.

#### Timeline View

Vista grafica con barras.

Debe mostrar:

- etapas pasadas;
- etapa actual;
- etapas futuras;
- espacios de trabajo;
- fechas clave;
- posicion de hoy;
- status visual.

#### Tracker View

Vista tipo hoja/status.

Columnas sugeridas:

- etapa/junta;
- tipo;
- status;
- fecha planeada;
- fecha real;
- responsables;
- asistentes;
- dias asignados;
- dias restantes o retraso;
- meeting output;
- comentarios.

#### Calendar View

Calendario interno del proyecto separado de Google Calendar.

Muestra:

- juntas;
- work periods;
- deadlines;
- approvals;
- estado de cada etapa.

#### AI Summary View

Interfaz para preguntar sobre proyectos activos e historial.

### 7.6 Next Action / Who's On Deck

Cada proyecto debe mostrar claramente:

- que esta pasando ahora;
- quien tiene la responsabilidad activa;
- cuantos dias quedan;
- que viene despues.

Ejemplo:

> Ahora le toca a Ana preparar diseno para Internal Review 2. Faltan 3 dias.

Esta feature no debe convertirse en task management granular.

### 7.7 Meeting Output

Despues de cada junta, la app debe permitir guardar un output simple:

- decision;
- cambios pedidos;
- responsable siguiente;
- siguiente paso;
- comentario opcional.

Esto ayuda a entender que paso en cada review sin crear subtareas complejas.

### 7.8 Change Impact Preview

Cuando un usuario mueve una junta o fecha importante, la app debe mostrar el impacto basico antes de confirmar.

Ejemplos:

- "Mover Internal Review 2 al viernes deja 1 dia antes de Accounts Approval."
- "Este cambio mueve 2 etapas posteriores."
- "Este cambio podria causar Delayed si no se ajusta el deadline."

En MVP esta vista puede ser informativa, no bloqueante.

### 7.9 Activity Log

Registro automatico de cambios relevantes.

Debe guardar:

- usuario;
- accion;
- fecha y hora;
- proyecto;
- etapa o junta relacionada;
- valor anterior;
- valor nuevo.

Eventos a registrar:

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
- Google Calendar event creado.

No se pedira motivo obligatorio en MVP.

### 7.10 AI Project Reader

IA de solo lectura.

Puede leer:

- proyectos activos;
- estados;
- etapas;
- fechas;
- responsables;
- comentarios;
- meeting outputs;
- activity log;
- conflicts;
- delays.

Puede responder:

- "Hazme un resumen de todos los proyectos activos."
- "Que proyectos estan delayed?"
- "Que proyectos tienen client review esta semana?"
- "Quien movio esta junta?"
- "Que proyectos estan en conflict?"
- "Quien tiene la responsabilidad activa en este proyecto?"
- "Que proyectos necesitan atencion esta semana?"

No puede:

- editar proyectos;
- mover juntas;
- cambiar estados;
- crear eventos;
- marcar proyectos como completed;
- modificar templates.

Regla: la IA solo incluye proyectos activos en resumenes generales. Proyectos Completed quedan fuera, salvo que el usuario los busque explicitamente.

## 8. Estados

### On Track

El proyecto avanza dentro del timeline.

### Delayed

Se marca automaticamente cuando una etapa o junta clave pasa su fecha y no esta completada.

### Conflict

Se marca manualmente cuando hay un bloqueo activo.

### Completed

Lo marca Accounts cuando el proyecto queda cerrado con cliente.

Reglas:

- Un proyecto sigue activo hasta que Accounts lo marca como Completed.
- Un proyecto puede estar Delayed y Conflict al mismo tiempo si aplica.
- Completed saca el proyecto de los resumenes activos de IA.

## 9. Permisos MVP

### Lead

Puede:

- crear proyecto;
- ajustar timeline;
- cambiar responsables;
- confirmar juntas;
- mover etapas;
- marcar etapas internas como completadas;
- agregar comments;
- ver activity log.

### Creative / Designer

Puede:

- ver proyectos donde participa;
- comentar;
- actualizar avances de etapas donde participa;
- ver next action;
- agregar meeting outputs si participo.

### Accounts

Puede:

- ver informacion relevante;
- comentar;
- marcar approvals;
- gestionar status relacionado con cliente;
- marcar proyecto como Completed;
- ver activity log.

### Creative Director / Head

Puede:

- ver estados;
- comentar;
- participar en approvals;
- revisar risks/conflicts.

### Admin / Ops

Puede:

- crear y editar process templates;
- configurar reglas base;
- administrar permisos si Walo Panel lo permite.

## 10. Flujos principales

### Crear process template

1. Admin/Ops entra a Process Templates.
2. Crea un nuevo template.
3. Agrega etapas y tipos.
4. Define duraciones sugeridas.
5. Define roles sugeridos.
6. Guarda el template.

### Crear proyecto

1. Lead crea nuevo proyecto.
2. Selecciona process template.
3. Agrega equipo.
4. Define kickoff y deadline.
5. Ajusta reviews/approvals si hace falta.
6. La app genera timeline base.

### Planear y agendar juntas

1. Lead revisa timeline visual.
2. Ajusta fechas o asistentes.
3. Solicita disponibilidad.
4. La app consulta Google Calendar.
5. La app propone horarios.
6. Lead confirma.
7. La app crea eventos en Google Calendar.

### Seguir proyecto

1. Usuario entra al proyecto.
2. Ve etapa actual, next action, dias restantes y status.
3. Revisa Timeline View, Tracker View o Calendar View.
4. Agrega comentarios o meeting outputs segun permisos.
5. La app actualiza Delayed automaticamente si aplica.

### Consultar IA

1. Usuario entra a AI Summary View.
2. Pregunta por proyectos activos o un proyecto especifico.
3. IA responde usando datos estructurados y activity log.
4. IA no realiza cambios.

### Cerrar proyecto

1. Accounts valida que el proyecto esta cerrado con cliente.
2. Accounts marca el proyecto como Completed.
3. La app registra el cambio en Activity Log.
4. El proyecto sale de los resumenes activos.

## 11. Datos principales

### ProcessTemplate

- id
- name
- description
- stages
- createdBy
- updatedBy
- createdAt
- updatedAt

### TemplateStage

- id
- templateId
- name
- type
- order
- suggestedDurationDays
- suggestedMeetingDurationMinutes
- suggestedRoles
- requiresCompletion

### Project

- id
- name
- templateId
- leadId
- status
- kickoffDate
- deadlineDate
- completedAt
- completedBy
- createdAt
- updatedAt

### ProjectMember

- id
- projectId
- userId
- role

### ProjectStage

- id
- projectId
- templateStageId
- name
- type
- order
- plannedStart
- plannedEnd
- actualStart
- actualEnd
- status
- ownerIds
- attendeeIds

### Meeting

- id
- projectId
- stageId
- title
- plannedDateTime
- actualDateTime
- durationMinutes
- attendeeIds
- googleCalendarEventId
- status

### MeetingOutput

- id
- meetingId
- decision
- requestedChanges
- nextOwnerId
- nextStep
- comments
- createdBy
- createdAt

### ActivityLog

- id
- projectId
- actorId
- action
- entityType
- entityId
- previousValue
- newValue
- createdAt

## 12. Success Metrics

MVP success can be measured by:

- number of active projects created in Timeline Planner;
- percent of projects created from templates;
- percent of meetings scheduled through Google Calendar integration;
- reduction in manual calendar coordination;
- number of projects with updated tracking data;
- number of AI summary queries;
- number of projects marked Completed by Accounts;
- accuracy/usefulness feedback from internal users.

## 13. Fases

### MVP

- Process Templates.
- Project Setup.
- Timeline Planning.
- Google Calendar scheduling.
- Internal tracking views.
- States and permissions.
- Activity Log.
- AI Project Reader read-only.
- Next Action.
- Meeting Output basic.
- Change Impact Preview basic.

### V1.1

- Notifications via Slack or email.
- Better project health signals.
- More advanced filters by role.
- Template analytics basics.
- Portfolio dashboard for managers.

### Later

- Client View.
- Template improvement suggestions.
- Advanced AI insights.
- Workload/capacity planning.
- Stronger approval workflows.
- Exportable reports.

## 14. Open Questions

- What exact role names from Walo Panel should map to Lead, Creative, Accounts, Creative Director and Admin/Ops?
- Should Google Calendar changes sync back as suggestions or be ignored unless changed inside Timeline Planner?
- Which users can mark individual stages as completed?
- Should Conflict be project-level only or also stage-level?
- What is the minimum meeting output required after each review?
- Should Client Review stages be visible internally only in MVP, or prepared for future Client View?

