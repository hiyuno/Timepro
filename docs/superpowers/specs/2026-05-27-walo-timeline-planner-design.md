# Walo Timeline Planner Design

## Objetivo

Crear una app interna dentro de Walo Panel para planear y seguir proyectos creativos usando los procesos reales de Walo. La app debe convertir un proceso, un equipo, un kickoff y un deadline en un timeline claro con reviews, approvals, espacios de trabajo, estados y responsables.

Google Calendar se usara solo para agendar juntas confirmadas. La fuente de verdad del proyecto sera Timeline Planner.

## Problema

Los proyectos creativos requieren coordinar kickoff, internal reviews, creative approval, accounts approval, client reviews y espacios de trabajo entre cada junta. Hoy esa planeacion depende mucho de coordinacion manual, memoria del proceso y revision de calendarios.

El equipo necesita saber rapidamente:

- en que etapa esta cada proyecto;
- quien tiene la responsabilidad activa;
- cuantos dias quedan para la siguiente junta o deadline;
- que esta atrasado;
- que esta en conflict;
- quien hizo cambios relevantes en el proyecto.

## Alcance MVP

El MVP incluye:

- pantalla para crear y editar process templates manuales;
- flujo para crear proyectos desde un template;
- seleccion de equipo del proyecto desde usuarios/roles de Walo Panel;
- timeline visual para planear kickoff, deadline, reviews, approvals y espacios de trabajo;
- busqueda de disponibilidad en Google Calendar para juntas confirmadas;
- envio de juntas confirmadas a Google Calendar;
- vistas de tracking internas;
- estados simples del proyecto;
- permisos por rol;
- activity log automatico;
- asistente de IA read-only para consultar proyectos activos e historial.

Queda fuera del MVP:

- Client View;
- IA que edite proyectos;
- aprendizaje automatico real de templates;
- task management granular;
- motivos obligatorios para cambios;
- roles completamente configurables por cliente externo.

## Modulos

### Process Templates

Pantalla para crear y editar procesos manuales de Walo por tipo de servicio, por ejemplo Print, Print Letter, Branding, Campaign o Pitch Deck.

Cada template define:

- nombre del proceso;
- etapas;
- tipo de etapa: work period, internal review, creative approval, accounts approval, client review, final delivery;
- orden;
- duracion sugerida entre etapas;
- cantidad sugerida de reviews;
- roles sugeridos por etapa o junta;
- duracion sugerida de cada junta.

Al crear un proyecto, el usuario selecciona un template y la app genera un timeline base. Los cambios hechos dentro de un proyecto no modifican el template original, salvo que el usuario decida actualizar el template desde la pantalla de procesos.

### Project Setup

Flujo para crear un proyecto nuevo.

Campos principales:

- nombre del proyecto;
- process template;
- project lead;
- integrantes del proyecto;
- kickoff;
- deadline o final delivery;
- ajustes de cantidad de reviews/approvals si el proyecto lo necesita.

Despues del setup, la app genera un primer timeline editable.

### Timeline Planning

Vista visual para planear el proyecto antes de agendar juntas.

Debe mostrar:

- kickoff;
- deadline/final delivery;
- internal reviews;
- creative approvals;
- accounts approvals;
- client reviews;
- espacios de trabajo entre juntas;
- responsables sugeridos;
- asistentes sugeridos por roles.

El usuario puede revisar y ajustar el timeline. Despues puede pedir que la app busque disponibilidad real en Google Calendar para las juntas confirmadas. La app propone horarios disponibles, el usuario aprueba y entonces se crean los eventos en Google Calendar.

### Project Tracking

Vistas para seguir proyectos vivos y saber donde estamos.

Vistas MVP:

- Internal View: vista completa para equipo interno.
- Timeline View: grafica con barras, etapa actual, proximos hitos y espacios de trabajo.
- Tracker View: vista tipo hoja/status con filas por etapa o junta.
- Calendar View: calendario interno del proyecto, separado de Google Calendar.
- AI Summary View: interfaz para preguntar y resumir proyectos activos.

Client View queda para una fase posterior.

### AI Project Reader

Asistente de IA de solo lectura. Puede leer proyectos activos, estados, responsables, fechas, comentarios e historial.

Puede responder preguntas como:

- "Hazme un resumen de todos los proyectos activos."
- "Que proyectos estan delayed?"
- "Que proyectos tienen client review esta semana?"
- "Quien movio esta junta?"
- "Que proyectos estan en conflict?"
- "Quien tiene la responsabilidad activa en este proyecto?"

La IA no puede editar fechas, estados, comentarios, juntas, roles ni proyectos.

### Activity Log

Registro automatico de cambios relevantes.

Debe guardar:

- quien hizo el cambio;
- que cambio;
- fecha y hora;
- valor anterior y valor nuevo cuando aplique;
- proyecto relacionado;
- etapa o junta relacionada cuando aplique.

No se pedira motivo obligatorio en el MVP.

## Estados

Estados principales:

- On Track: el proyecto avanza dentro del timeline.
- Delayed: se marca automaticamente cuando una etapa o junta clave pasa su fecha y no esta completada.
- Conflict: se marca manualmente cuando hay un bloqueo activo.
- Completed: lo marca alguien de Accounts cuando el proyecto ya esta cerrado con cliente.

Un proyecto sigue siendo activo hasta que Accounts lo marca como Completed. La IA solo incluye proyectos activos en los resumenes generales.

## Permisos MVP

- Lead: crea timeline, ajusta fechas, cambia responsables, confirma juntas y mueve etapas.
- Creative / Designer: ve el proyecto, comenta y actualiza avances de etapas donde participa.
- Accounts: ve y comenta informacion relevante, marca approvals, gestiona estado client-facing interno y puede marcar el proyecto como Completed.
- Creative Director / Head: ve estados, comenta, participa en approvals y revisa riesgos.
- Admin / Ops: edita process templates y configuracion base.

Los permisos exactos pueden ajustarse segun los roles reales disponibles en Walo Panel.

## Principios de producto

- La app debe explicar el proceso, no solo mostrar meetings.
- Google Calendar agenda juntas, pero no gobierna el proyecto.
- La IA debe ser confiable porque no modifica nada.
- El tracking debe responder "donde estamos", "quien tiene la pelota" y "que sigue".
- Los templates deben ser simples de editar al inicio y mejorar con datos reales despues.
- Evitar task management granular en MVP.

## Verificacion

La spec debe revisarse antes de pasar a implementacion. En particular:

- confirmar que Client View queda fuera del MVP;
- confirmar que Process Templates manuales entran desde el inicio;
- confirmar que Google Calendar solo agenda juntas;
- confirmar que la IA es read-only;
- confirmar que Completed solo lo marca Accounts;
- confirmar que Delayed se calcula automaticamente.
