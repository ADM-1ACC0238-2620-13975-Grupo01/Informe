<a id="toc-4-2-3-sprint-3"></a>

## 4.2.3. Sprint 3

<!-- Documentation marker: Sprint 3 section. -->

El Sprint 3 corresponde al TB2 y completa el producto según el Product Backlog: el consentimiento del ganadero sobre el acceso veterinario, las notificaciones locales de las actividades, la sincronización con claves de idempotencia y detección de conflictos, la accesibilidad y la automatización de las pruebas de los flujos críticos. Su alcance se desarrolló en las ramas feature/TS-007-idempotent-sync del backend (<https://github.com/ADM-1ACC0238-2620-13975-Grupo01/anitec-backend>) y feature/TS-007-US-020-android-sync-and-consent de la aplicación Android (<https://github.com/ADM-1ACC0238-2620-13975-Grupo01/anitec-android>), integradas en main el 2026-11-27, y feature/TS-006-flutter-foundation de la aplicación Flutter (<https://github.com/ADM-1ACC0238-2620-13975-Grupo01/anitec-flutter>), integrada en main el 2026-11-29. Esta sección documenta lo construido y verificado hasta el 2026-11-23 en el backend y en Android y hasta el 2026-11-29 en Flutter, y señala de forma explícita lo que sigue pendiente: la corrección de registros sanitarios con trazabilidad (US-018). Las dos aplicaciones se distribuyeron en Firebase App Distribution el 2026-11-29 y el servicio publicado en Render ya se redesplegó con el backend del sprint.

<a id="toc-4-2-3-1-sprint-planning-3"></a>

### 4.2.3.1. Sprint Planning 3

La planificación del Sprint 3 mantiene las 17 historias y los 82 Story Points que el Product Backlog de la sección 2.4.3 asignó a este sprint tras los ajustes de los Sprints 1 y 2. Recoge además las cuatro historias que el Sprint 2 dejó parciales (US-017, US-026, US-029 y US-031), cuya parte pendiente se retoma dentro de las historias del Sprint 3: el consentimiento (US-020, US-021 y US-022), las notificaciones y la actividad (TS-009, US-027 y US-028) y la sincronización idempotente (TS-007 y US-032).

<table>
  <tr><th>Sprint #</th><td>Sprint 3</td></tr>
  <tr><th colspan="2">Sprint Planning Background</th></tr>
  <tr><th>Date</th><td>2026-11-17</td></tr>
  <tr><th>Time</th><td>04:00 PM</td></tr>
  <tr><th>Location</th><td>Discord (reunión virtual)</td></tr>
  <tr><th>Prepared By</th><td>Melgarejo Quiroz, Josep Eliu</td></tr>
  <tr><th>Attendees</th><td>Beingolea Montalvo, Sebastian Martin / Melgarejo Quiroz, Josep Eliu / Ortega Muñoz, Saul / Sanchez Silva, Luciana Celeste / Villanueva Rodriguez, Giuseppe</td></tr>
  <tr><th>Sprint 2 Review Summary</th><td>El Sprint 2 entregó el backend completo con 150 pruebas automatizadas, la aplicación Android con las funciones del ganadero y del veterinario, una primera versión de la aplicación Flutter y la distribución de las dos aplicaciones en Firebase App Distribution. Las 31 tareas quedaron en Done; de las 24 historias comprometidas, 20 se completaron y 4 quedaron parciales (US-017, US-026, US-029 y US-031), por lo que se completaron 91 de los 114 Story Points comprometidos. El consentimiento veterinario, las notificaciones, la persistencia local en Flutter y la sincronización idempotente pasaron a este sprint.</td></tr>
  <tr><th>Sprint 2 Retrospective Summary</th><td>Como aciertos, el equipo valoró cerrar las historias parciales del sprint anterior, haber probado en las condiciones reales de uso (como las conexiones simultáneas de la base de datos publicada) y haber verificado en un dispositivo físico lo que el emulador no permite probar. Como oportunidad de mejora, identificó que reintentar operaciones sin claves de idempotencia puede duplicar registros, lo que se aborda en este sprint, y que la accesibilidad y las pruebas de los flujos críticos debían automatizarse y no depender solo de la revisión manual.</td></tr>
  <tr><th colspan="2">Sprint Goal &amp; User Stories</th></tr>
  <tr><th>Sprint 3 Goal</th><td><b>Nuestro foco</b> es que el ganadero controle quién accede a sus datos, que la aplicación avise de las actividades pendientes y que el trabajo hecho sin conexión se sincronice sin duplicarse ni pisar cambios ajenos. <b>Creemos que</b> darle al ganadero la decisión sobre el acceso veterinario, recordarle sus actividades y garantizar que cada cambio llegue una sola vez al servidor, con una interfaz que cumpla criterios de accesibilidad y flujos críticos probados de forma automática, hace confiable el producto en el campo. <b>Lo confirmaremos cuando</b> un ganadero acepte, rechace y revoque solicitudes de veterinarios, reciba la notificación de una actividad pendiente, un cambio hecho sin conexión se envíe una sola vez al recuperar la conexión, una edición sobre un registro modificado en otro lugar muestre el conflicto y las pruebas automáticas de esos flujos pasen.</td></tr>
  <tr><th>Sprint 3 Velocity</th><td>82 Story Points, igual a la suma de las historias comprometidas. Como referencia, el Sprint 1 comprometió 105 Story Points y completó 95, y el Sprint 2 comprometió 114 y completó 91.</td></tr>
  <tr><th>Sum of Story Points</th><td>82</td></tr>
</table>

La tabla siguiente lista las 17 historias comprometidas, sus Story Points y su estado a la fecha de redacción (2026-11-23 para el backend y Android, 2026-11-29 para Flutter). «Completa» indica que se cumplen los criterios de aceptación en la aplicación Android y en el backend (y en Flutter, en las historias que lo mencionan); «Parcial» indica lo que falta, y «Pendiente» que aún no se ha iniciado. La aplicación Flutter se actualizó hasta el 2026-11-29 (versión 1.1.0) y se refleja en las historias TS-006, TS-009, TS-012, US-042 y TS-014.

| ID | Título | Story Points | Estado a la fecha |
|---|---|---:|---|
| US-020 | Recibir una solicitud de seguimiento veterinario | 3 | Completa: el veterinario solicita acceso (queda `Pending`) y el ganadero ve la solicitud, con una insignia en el menú. |
| US-021 | Aceptar o rechazar acceso veterinario | 3 | Completa: el ganadero acepta o rechaza; solo un vínculo aceptado da acceso a sus datos. |
| US-022 | Revocar el acceso de un veterinario | 3 | Completa: la revocación pide confirmación y el veterinario deja de ver al ganadero. |
| TS-009 | Implementar notificaciones móviles | 5 | Completa en Android: notificaciones locales programadas con WorkManager y permiso POST_NOTIFICATIONS. No se usa un servicio de notificaciones remotas. En Flutter se programa una alarma local por actividad abierta con flutter_local_notifications, con el mismo aviso a las 08:00 y el mismo permiso. |
| US-027 | Recibir una notificación de actividad | 5 | Completa en Android con una limitación: el aviso llega a las 08:00 hora del dispositivo del día de la actividad, sin hora configurable. |
| US-019 | Programar un control sanitario posterior | 3 | Completa con una limitación: la fecha del próximo control crea una actividad programada, pero esa actividad no queda enlazada al registro sanitario (al editar la fecha se crea otra). |
| US-028 | Atender o reprogramar una actividad | 3 | Completa: atender, reprogramar (sin días pasados) y cancelar con confirmación. |
| TS-006 | Implementar persistencia local en Flutter | 5 | Completa: base SQLite con drift y nueve tablas equivalentes a las de Room, repositorios que leen siempre de la caché, cola de operaciones con clave de idempotencia, versiones y conflicto 412, y envío de la cola en primer plano y, con la aplicación cerrada, con WorkManager. |
| TS-007 | Implementar sincronización idempotente | 8 | Completa en el backend y en Android: cada operación en cola conserva una sola clave en todos sus reintentos. |
| US-032 | Resolver errores o conflictos de sincronización | 8 | Completa con una limitación: los conflictos de edición se detectan y se resuelven con tres opciones; en Android el envío de If-Match se hizo en las ediciones, pero no en las eliminaciones ni en el cambio de estado de un animal. |
| US-018 | Corregir un registro sanitario con trazabilidad | 5 | Pendiente. |
| TS-012 | Aplicar internacionalización y accesibilidad móvil | 5 | Completa con una limitación: textos en inglés y español ya existentes; contraste WCAG AA corregido y verificado con una prueba en Android. En Flutter, 45 comprobaciones automáticas (tamaño táctil de 48 dp, nombres accesibles, contraste y texto al 200 %) en las pestañas de los dos roles y en los formularios principales. Algunas pantallas de Android no se auditaron. |
| US-042 | Utilizar la aplicación con necesidades de accesibilidad | 5 | Completa con una limitación: nombres accesibles, tamaño táctil y texto al 200 % revisados en las pantallas principales de Android y de Flutter (en Flutter también en el emulador con la letra del sistema al 200 %); no se recorrió TalkBack con gestos en cada pantalla. |
| US-046 | Proteger las credenciales y los datos sensibles | 5 | Completa: el servidor guarda las contraseñas con BCrypt y emite un token JWT; en Android la sesión se guarda cifrada y la copia de seguridad del sistema está desactivada; en Flutter el token se guarda en flutter_secure_storage y la base local se borra al cerrar sesión o ante un 401; el servicio publicado se usa por HTTPS. |
| US-047 | Obtener respuestas oportunas en operaciones frecuentes | 3 | Completa con una limitación: las consultas se resuelven desde la base local (Room en Android y drift en Flutter) sin esperar a la red, y las altas se confirman al instante y se envían después; el tiempo de respuesta no se midió de forma sistemática. |
| US-048 | Recuperar una operación ante fallos temporales | 5 | Completa: cada operación en cola conserva una sola Idempotency-Key en todos sus reintentos, se reintenta ante fallos de red o del servidor y se envía al recuperar la conexión y, con la aplicación cerrada, con WorkManager; solo queda como fallida la que el servidor rechaza. |
| TS-014 | Automatizar pruebas de los flujos móviles críticos | 8 | Completa con una limitación: pruebas unitarias, de integración y de interfaz en Android y del backend; en Flutter, de 88 a 692 pruebas automáticas (cola, conflictos, envío en segundo plano, repositorios, pantallas y accesibilidad), sin pruebas de integración en dispositivo. |

Con ese criterio, 16 de las 17 historias (77 Story Points) están completas, algunas con una limitación señalada en la tabla, y 1 (5 Story Points) sigue pendiente: US-018, que no se implementó porque el servicio no tiene un campo para corregir un registro sanitario conservando su historial. Se traslada al Product Backlog.

<a id="toc-4-2-3-2-aspect-leaders-and-collaborators"></a>

### 4.2.3.2. Aspect Leaders and Collaborators

La matriz LACX indica un líder (L) y los colaboradores (C) de cada aspecto del Sprint 3. Se deriva de las tareas asignadas en el Sprint Backlog (sección 4.2.3.3) y de las contribuciones al Informe. El líder (L) de un aspecto es quien tiene asignadas más horas en él y los colaboradores (C), quienes tienen asignada alguna tarea; el guion indica que no participa. Los aspectos y el trabajo realizado en cada uno son los siguientes.

| Aspecto | Trabajo del Sprint 3 |
|---|---|
| UX/UI | Pantallas de solicitudes del ganadero, diálogo de conflicto, tarjeta de acciones de la actividad y aviso de notificaciones. |
| Android | Consentimiento, conflictos, recordatorios, acciones de actividad, próximo control, accesibilidad y pruebas. |
| Flutter | Base local con drift, cola y sincronización (también en segundo plano), navegación por rol, los módulos de ganadería, sanidad, actividades con recordatorios, veterinario y consentimiento, finanzas, analíticas, dispositivos, suscripciones con Stripe y escáner, accesibilidad y pruebas (versión 1.1.0). |
| Backend | Consentimiento veterinario, idempotencia, versiones y conflictos, y sus pruebas. |
| Landing Page | Sin cambios en este sprint. |
| Testing | Pruebas del backend, pruebas de integración y de interfaz de Android. |
| Documentation & Deployment | Contrato de sincronización y consentimiento, revisión de accesibilidad, guía de pruebas y esta sección del informe. |

| Team Member | GitHub Username | UX/UI | Android | Flutter | Backend | Landing Page | Testing | Documentation & Deployment |
|---|---|---|---|---|---|---|---|---|
| Beingolea Montalvo, Sebastian Martin | smbmontalvo | — | — | C | L | — | C | C |
| Melgarejo Quiroz, Josep Eliu | Melga1502 | — | L | C | — | — | C | C |
| Ortega Muñoz, Saul | Ss1lent10 | — | C | L | — | — | — | — |
| Sanchez Silva, Luciana Celeste | luccsss | L | C | C | — | — | — | — |
| Villanueva Rodriguez, Giuseppe | Giuseppe152004 | — | C | C | — | — | L | L |

<a id="toc-4-2-3-3-sprint-backlog-3"></a>

### 4.2.3.3. Sprint Backlog 3

El Sprint Backlog descompone las historias en tareas comprobables. El Sprint 3 se gestiona en el mismo tablero de Trello de los tres sprints, donde las 17 historias están en la lista «Sprint 3 done», como muestra la Figura 4.2.3.3.1. Las tareas de la tabla se numeran a continuación de las del Sprint 2 (T-031 a T-061) y cada una corresponde a uno o más commits de las secciones 4.2.3.4 y 4.2.3.5. Las horas son estimaciones de planificación del equipo y las tareas se reparten por igual entre los cinco integrantes: 42 horas estimadas para cada uno.

- **Sprint Goal:** que el ganadero controle el acceso a sus datos, reciba avisos de sus actividades y sincronice sin duplicados ni pérdidas (ver 4.2.3.1).
- **Board URL:** [URL pública del tablero único de los tres sprints.](https://trello.com/invite/b/6af2a28dd987f87005f6ced9/ATTI7e2d0017436a4884462efe36555772a2621DEA6B/anitec-appmoviles)

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-3-01-trello-sprint3-done.png" alt="Tablero de Trello con las listas Sprint 1, Sprint 2 y Sprint 3 vacías y las listas Sprint 1 done (30 tarjetas), Sprint 2 done (31 tarjetas) y Sprint 3 done (17 tarjetas)" width="800">
  <p><i>Figura 4.2.3.3.1. Tablero único de Trello con las 17 historias del Sprint 3 en la lista «Sprint 3 done». Fuente: elaboración propia.</i></p>
</div>

| Story ID | Story Title | Task ID | Task Title | Description | Hours | Assigned To | Status |
|---|---|---|---|---|---:|---|---|
| US-020, US-021, US-022 | Solicitud, aceptación y revocación del acceso veterinario | T-062 | Consentimiento veterinario en el backend | Estados `Pending`, `Accepted`, `Rejected` y `Revoked`, controlador del ganadero (listar, aceptar, rechazar y revocar), solicitud del veterinario, limpieza de rebaños al revocar, migración `AddVeterinarianLinkClosedAt` y totales del ganadero solo para un vínculo aceptado. | 8 | Beingolea Montalvo, Sebastian Martin | Done |
| TS-007 | Implementar sincronización idempotente | T-063 | Solicitudes idempotentes en el backend | Encabezado `Idempotency-Key` en cualquier `POST` autenticado, respuesta repetida con `Idempotent-Replayed`, `422`, `409` y `400` según el caso, conservación de 24 horas y migración `AddIdempotencyRecords`. | 8 | Beingolea Montalvo, Sebastian Martin | Done |
| US-032, TS-007 | Resolver conflictos de sincronización | T-064 | Versiones y conflictos en el backend | Campo `version` en animales, eventos sanitarios, actividades y registros financieros, `ETag`, `If-Match` con `412` y la copia actual, token de concurrencia y migración `AddRecordVersions`. | 10 | Beingolea Montalvo, Sebastian Martin | Done |
| TS-007 | Implementar sincronización idempotente | T-065 | Claves de idempotencia en Android | Una clave por operación creada antes del primer intento en línea y conservada en la cola, con migración de Room a la versión 8 que conserva las operaciones pendientes. | 6 | Melgarejo Quiroz, Josep Eliu | Done |
| US-020, US-021, US-022 | Solicitud, aceptación y revocación del acceso veterinario | T-066 | Consentimiento en Android | Pantalla «Veterinarios» del ganadero con insignia, aceptar, rechazar y revocar con confirmación; el veterinario solicita acceso y solo un ganadero aceptado cuenta como cliente. | 8 | Melgarejo Quiroz, Josep Eliu | Done |
| US-032 | Resolver errores o conflictos de sincronización | T-067 | Resolución de conflictos en Android | Versión guardada por registro, `If-Match` en las ediciones, diálogo con lo que difiere y tres salidas (conservar la mía, usar la actual, volver al formulario) y migración de Room a la versión 9. | 10 | Melgarejo Quiroz, Josep Eliu | Done |
| TS-009, US-027 | Notificaciones de actividades | T-068 | Recordatorios locales | Planificador y coordinador que mantienen WorkManager igual al plan de recordatorios, aviso a las 08:00 del día de la actividad, permiso `POST_NOTIFICATIONS` y aviso cuando el sistema bloquea las notificaciones. | 8 | Ortega Muñoz, Saul | Done |
| US-028, US-026 | Atender o reprogramar una actividad | T-069 | Atender, reprogramar y cancelar | Acciones rápidas en la tarjeta, calendario que rechaza días pasados, estado «Cancelada» y corrección de la lista para mostrar arriba una actividad nueva. | 6 | Sanchez Silva, Luciana Celeste | Done |
| US-019 | Programar un control sanitario posterior | T-070 | Próximo control como actividad | La fecha del próximo control de un registro sanitario crea una visita programada para el ganadero, con validación de fecha futura. | 4 | Sanchez Silva, Luciana Celeste | Done |
| TS-012, US-042 | Accesibilidad móvil | T-071 | Contraste WCAG AA | Nuevo verde principal, gris atenuado, velo de la foto de bienvenida y paleta de gráficos, protegidos con `ContrastTest`. | 5 | Sanchez Silva, Luciana Celeste | Done |
| TS-012, US-042 | Accesibilidad móvil | T-072 | Nombres accesibles, texto al 200 % y campos vacíos | Botón flotante con nombre accesible, `ButtonRow` y tope de escala en la barra inferior, y envío de los campos con valor por defecto (`encodeDefaults`). | 5 | Sanchez Silva, Luciana Celeste | Done |
| TS-012 | Aplicar internacionalización y accesibilidad móvil | T-073 | Documentar la revisión de accesibilidad | Hallazgos, correcciones y límites de la revisión en `docs/accessibility-review.md`. | 4 | Villanueva Rodriguez, Giuseppe | Done |
| TS-014 | Automatizar pruebas de los flujos móviles críticos | T-074 | Pruebas de integración de Android | Repositorios, cola y caché sobre Room y Retrofit reales contra un servidor falso que sigue las reglas del API. | 8 | Villanueva Rodriguez, Giuseppe | Done |
| TS-014 | Automatizar pruebas de los flujos móviles críticos | T-075 | Pruebas de interfaz de Android | Pruebas de punta a punta con Hilt: inicio de sesión, aceptar y revocar un acceso, y conflicto de edición. | 8 | Villanueva Rodriguez, Giuseppe | Done |
| Sin historia | Documentación | T-076 | Documentar el Sprint 3 en el informe | Sección 4.2.3, actualización del registro de versiones y de las conclusiones. | 6 | Melgarejo Quiroz, Josep Eliu | Done |
| TS-006 | Implementar persistencia local en Flutter | T-077 | Persistencia local en Flutter | Base SQLite con drift (nueve tablas: fincas, corrales, animales, eventos sanitarios, actividades, movimientos, clientes, dispositivos y operaciones pendientes), repositorios que leen de la caché y la reemplazan desde la API conservando los registros creados sin conexión, y limpieza al cerrar sesión o ante un 401. | 10 | Ortega Muñoz, Saul | Done |
| US-018 | Corregir un registro sanitario con trazabilidad | T-078 | Corrección de registros sanitarios | Corregir un registro conservando su historial. | 7 | Beingolea Montalvo, Sebastian Martin | To-Do |
| US-046, US-047, US-048 | Seguridad, rendimiento y recuperación | T-079 | Protección, rendimiento y recuperación | Sesión protegida, consultas desde la base local y reintentos de la cola con una sola clave por operación, descritos en las historias US-046, US-047 y US-048. | 5 | Beingolea Montalvo, Sebastian Martin | Done |
| TS-015 | Configurar compilación y distribución de versiones móviles | T-080 | Redesplegar y distribuir | Redespliegue del backend en Render (las migraciones se aplican al iniciar) y nueva versión de las aplicaciones en Firebase App Distribution (0.3.0 y la corregida 0.3.1 de Android y 1.1.0 de Flutter, el 2026-11-29; después 0.3.2 y 0.3.3 de Android y 1.1.1 de Flutter, el 2026-11-30). | 4 | Beingolea Montalvo, Sebastian Martin | Done |
| TS-006, TS-007, US-031, US-032 | Sincronización en Flutter | T-081 | Cola, conflictos y navegación por rol en Flutter | Cola de operaciones con Idempotency-Key reutilizada en los reintentos, procesador con la misma clasificación de errores que Android, If-Match y diálogo de conflicto con lo que difiere, barra de estado de la sincronización, registro de usuario y barra inferior por rol. | 12 | Ortega Muñoz, Saul | Done |
| US-008 a US-013, US-044, US-045 | Ganadería en Flutter | T-082 | Fincas, corrales y animales en Flutter | Lista con búsqueda, filtros y acciones por lote, ficha, formulario individual y por lote, foto desde cámara o galería con reducción y subida, y pantallas de fincas y corrales. | 12 | Sanchez Silva, Luciana Celeste | Done |
| US-014 a US-019, US-025 a US-028, TS-009 | Sanidad y actividades en Flutter | T-083 | Sanidad, actividades y recordatorios en Flutter | Registros sanitarios con la regla del próximo control y su actividad de seguimiento, actividades con atender, reprogramar y cancelar, y una notificación local a las 08:00 por actividad abierta que se cancela al atenderla. | 12 | Villanueva Rodriguez, Giuseppe | Done |
| US-020 a US-024, US-036 | Veterinario y consentimiento en Flutter | T-084 | Veterinario y consentimiento en Flutter | Inicio del veterinario, pacientes de los clientes que aceptaron, historial clínico, clientes con su estado y pantalla del ganadero para aceptar, rechazar y revocar con insignia de pendientes. | 12 | Melgarejo Quiroz, Josep Eliu | Done |
| US-035, US-037 | Finanzas, analíticas y dispositivos en Flutter | T-085 | Finanzas, analíticas y dispositivos en Flutter | Movimientos con resumen en céntimos y alta sin conexión, gráficas calculadas desde la caché según el rol y dispositivos IoT con su historial de lecturas. | 10 | Sanchez Silva, Luciana Celeste | Done |
| US-033, US-034, US-038 a US-040, TS-010, TS-011 | Suscripciones y escáner en Flutter | T-086 | Pagos con Stripe y escáner QR en Flutter | Planes, pago en Custom Tab con retorno por el enlace anitec://subscriptions y confirmación con el backend, historial de pagos, y escáner con cámara o código escrito que resuelve el animal desde la caché. | 12 | Ortega Muñoz, Saul | Done |
| TS-007, TS-012, US-042, TS-014 | Calidad en Flutter | T-087 | Envío en segundo plano, accesibilidad y pruebas | WorkManager para enviar la cola con la aplicación cerrada, conexión SQLite compartida entre ambos procesos, 45 comprobaciones de accesibilidad y 692 pruebas automáticas. | 6 | Villanueva Rodriguez, Giuseppe | Done |
| TS-015 | Configurar compilación y distribución de versiones móviles | T-088 | Versión 1.1.0 de Flutter | Versión 1.1.0+2, APK release firmado con la misma clave de la 1.0.0 y comprobación de la actualización sobre la 1.0.0; subido a Firebase App Distribution el 2026-11-29; la 1.1.1+3, con los términos corregidos, el 2026-11-30. | 4 | Villanueva Rodriguez, Giuseppe | Done |

| Métrica | Valor |
|---|---|
| Historias comprometidas | 17 |
| Story Points comprometidos | 82 |
| Historias completas / parciales / pendientes | 16 / 0 / 1 |
| Story Points completos / parciales / pendientes | 77 / 0 / 5 |
| Tareas | 27 |
| Tareas completadas (Done) | 26 de 27 |
| Horas estimadas | 210 (42 por integrante) |

<a id="toc-4-2-3-4-development-evidence-for-sprint-review"></a>

### 4.2.3.4. Development Evidence for Sprint Review

Esta sección registra los commits que contribuyen al alcance del Sprint 3. Se hicieron en ramas de trabajo (feature/...). Las del backend y de Android se integraron en main el 2026-11-27 (commits de fusión 2df902e y 37a8f27, y a8be4f7 con la versión 0.3.0 de Android; el 2026-11-29 se añadieron en main la corrección del escáner QR, 0ea9ba0, y la versión 0.3.1, 04d5746) y la de Flutter el 2026-11-29. Los avances por producto son los siguientes.

- **Backend (`anitec-backend`).** El veterinario solicita acceso y el vínculo nace `Pending`; el ganadero lo acepta, lo rechaza o lo revoca, y solo un vínculo `Accepted` da acceso a sus datos (los totales del cliente, antes visibles para cualquier vínculo, ahora salen en cero hasta que se acepta). Cualquier `POST` autenticado admite `Idempotency-Key`: la primera respuesta exitosa se guarda por usuario y clave y se repite, marcada con `Idempotent-Replayed`, sin repetir el efecto. Animales, eventos sanitarios, actividades y registros financieros llevan una `version` que sube en cada cambio; `PUT`, `PATCH` y `DELETE` comprueban `If-Match` y responden `412` con la copia actual cuando la versión no coincide. Tres migraciones nuevas: `AddVeterinarianLinkClosedAt`, `AddIdempotencyRecords` y `AddRecordVersions`.
- **Aplicación Android (`anitec-android`).** Claves de idempotencia por operación en la cola sin conexión (Room v8), pantalla «Veterinarios» del ganadero con insignia, solicitud de acceso del veterinario, detección y resolución de conflictos de edición (Room v9), recordatorios locales de las actividades con permiso de notificaciones, acciones de atender, reprogramar y cancelar, próximo control sanitario como actividad, corrección de contraste WCAG AA, nombres accesibles y texto al 200 %, y pruebas de integración y de interfaz.
- **Aplicación Flutter (anitec-flutter).** Versión 1.1.0 con el mismo alcance que Android para el ganadero y el veterinario. Una base local con drift, de la que leen todas las pantallas, y una cola de operaciones con claves de idempotencia, If-Match y diálogo de conflicto; el envío de la cola también ocurre con la aplicación cerrada, mediante WorkManager. Navegación por rol con barra inferior, registro de usuario, y los módulos de ganadería (con foto y alta por lote), sanidad, actividades con recordatorios a las 08:00, veterinario y consentimiento, finanzas, analíticas, dispositivos, suscripciones con pago en Stripe y escáner de códigos. Accesibilidad verificada con pruebas automáticas y 692 pruebas en total. El trabajo se dividió en una base común y cinco módulos que se construyeron en paralelo en ramas separadas y se fusionaron después en feature/TS-006-flutter-foundation; la tabla siguiente lista los commits con cambios de código, sin las fusiones ni las actualizaciones de dependencias.
- **Informe.** Sección 4.2.3 y las capturas de las pruebas locales de Android del Sprint 3.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| anitec-backend | feature/TS-007-idempotent-sync | `b8909a0` | feat(clients): add veterinarian consent flow (US-020, US-021, US-022) | Estados `Pending`, `Accepted`, `Rejected` y `Revoked` con un único vínculo por pareja que se reabre si el veterinario vuelve a pedir; `RancherVeterinarianLinksController`; al revocar se limpia el veterinario de los rebaños del ganadero que lo nombran y se ocultan sus actividades, y lo ya registrado conserva su autoría; el panel del veterinario cuenta solo clientes aceptados; migración `AddVeterinarianLinkClosedAt`. | 2026-11-23 |
| anitec-backend | feature/TS-007-idempotent-sync | `637920d` | test(clients): cover the consent flow and adapt helpers to it | Pruebas de integración del flujo de consentimiento y ajuste de los auxiliares de las pruebas existentes al nuevo flujo. | 2026-11-23 |
| anitec-backend | feature/TS-007-idempotent-sync | `b2cc89c` | feat(sync): add idempotent POST requests with Idempotency-Key (TS-007) | `Idempotency-Key` en cualquier `POST`: misma clave con otra petición `422`, primera aún en curso `409` con `Retry-After`, clave vacía o de más de 100 caracteres `400`; solo se guardan las respuestas `2xx`; las claves se conservan 24 horas y las abandonadas se liberan a los 5 minutos; Swagger documenta el encabezado; migración `AddIdempotencyRecords` con índice único `(user_id, key)`. | 2026-11-23 |
| anitec-backend | feature/TS-007-idempotent-sync | `90c748b` | test(sync): cover idempotent requests, misuse and expiry | Pruebas de integración de `IdempotencyApiTests`: repetición, uso incorrecto y caducidad de las claves. | 2026-11-23 |
| anitec-backend | feature/TS-007-idempotent-sync | `388a351` | feat(sync): detect conflicts with record versions, ETag and If-Match (US-032, TS-007) | `version` en animales, eventos sanitarios, actividades y registros financieros, expuesta en el cuerpo y en `ETag`; `If-Match` en `PUT`, `PATCH` y `DELETE` con `412` y la copia actual; la versión es un token de concurrencia de EF Core, de modo que un choque simultáneo responde `409` y no `500`; migración `AddRecordVersions`. | 2026-11-23 |
| anitec-backend | feature/TS-007-idempotent-sync | `f683b77` | test(sync): cover record versions and document the sync and consent contract | Pruebas de `RecordVersioningApiTests` y el documento `docs/sync-and-consent-contract.md` para quien consume la API. | 2026-11-23 |
| anitec-backend | feature/TS-007-idempotent-sync | `e8a0516` | fix(clients): give the totals of a rancher only to an accepted veterinarian | La lista de clientes devolvía los totales de fincas y animales de cualquier vínculo, incluso pendiente, rechazado o revocado; ahora son cero hasta que el ganadero acepta. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `f6f2b98` | feat(sync): send an Idempotency-Key with every queued change (TS-007) | Una clave por operación antes del primer intento en línea, conservada en cada reintento; las llamadas de alta de animales, eventos sanitarios, actividades y movimientos financieros envían el encabezado; Room v8 con migración real porque la cola guarda cambios aún no enviados; prueba de migración 7→8. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `1d8c286` | feat(consent): let ranchers answer veterinarian requests and show their state (US-020, US-021, US-022) | Pantalla «Veterinarios» del ganadero con insignia, aceptar, rechazar y revocar con confirmación; el veterinario solicita acceso y el estado se muestra en su lista; pacientes, paneles, analítica y alcance de actividades usan solo vínculos aceptados; textos en inglés y es-419. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `ff2301a` | feat(sync): detect edit conflicts with record versions and let the user resolve them (US-032) | Versión guardada por registro, `If-Match` en las ediciones, `AppError.OutOfDate` para el `412`, diálogo con lo que difiere y tres salidas, Room v9 con migración real; el cuerpo del error se lee una sola vez (un primer intento lo leía dos veces y lo detectaron las pruebas de los repositorios). | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `717ebee` | fix(consent): show both answer buttons and hide the totals of a rancher who has not accepted | Defecto hallado al probar en el emulador: el botón Aceptar ocupaba toda la fila y dejaba a Rechazar fuera de vista; la tarjeta de un vínculo no aceptado ya no muestra los totales. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `7076403` | feat(reminders): show local notifications for pending activities (TS-009, US-027, US-026) | Aviso a las 08:00 hora del dispositivo del día de la actividad que abre esa actividad al tocarlo; `ReminderPlanner` y `ReminderCoordinator` mantienen WorkManager igual al plan tras cada cambio; el trabajador vuelve a comprobar la actividad al dispararse; permiso `POST_NOTIFICATIONS` desde el menú y avisos si el sistema las bloquea; nuevo estado «Cancelada». | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `2a575ae` | feat(activities): mark attended, reschedule and cancel an activity (US-026, US-028) | Acciones rápidas «Atendida» y «Reprogramar» en la tarjeta y menú con Editar, Cancelar (con confirmación) y Eliminar; el calendario rechaza días pasados; cada cambio se guarda contra la versión que el usuario ve. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `5ef268c` | feat(sanitary): schedule the next check as an activity (US-019) | Al fijar la fecha del próximo control de un registro sanitario se crea una visita programada para el ganadero del paciente, solo cuando la fecha es nueva o cambia; la fecha debe ser un día real posterior al del registro. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `16a5055` | fix(activities): show a new activity at the top of the list | La lista conservaba en su lugar el primer elemento visible y una actividad nueva quedaba fuera de vista; ahora vuelve arriba cuando cambia el primer elemento. Hallado al probar los recordatorios en el emulador. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `f9fe0c6` | fix(a11y): reach WCAG AA contrast in the theme and guard it with a test (TS-012, US-042) | Verde principal #4F8F45 a #3B7334, gris atenuado #657069 a #58625C, velo más opaco sobre la foto de bienvenida y paleta de gráficos con al menos 3:1; `ContrastTest` lee el tema real y falla si un par baja de 4.5:1 (texto) o 3:1 (controles y gráficos). | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `d50ccb7` | fix(network): send fields that still have their default value | Los campos vacíos del formulario (por ejemplo el diagnóstico de una vacuna) se omitían de la petición y el servidor respondía en inglés que eran obligatorios, lo que impedía registrar un evento sin llenarlos; el JSON compartido ahora codifica los valores por defecto. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `569c975` | fix(a11y): give the floating buttons an accessible name (TS-012, US-042) | `AniTecExtendedFab` expone su texto como descripción y reemplaza sus nueve usos; pruebas instrumentadas de nombre, rol, mínimo de 48 dp, estado de carga y etiqueta larga con texto al 200 %. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `4e347f2` | fix(a11y): keep labels and buttons readable with text at 200% (US-042) | `ButtonRow` baja los botones a la línea siguiente cuando no caben y las etiquetas de la barra inferior se limitan a 120 % en una línea, con su nombre completo para el lector de pantalla; pruebas de ambos casos. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `8c5ac7f` | docs(a11y): record the accessibility and contrast review (TS-012) | `docs/accessibility-review.md` con la manera de verificar, los nueve hallazgos con su corrección y lo que queda pendiente. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `6a589c2` | test(integration): exercise the critical flows over real Room and Retrofit (TS-014) | Servidor falso que sigue las reglas del API (claves de idempotencia, versiones, `412` y respuestas del consentimiento) con el que repositorios, cola y caché se ejecutan juntos en un dispositivo. | 2026-11-23 |
| anitec-android | feature/TS-007-US-020-android-sync-and-consent | `cc7ff0b` | test(ui): end-to-end UI tests of the critical flows with Hilt (TS-014) | La aplicación real con Hilt reemplazando la red por el servidor falso y la base por una en memoria: inicio de sesión, aceptar y revocar un acceso y conflicto de edición; ejecutor personalizado con `HiltTestApplication` y `docs/testing.md`. | 2026-11-23 |
| anitec-android | main | `0ea9ba0` | fix(release): keep ML Kit component registrars so the QR scanner opens in release builds | R8 eliminaba en el release el constructor que ML Kit llama por reflexión y la aplicación se cerraba al abrir el escáner con el permiso de cámara concedido; se añadieron las reglas de conservación y una prueba. Se halló al preparar la exposición. | 2026-11-29 |
| anitec-android | main | `04d5746` | chore: bump version to 0.3.1 (versionCode 5) for the scanner fix | Versión 0.3.1 (versionCode 5) con la corrección del escáner. | 2026-11-29 |
| anitec-android | main | `d538912` | docs(terms): remove the working-draft sentence from the terms of service | Se quitó del texto de los términos de servicio la frase que lo describía como borrador. | 2026-11-30 |
| anitec-android | main | `7e165bf` | chore: bump version for the terms of service text change | Versión 0.3.2 (versionCode 6). | 2026-11-30 |
| anitec-android | main | `67c58e0` | fix(release): keep the serializable classes so the access request works in release builds | R8 eliminaba en el release la clase que recibe la respuesta de la solicitud de acceso del veterinario, porque ninguna línea de código la lee: Retrofit ya no encontraba cómo interpretarla y la llamada fallaba sin enviarse («Something went wrong»). Se conservan todas las clases serializables, con una prueba de la regla, y la versión sube a 0.3.3 (versionCode 7). Se halló al probar el release. | 2026-11-30 |
| anitec-flutter | feature/TS-006-flutter-foundation | 29d524d | feat(data): add the local cache, cache-first repositories and offline outbox (TS-006, TS-007) | Base de datos drift con nueve tablas, repositorios que leen de la caché y la reemplazan desde la API conservando los registros con id negativo, y cola de operaciones con Idempotency-Key. | 2026-11-28 |
| anitec-flutter | feature/TS-006-flutter-foundation | 6dfc460 | test(sync): cover the outbox, the processor, conflicts, the refresh order and the role scope (TS-014) | Pruebas de la cola, del procesador de errores, de los conflictos, del orden de refresco y de la visibilidad por rol. | 2026-11-28 |
| anitec-flutter | feature/TS-006-flutter-foundation | 4587f7e | feat(app): add the role-based shell, the More tab, the sync banner and sign-up (US-004, US-007, US-031) | Barra inferior por rol y navegación lateral en pantallas anchas, pestaña Más con las entradas de cada módulo, barra de estado de la sincronización, registro de usuario y acceso del veterinario. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | d9f23fe | feat(sync): add the reusable edit conflict dialog and the module guide (US-032) | Diálogo que muestra lo que difiere entre la edición del usuario y la copia del servidor, y guía docs/module-guide.md para construir módulos en paralelo. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 321ca08 | feat(livestock): add write operations, drafts and search rules to the repository (US-008, US-009, US-010, US-011) | Altas, ediciones y eliminaciones de animales, fincas y corrales; borradores y reglas de búsqueda como en Android. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 5df3bc7 | feat(livestock): add the animals tab with search, filters and bulk actions (US-008, US-012) | Pestaña Animales con búsqueda, filtros por finca, corral, tipo y estado, selección múltiple y acciones por lote. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | ed84af4 | feat(livestock): add the animal record, the animal form with batch and photo, and the farm and corral screens (US-009, US-010, US-011, US-013, US-044, US-045) | Ficha del animal, formulario individual y por lote, foto desde cámara o galería reducida y subida, y pantallas de fincas y corrales. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 02fff8c | feat(sanitary): add health event create, edit and delete with offline create and conflict handling (US-014, US-019) | Alta sin conexión, edición y eliminación con If-Match y tratamiento del conflicto. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 488afd3 | feat(sanitary): replace the Health tab with the real list, filters and delete (US-014) | Pestaña Sanidad con lista, filtros por tipo y animal y eliminación con confirmación. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 02b6ec7 | feat(sanitary): add the health event form with the next-check rule and the follow-up activity (US-014, US-015, US-016, US-019) | Formulario con la regla de la fecha del próximo control y la actividad de seguimiento para el ganadero. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | f1a60e0 | feat(activities): add activity create, edit and delete with offline create and conflict handling (US-025, US-026, US-028) | Altas sin conexión, ediciones y eliminaciones de actividades contra la versión vigente. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | fb6afa9 | feat(activities): replace the Activities tab with the real list and the attend, reschedule and cancel actions (US-025, US-026, US-028) | Pestaña Actividades con filtros y las acciones atender, reprogramar y cancelar. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | ebc8ca1 | feat(activities): add the activity form with the past-date rule and the veterinarian's client (US-025, US-026, US-028) | Formulario que rechaza días pasados y, para el veterinario, elige entre sus clientes aceptados. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 95859f0 | feat(reminders): schedule one 08:00 notification per open activity, with a More tab switch and tap-to-open (TS-009, US-027) | Una notificación local a las 08:00 por actividad abierta, reconciliada con la caché, con permiso POST_NOTIFICATIONS, interruptor en Más y apertura de la actividad al tocarla. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 99e6e32 | feat(veterinary): ask a rancher for access, list available ranchers and remove clients (US-020) | Solicitud de acceso del veterinario, ganaderos disponibles y retiro de clientes. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 79ee7a3 | feat(veterinary): compute patients, client summaries, dashboard and history from the cache (US-021, US-023) | Pacientes, resúmenes por cliente, panel e historial calculados solo con los clientes que aceptaron. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 37dd753 | feat(veterinary): add the dashboard, patients tab, clinical history and clients screens (US-020, US-023, US-024) | Inicio del veterinario, pestaña Pacientes, historial clínico y pantalla de clientes. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 15325c9 | feat(consent): let the rancher accept, reject and revoke veterinarian access (US-020, US-021, US-022) | Pantalla del ganadero para aceptar, rechazar y revocar, con la insignia de solicitudes pendientes. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | baa0280 | feat(financial): add offline create, versioned edit and delete to the repository (US-035) | Alta sin conexión de movimientos, edición con versión y eliminación; importes en céntimos. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | bb6b8fd | feat(financial): add the movements list, filters, form and More entry (US-035) | Lista con resumen de ingresos, gastos y balance, filtros, formulario y entrada en Más. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 1521bea | feat(devices): add create, edit, delete and reading history to the repository (US-037) | Altas, ediciones, eliminaciones e historial de lecturas de los dispositivos. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | cc806e1 | feat(devices): add the devices list, form, reading history and More entry (US-037) | Pantallas de dispositivos, formulario e historial de lecturas. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 8b0878e | feat(analytics): add the analytics screen with donut, bar and line charts (US-037) | Gráficas de dona, barras y líneas calculadas desde la caché según el rol. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 67ee321 | feat(subscriptions): add plans, payments and the Stripe checkout return (US-038, US-039, US-040, TS-011) | Planes, pago en Custom Tab con retorno por anitec://subscriptions, validación del identificador de sesión y confirmación con el backend. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | ea5a89f | feat(scanner): scan animal tags with the camera or by typing, and open the record (US-033, US-034, TS-010) | Escáner con cámara o código escrito que resuelve el animal desde la caché, también sin conexión. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 2877f75 | feat(android): add the camera permission, the anitec deep link and the browser queries (US-033, TS-011) | Permiso de cámara, filtro de intención para anitec://subscriptions y consulta del navegador. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | c270cc8 | feat(app): start the activity reminders and the checkout return listener with the app (TS-009, TS-011) | Arranque de los recordatorios y del oyente del retorno de Stripe al abrir la aplicación. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | dc5502f | build(android): compile against API 37 for flutter_local_notifications and androidx.core 1.19 | compileSdk 37 requerido por las dependencias de notificaciones, con el aviso de AGP 9.1.0 suprimido. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | d8d4c80 | feat(sync): send the offline queue in the background with WorkManager (TS-007, US-031) | Trabajo periódico de 15 minutos y trabajo inmediato al encolar, con restricción de red, que envía la cola con la aplicación cerrada con el mismo procesador. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 6d76a7f | feat(a11y): meet contrast, labels and 200% text on the main screens, with tests (US-042, TS-012) | Verde para texto pequeño con contraste 5,7:1, selector de idioma bajo el título, etiqueta en la casilla de términos y filas que no desbordan; 45 comprobaciones automáticas. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 6c2514b | fix(db): share one SQLite connection between the app and the background sync, and report local database failures (TS-006, TS-007) | Defecto hallado al actualizar sobre la 1.0.0: la aplicación y el trabajo en segundo plano abrían a la vez el archivo y fallaba con «database is locked»; ahora comparten una conexión y un fallo local se informa como error de refresco. | 2026-11-29 |
| anitec-flutter | feature/TS-006-flutter-foundation | 47a1ed9 | docs: describe the 1.1.0 scope, offline sync and how it is tested | README con el alcance 1.1.0, la sincronización y la accesibilidad, y docs/testing.md con la organización de las pruebas y la revisión manual. | 2026-11-29 |
| anitec-flutter | main | d3bf3c1 | docs(terms): remove the working-draft sentence from the terms of service | Se quitó la frase de borrador de los términos en español e inglés. | 2026-11-30 |
| anitec-flutter | main | 73b8c4d | chore: bump version for the terms of service text change | Versión 1.1.1+3. | 2026-11-30 |

<a id="toc-4-2-3-5-testing-suite-evidence-for-sprint-review"></a>

### 4.2.3.5. Testing Suite Evidence for Sprint Review

La suite de pruebas del backend (Anitec.Platform.Tests) crece de 150 a 226 pruebas, todas en verde. La aplicación Android pasa de 214 a 309 pruebas unitarias y de 16 a 42 instrumentadas. La aplicación Flutter pasa de 88 a 692 pruebas automáticas, todas en verde. Las pruebas del backend siguen el esquema de la sección 4.2.1.5: una API en memoria con SQLite y el entorno Testing.

| Tipo | Herramientas | Carpeta del proyecto | Sprint 2 | Sprint 3 |
|---|---|---|---:|---:|
| Unit Tests | xUnit y NSubstitute | `Unit/` | 52 | 52 |
| Integration Tests | xUnit y `WebApplicationFactory` | `Integration/` | 74 | 150 |
| Acceptance Tests (BDD) | Reqnroll sobre xUnit, archivos `.feature` en Gherkin | `Bdd/Features/` y `Bdd/Steps/` | 24 | 24 |
| **Total** | | | **150** | **226** |

**Integration Tests (backend).** Las tres clases nuevas añaden 76 pruebas. Cada una llama a los endpoints REST de la API en memoria. Las demás clases mantienen su número de pruebas; los auxiliares de las pruebas de alcance se adaptaron para que el veterinario tenga un vínculo aceptado antes de consultar datos de un ganadero.

| Test ID | Clase de pruebas | Endpoints y comportamientos verificados | Historias relacionadas | Pruebas | Resultado |
|---|---|---|---|---:|---|
| TEST-BE-I07 | `VeterinarianConsentApiTests` | Solicitud del veterinario (`Pending`), listado y respuesta del ganadero (aceptar, rechazar y revocar), `409` si la solicitud ya fue respondida, `404` si no hay acceso activo que revocar, nueva solicitud tras un rechazo o una revocación, acceso a los datos solo con un vínculo aceptado, totales en cero para un vínculo no aceptado y limpieza de rebaños y actividades al revocar. | US-020, US-021, US-022, US-024 | 23 | Completado |
| TEST-BE-I08 | `IdempotencyApiTests` | `POST` con `Idempotency-Key`: un solo efecto al repetir, respuesta repetida con `Idempotent-Replayed`, misma clave con otra petición (`422`), clave vacía o demasiado larga (`400`), una respuesta de error no se guarda, aislamiento entre usuarios y caducidad. | TS-007 | 16 | Completado |
| TEST-BE-I09 | `RecordVersioningApiTests` | `version` y `ETag` en animales, eventos sanitarios, actividades y registros financieros; `If-Match` acertado y desfasado (`412` con la copia actual y sin cambios); `*`; comportamiento sin `If-Match`; `DELETE` condicionado. | US-032, TS-007 | 37 | Completado |

**Acceptance Tests (BDD).** Los 24 escenarios en los cuatro archivos `.feature` (sección 4.2.2.5) siguen pasando con el nuevo flujo de consentimiento.

**Pruebas de Android.** Las pruebas unitarias corren en la JVM y las instrumentadas en el emulador `Medium_Phone_API_37.0`. Las clases nuevas o ampliadas del sprint son las siguientes; la guía `docs/testing.md` del repositorio detalla las suites y los límites.

| Test ID | Clase de pruebas | Qué verifica | Historias relacionadas | Pruebas | Tipo |
|---|---|---|---|---:|---|
| TEST-AN-U01 | `ConsentTest` | Estados del vínculo, quién puede responder, solo un vínculo aceptado cuenta como cliente y mapeo de los errores del consentimiento. | US-020, US-021, US-022 | 17 | Unitaria |
| TEST-AN-U02 | `OutboxTest` | Cola de operaciones: clave de idempotencia creada una vez y conservada en los reintentos, y qué se conserva o se descarta tras cada respuesta. | TS-007 | 20 | Unitaria |
| TEST-AN-U03 | `ConflictResolutionTest` | Detección del `412`, comparación de campos y las tres salidas de resolución. | US-032 | 17 | Unitaria |
| TEST-AN-U04 | `RemindersTest` | Qué actividades reciben recordatorio, cuándo, y cuándo se reemplaza o se cancela. | TS-009, US-027 | 18 | Unitaria |
| TEST-AN-U05 | `ActivityActionsTest` | Atender, reprogramar sin días pasados, cancelar y guardar contra la versión vigente. | US-026, US-028 | 10 | Unitaria |
| TEST-AN-U06 | `FollowUpTest` | La fecha del próximo control crea la actividad solo si es nueva o cambia, y debe ser futura. | US-019 | 6 | Unitaria |
| TEST-AN-U07 | `ContrastTest` | Contraste WCAG de los pares de color del tema real: 4.5:1 en texto y 3:1 en controles y gráficos. | TS-012, US-042 | 10 | Unitaria |
| TEST-AN-I01 | `MigrationTest` | Migraciones de Room 7→8 y 8→9 con datos en la cola. | TS-007, US-032 | 3 | Instrumentada |
| TEST-AN-I02 | `ComponentAccessibilityTest` | Nombre y rol del botón flotante, tamaño táctil mínimo de 48 dp, estado de carga, etiqueta larga y texto al 200 %. | TS-012, US-042 | 8 | Instrumentada |
| TEST-AN-I03 | `CriticalFlowsIntegrationTest` | Una creación cuya respuesta se pierde queda en cola con la misma clave y termina como un solo registro; un cambio sin conexión espera en la cola; una edición desfasada conserva ambas copias y puede reenviarse; un servidor caído o con error no cambia la caché; respuestas del consentimiento. | TS-014, TS-007, US-032 | 10 | Instrumentada |
| TEST-AN-I04 | `CriticalFlowsUiTest` | De punta a punta con Hilt: inicio de sesión del ganadero, aceptar la solicitud de un veterinario, revocar un acceso tras confirmar y editar un registro modificado en otro lugar viendo el conflicto y conservando el propio. | TS-014, US-021, US-022, US-032 | 4 | Instrumentada |

Los totales de Android a la fecha son 309 pruebas unitarias y 42 instrumentadas (`BottomNavigationTest` 4, `MigrationTest` 3, pruebas de Room 8, `ComponentAccessibilityTest` 8, `CriticalFlowsIntegrationTest` 10, `AnimalImageUploaderTest` 5 y `CriticalFlowsUiTest` 4). Las pruebas de interfaz usan un servidor falso, no el backend real; la verificación contra el backend real se hizo a mano en el emulador y se describe en la sección 4.2.3.6. Los recordatorios (notificación y permiso) no tienen pruebas de interfaz: se verificaron a mano y su lógica tiene pruebas unitarias.

**Pruebas de Flutter.** Corren en la JVM de Dart con `flutter test`; las pantallas se prueban con repositorios simulados o con una base drift en memoria y un cliente HTTP que responde desde una tabla y registra cada petición. La guía docs/testing.md del repositorio describe los auxiliares y la revisión manual en el emulador.

| Test ID | Carpeta de pruebas | Qué verifica | Historias relacionadas | Pruebas | Tipo |
|---|---|---|---|---:|---|
| TEST-FL-01 | livestock | Reglas de los animales, repositorio (peticiones, filas y alta sin conexión), lista con filtros y acciones por lote, ficha, formulario individual y por lote, foto, fincas y corrales. | US-008 a US-013, US-044, US-045 | 117 | Unitaria y de widget |
| TEST-FL-02 | app | Navegación por rol, pestaña Más, panel de inicio calculado desde la caché, flujo completo de la aplicación y accesibilidad (45 comprobaciones de tamaño táctil, etiquetas, contraste y texto al 200 %). | US-004, US-007, US-042, TS-012 | 97 | Unitaria y de widget |
| TEST-FL-03 | veterinary | Pacientes y resúmenes de los clientes aceptados, panel, historial clínico, clientes y solicitud de acceso. | US-020, US-021, US-023, US-024 | 66 | Unitaria y de widget |
| TEST-FL-04 | activities | Reglas de las actividades y su orden, repositorio, lista con filtros, formulario con la regla de días pasados y acciones atender, reprogramar y cancelar. | US-025, US-026, US-028 | 53 | Unitaria y de widget |
| TEST-FL-05 | subscriptions | Analizador del retorno de Stripe con validación del identificador, repositorio, planes, historial y pantalla de resultado. | US-038 a US-040, TS-011 | 53 | Unitaria y de widget |
| TEST-FL-06 | core | Cliente HTTP y errores, sesión y cierre ante un 401, idioma, paridad de claves entre inglés y español, diálogo de conflicto y base compartida entre procesos. | US-032, TS-006, TS-012 | 45 | Unitaria y de widget |
| TEST-FL-07 | sanitary | Reglas, repositorio, lista, formulario con la fecha del próximo control y la actividad de seguimiento. | US-014 a US-016, US-019 | 45 | Unitaria y de widget |
| TEST-FL-08 | sync | Cola y procesador (clasificación de errores, claves reutilizadas y renumeración del animal creado sin conexión), orden de refresco, barra de estado y envío en segundo plano. | TS-006, TS-007, US-031 | 44 | Unitaria |
| TEST-FL-09 | financial | Importes en céntimos y resumen, repositorio con alta sin conexión y versión, lista, filtros y formulario. | US-035 | 40 | Unitaria y de widget |
| TEST-FL-10 | scanner | Resolución de la etiqueta desde la caché según el rol, controlador y pantalla con cámara simulada. | US-033, US-034, TS-010 | 28 | Unitaria y de widget |
| TEST-FL-11 | devices | Alcance de los dispositivos, repositorio e historial de lecturas, pantalla. | US-037 | 27 | Unitaria y de widget |
| TEST-FL-12 | data | Repositorios de la capa de datos y visibilidad por rol. | TS-006 | 22 | Unitaria |
| TEST-FL-13 | consent | Repositorio del consentimiento y pantalla del ganadero con aceptar, rechazar y revocar. | US-020 a US-022 | 20 | Unitaria y de widget |
| TEST-FL-14 | iam | Controlador de inicio de sesión y registro de usuario. | US-004, US-007 | 15 | Unitaria y de widget |
| TEST-FL-15 | reminders | Plan de recordatorios, programador simulado, interruptor y apertura de la actividad desde la notificación. | TS-009, US-027 | 14 | Unitaria y de widget |
| TEST-FL-16 | analytics | Calculadora de las gráficas y pantalla por rol. | US-037 | 6 | Unitaria y de widget |

Las pruebas de Flutter usan repositorios simulados o un cliente HTTP falso, no el backend real. Lo que una prueba no alcanza se verificó a mano en el emulador y contra el servicio publicado (sección 4.2.3.6): la notificación que se muestra a las 08:00 y la lectura de un código QR real con la cámara no tienen verificación, y el pago con Stripe solo se comprobó a mano.


<a id="toc-4-2-3-6-execution-evidence-for-sprint-review"></a>

### 4.2.3.6. Execution Evidence for Sprint Review

Las capturas de esta sección se tomaron en el emulador `Medium_Phone_API_37.0` (Android 17) con la compilación de depuración de la aplicación Android, conectada a una copia local del backend con los datos de demostración (sección 4.1.4). Muestran los flujos nuevos del sprint. El permiso y el panel de notificaciones son del propio sistema Android y aparecen en inglés porque el idioma del emulador es el inglés; los textos de la aplicación están en español.

| Producto | Vista o flujo | Entorno / dispositivo | Evidencia | Estado |
|---|---|---|---|---|
| Android (veterinario) | Solicitar acceso a un ganadero | Emulador, backend local | Figuras 4.2.3.6.1 y 4.2.3.6.2 | Completado |
| Android (ganadero) | Insignia de solicitudes pendientes y respuesta del ganadero (aceptar o rechazar) | Emulador, backend local | Figuras 4.2.3.6.3 y 4.2.3.6.4 | Completado |
| Android | Conflicto de edición con la versión del servidor | Emulador, backend local | Figura 4.2.3.6.5 | Completado |
| Android | Actividades: acciones, permiso y notificación recibida | Emulador, backend local | Figuras 4.2.3.6.6 a 4.2.3.6.11 | Completado |
| Android (veterinario) | Validación de la fecha del próximo control | Emulador, backend local | Figura 4.2.3.6.12 | Completado |
| Flutter (ganadero) | Lista de animales con filtros | Emulador, backend local | Figura 4.2.3.6.13 | Completado |
| Flutter (ganadero) | Alta sin conexión y aviso de cambio pendiente | Emulador, backend local | Figura 4.2.3.6.14 | Completado |
| Flutter | Conflicto de edición (412) | Emulador, backend local | Figura 4.2.3.6.15 | Completado |
| Flutter (veterinario) | Inicio del veterinario | Emulador, backend local | Figura 4.2.3.6.16 | Completado |
| Flutter | Escáner de etiquetas con cámara y código escrito | Emulador, backend local | Figura 4.2.3.6.17 | Completado |
| Flutter | Texto del sistema al 200 % | Emulador, backend local | Figura 4.2.3.6.18 | Completado |
| Flutter | Pago con Stripe en modo de prueba y plan activo | Emulador, backend publicado en Render | Figuras 4.2.3.6.19 a 4.2.3.6.21 | Completado |
| Distribución | Instalación de la nueva versión desde Firebase App Distribution | Dispositivo físico | — | Pendiente de captura |

**Consentimiento del ganadero sobre el veterinario.** El veterinario ya no agrega clientes directamente: solicita acceso y el ganadero decide.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-01-android-veterinario-solicitar-acceso.png" alt="Pantalla Solicitar acceso del veterinario con tres ganaderos disponibles y un botón Solicitar acceso en cada uno" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-02-android-solicitud-enviada.png" alt="La misma pantalla después de enviar una solicitud: el ganadero solicitado ya no aparece y quedan 2 ganaderos disponibles" width="300">
  <p><i>Figuras 4.2.3.6.1 y 4.2.3.6.2. El veterinario busca un ganadero y solicita acceso (tres ganaderos disponibles); tras enviar la solicitud, ese ganadero deja de aparecer entre los disponibles (quedan dos). Fuente: elaboración propia.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-03-android-menu-ganadero-insignia.png" alt="Menú Más del ganadero con la entrada Veterinarios y la insignia «1 solicitud pendiente»" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-04-android-ganadero-aceptar-rechazar.png" alt="Pantalla Veterinarios del ganadero con una solicitud pendiente con los botones Aceptar y Rechazar y dos veterinarios con acceso, cada uno con el botón Revocar acceso" width="300">
  <p><i>Figuras 4.2.3.6.3 y 4.2.3.6.4. El ganadero ve la insignia de solicitudes pendientes y responde con Aceptar o Rechazar. Fuente: elaboración propia.</i></p>
</div>

**Conflicto de edición.** Cuando otro dispositivo cambió el registro mientras el formulario estaba abierto, el servidor responde `412`, la aplicación guarda su copia en la caché y el diálogo muestra lo que difiere con tres salidas: Conservar mis cambios, Usar la versión actual y Cancelar, que vuelve al formulario.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-05-android-conflicto-de-version.png" alt="Diálogo «Cambió en otro lugar» sobre el formulario Editar movimiento, con el monto y la descripción que difieren entre el cambio del usuario y la versión actual, y los botones Conservar mis cambios, Usar la versión actual y Cancelar" width="300">
  <p><i>Figura 4.2.3.6.5. Diálogo de conflicto de edición con la versión del servidor. Fuente: elaboración propia.</i></p>
</div>

**Recordatorios y acciones de las actividades.** Una actividad abierta ofrece Atendida y Reprogramar en su tarjeta; la aplicación pide el permiso de notificaciones desde el menú y avisa cuando están desactivadas.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-06-android-actividad-acciones.png" alt="Tarjeta de una actividad con las acciones Atendida y Reprogramar y el menú de más opciones" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-07-android-aviso-notificaciones-desactivadas.png" alt="Lista de actividades con un aviso de que las notificaciones están desactivadas y la opción de activarlas" width="300">
  <p><i>Figuras 4.2.3.6.6 y 4.2.3.6.7. Acciones de una actividad y aviso de notificaciones desactivadas. Fuente: elaboración propia.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-08-android-permiso-notificaciones.png" alt="Cuadro de diálogo del sistema, en inglés, que pregunta si se permite a AniTec enviar notificaciones, con los botones Allow y Don't allow" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-09-android-notificacion-recibida.png" alt="Panel de notificaciones del emulador con la notificación de AniTec «Vacunacion de prueba», con el texto Hoy, Sanitario, Prioridad Media" width="300">
  <p><i>Figuras 4.2.3.6.8 y 4.2.3.6.9. Permiso del sistema y notificación recibida. Fuente: elaboración propia.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-10-android-actividad-desde-notificacion.png" alt="Formulario Editar actividad de «Vacunacion de prueba», abierto al tocar la notificación" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-11-android-ajuste-recordatorios-menu.png" alt="Menú Más con el interruptor «Recordatorios de actividades», activado, con el texto «Una notificación a las 8:00 del día de cada actividad pendiente»" width="300">
  <p><i>Figuras 4.2.3.6.10 y 4.2.3.6.11. La notificación abre la actividad y el menú permite activar o desactivar los recordatorios. Fuente: elaboración propia.</i></p>
</div>

**Próximo control sanitario.** La fecha del próximo control debe ser un día real posterior al del registro; el formulario lo indica y no guarda en caso contrario.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-12-android-proximo-control-fecha-invalida.png" alt="Formulario Nuevo registro sanitario con la próxima fecha igual a la fecha del registro y el mensaje «El próximo control debe ser un día posterior a la fecha del registro»" width="300">
  <p><i>Figura 4.2.3.6.12. Validación de la fecha del próximo control. Fuente: elaboración propia.</i></p>
</div>

**Aplicación Flutter (versión 1.1.0).** Las capturas siguientes se tomaron en el mismo emulador con la compilación de depuración de la aplicación Flutter, conectada al backend local (la del pago, al servicio publicado en Render con la clave de prueba de Stripe). Verifican con el servidor lo que las pruebas automáticas solo comprueban con datos simulados.

**Trabajo sin conexión.** Con el modo avión activado se registró un animal: la aplicación lo guardó en el dispositivo, mostró «1 cambio esperando sincronizar» y lo agregó a la lista. Al recuperar la conexión el servidor recibió un solo animal. También se comprobó que, con la aplicación en segundo plano y su proceso terminado, el trabajo de WorkManager envió el registro al recuperar la red sin abrir la aplicación; el servidor lo recibió una sola vez en menos de 10 segundos.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-13-flutter-animales.png" alt="Pestaña Animales de Flutter con las pestañas Activos y Archivados, la búsqueda, los filtros y la lista de animales con su estado" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-14-flutter-sin-conexion.png" alt="Pestaña Animales con el modo avión activado, la barra «1 change waiting to sync» y el aviso «Saved on this device. It will be sent when you are back online»" width="300">
  <p><i>Figuras 4.2.3.6.13 y 4.2.3.6.14. Lista de animales de Flutter y alta sin conexión con el aviso del cambio pendiente. La interfaz está en inglés porque es el idioma predeterminado; el español se elige en la pestaña Más. Fuente: elaboración propia.</i></p>
</div>

**Conflicto de edición.** Con el formulario de edición abierto, el registro se cambió en el servidor (versión 2, peso 410); al guardar, el servidor respondió 412 y el diálogo mostró el campo que difiere (tuyo 395,5 y servidor 410,0). Con «Conservar mis cambios» el servidor quedó con el peso 395,5 y la versión 3.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-15-flutter-conflicto.png" alt="Diálogo «This item changed somewhere else» sobre el formulario Edit animal, con el campo Weight, Yours: 395.5 y Server: 410.0, y los botones Cancel, Use the server's version y Keep mine" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-16-flutter-veterinario-inicio.png" alt="Inicio del veterinario con el saludo, los botones Request access y Review records y los contadores de clientes, animales que requieren atención, registros clínicos y seguimientos pendientes" width="300">
  <p><i>Figuras 4.2.3.6.15 y 4.2.3.6.16. Conflicto de edición en Flutter e inicio del veterinario con los datos de demostración. Fuente: elaboración propia.</i></p>
</div>

**Recordatorios.** Se creó una actividad para el 2026-12-01 y se comprobó con el servicio de alarmas de Android que existe una alarma a las 08:00 de ese día; al completar la actividad la alarma desapareció. La notificación mostrada a las 08:00 no se verificó.

**Escáner y letra grande.** El escáner abrió la cámara virtual del emulador, y el código EQU-005 escrito a mano encontró al animal desde la caché local. Con la letra del sistema al 200 % se recorrieron Más, Finanzas, Analíticas, Suscripciones e IoT sin que el texto se desbordara.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-17-flutter-escaner.png" alt="Pantalla Scan animal tag con «Animal found», el animal encontrado, el botón Open record y el campo para escribir el código" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-18-flutter-texto-200.png" alt="Pestaña Más con la letra del sistema al 200 %, con el selector de idioma bajo su título y las entradas sin texto cortado" width="300">
  <p><i>Figuras 4.2.3.6.17 y 4.2.3.6.18. Escáner de etiquetas y pestaña Más con el texto al 200 %. Fuente: elaboración propia.</i></p>
</div>

**Pago con Stripe.** Con la aplicación conectada al servicio publicado, el plan Ganadero Básico abrió la página de Stripe en modo de prueba dentro de un Custom Tab. La flecha de volver de Stripe regresó a la aplicación por anitec://subscriptions/cancel y mostró «Payment cancelled». Después se pagó con la tarjeta de prueba de Stripe: la aplicación recibió anitec://subscriptions/success, confirmó el pago con el backend y mostró «Payment confirmed», el plan Ganadero Básico quedó activo y el pago figura en el historial. Un identificador de sesión mal formado se rechaza en el teléfono sin llamar al servidor, y uno inexistente hace que el servicio responda con un error del servidor, que la aplicación presenta con la opción de reintentar.

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-19-flutter-stripe-checkout.png" alt="Página de pago de Stripe en modo Sandbox: Subscribe to Ganadero Basico, PEN 49.00 per month, con los campos de contacto y de tarjeta" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-20-flutter-pago-confirmado.png" alt="Pantalla Subscription con «Payment confirmed» y «Your Ganadero Basico plan is now active» y el botón Back to subscriptions" width="300"> <img src="../../assets/chapter-4/sprint3/fig-4-2-3-6-21-flutter-plan-activo.png" alt="Pantalla Subscriptions con el plan actual Ganadero Basico activo, los planes disponibles y el historial con el pago de S/ 49.00" width="300">
  <p><i>Figuras 4.2.3.6.19 a 4.2.3.6.21. Pago en modo de prueba de Stripe, confirmación en la aplicación y plan activo con su pago en el historial. Fuente: elaboración propia.</i></p>
</div>

**Actualización sobre la versión 1.0.0.** Se instaló la 1.0.0 firmada, se inició sesión contra el servicio publicado y se instaló encima la 1.1.0 (versionCode 2, misma firma): la sesión se conservó y los 57 animales se cargaron en la nueva base local.

**Defectos hallados al ejecutar los flujos.** Probar en el emulador, y no solo con pruebas automáticas, destapó defectos que se corrigieron con sus commits (sección 4.2.3.4): el botón Rechazar quedaba fuera de vista (717ebee), la tarjeta de un vínculo no aceptado mostraba los totales del ganadero (717ebee y e8a0516), una actividad nueva no aparecía arriba de la lista (16a5055), el botón flotante no tenía nombre accesible (569c975), los campos vacíos no viajaban en la petición (d50ccb7) y con texto al 200 % las etiquetas se partían a media palabra (4e347f2). En Flutter, las pruebas y la ejecución en el emulador destaparon cuatro defectos más, corregidos en 6d76a7f y 6c2514b: el verde de los textos pequeños solo alcanzaba un contraste de 3,5:1 sobre el fondo crema, el selector de idioma ocupaba toda la fila con el texto al 200 %, la casilla de aceptar los términos no tenía nombre accesible y, al actualizar sobre la 1.0.0, la aplicación y el trabajo en segundo plano abrían a la vez la base SQLite y la primera carga se quedaba en «database is locked». En el release de Android se halló además que la solicitud de acceso del veterinario fallaba, porque R8 eliminaba la clase que recibe su respuesta; se corrigió en 67c58e0 y la versión 0.3.3 la incluye.

<a id="toc-4-2-3-7-services-documentation-evidence-for-sprint-review"></a>

### 4.2.3.7. Services Documentation Evidence for Sprint Review

El Sprint 3 añade al backend el consentimiento del ganadero, las solicitudes idempotentes y las versiones con detección de conflictos. La documentación OpenAPI se genera con Swagger al ejecutar la API, y el resumen para quien consume el servicio está en docs/sync-and-consent-contract.md del repositorio del backend. El servicio publicado en Render ya expone estos endpoints: el 2026-11-29 su Swagger lista las rutas de veterinarian-links y las respuestas de los animales incluyen version. Las capturas de Swagger de estos endpoints siguen pendientes. La convención de llamada es la de la sección 4.2.1.7: las rutas parten de {BASE_URL}/api/v1, cada llamada envía Authorization: Bearer <token> y las solicitudes con cuerpo usan Content-Type: application/json.

**Consentimiento del ganadero.** Solo un vínculo `Accepted` da acceso a los datos del ganadero. Transiciones: `Pending → Accepted | Rejected` y `Accepted → Revoked`; un veterinario cuya solicitud fue rechazada o revocada puede pedir de nuevo y el mismo vínculo vuelve a `Pending`.

| Related story | HTTP | Call syntax | Parameters / body | Success response | Error responses |
|---|---|---|---|---|---|
| US-020 | POST | `curl -X POST "{BASE_URL}/api/v1/veterinarian/5/clients/1" -H "Authorization: Bearer <token>"` | Ruta: `vetId` (el del usuario autenticado) y `rancherId`. | `201` con el vínculo en `Pending`. | `404` si el usuario no es ganadero; `409` si ya hay una solicitud pendiente o un acceso activo; `401`; `403`. |
| US-020 | GET | `curl "{BASE_URL}/api/v1/veterinarian/5/clients" -H "Authorization: Bearer <token>"` | Ruta: `vetId`. | `200` con todos sus vínculos y su estado. | `401`; `403`. |
| US-020 | GET | `curl "{BASE_URL}/api/v1/veterinarian/5/available-ranchers" -H "Authorization: Bearer <token>"` | Ruta: `vetId`. | `200` con los ganaderos a los que puede pedir acceso (sin solicitud pendiente ni acceso activo). | `401`; `403`. |
| US-020 | DELETE | `curl -X DELETE "{BASE_URL}/api/v1/veterinarian/5/clients/1" -H "Authorization: Bearer <token>"` | Ruta: `vetId` y `rancherId`. | `204`: retira la solicitud o el vínculo, sea cual sea su estado. | `404`; `401`; `403`. |
| US-020 | GET | `curl "{BASE_URL}/api/v1/rancher/1/veterinarian-links?status=Pending" -H "Authorization: Bearer <token>"` | Ruta: `rancherId`. Query opcional `status`. | `200` con las solicitudes y los vínculos con la identidad del veterinario. | `401`; `403`. |
| US-021 | POST | `curl -X POST "{BASE_URL}/api/v1/rancher/1/veterinarian-links/3/accept" -H "Authorization: Bearer <token>"` | Ruta: `rancherId` y `linkId`. | `200` con el vínculo `Accepted`. | `409` si la solicitud ya fue respondida; `404`; `401`; `403`. |
| US-021 | POST | `curl -X POST "{BASE_URL}/api/v1/rancher/1/veterinarian-links/3/reject" -H "Authorization: Bearer <token>"` | Ruta: `rancherId` y `linkId`. | `200` con el vínculo `Rejected`. | `409` si la solicitud ya fue respondida; `404`; `401`; `403`. |
| US-022 | POST | `curl -X POST "{BASE_URL}/api/v1/rancher/1/veterinarian-links/3/revoke" -H "Authorization: Bearer <token>"` | Ruta: `rancherId` y `linkId`. | `200` con el vínculo `Revoked`. El veterinario sale de los rebaños del ganadero que lo nombran y deja de ver sus actividades; lo que registró antes conserva su autoría. | `404` con mensaje si no hay un acceso activo; `401`; `403`. |

**Operaciones idempotentes (`Idempotency-Key`).** En cualquier `POST` autenticado se puede enviar `Idempotency-Key: <valor único, hasta 100 caracteres>`, por ejemplo un UUID generado al encolar la operación. Sin el encabezado nada cambia.

| Related story | HTTP | Call syntax | Parameters / body | Success response | Error responses |
|---|---|---|---|---|---|
| TS-007 | POST | `curl -X POST "{BASE_URL}/api/v1/financial-records" -H "Authorization: Bearer <token>" -H "Idempotency-Key: 6f1c0a52-5c7b-4a0e-9d7e-0c2d6a1f3b11" -H "Content-Type: application/json" -d '{"type":"Ingreso","category":"Venta de leche","amount":80,"date":"2026-11-23","description":"Leche"}'` | Encabezado `Idempotency-Key`. El ejemplo usa un alta de movimiento financiero; el encabezado es igual en los demás `POST`. | La primera petición se ejecuta y, si responde `2xx`, el resultado se guarda por usuario y clave durante 24 horas. Repetir la misma petición con la misma clave devuelve el resultado guardado con `Idempotent-Replayed: true`, sin repetir el efecto. | `422` si la clave se usa con otra petición (método, ruta o cuerpo); `409` con `Retry-After` mientras la primera sigue en curso; `400` si la clave está vacía o supera los 100 caracteres. Una respuesta de error no se guarda, de modo que reintentar con la misma clave se ejecuta de nuevo. |

**Versiones y conflictos (`ETag` / `If-Match`).** Animales, eventos sanitarios, actividades y registros financieros tienen `version`, que empieza en 1 y sube en cada modificación. Las respuestas de `GET`, `POST`, `PUT` y `PATCH` la incluyen en el cuerpo y en el encabezado `ETag: "3"`.

| Related story | HTTP | Call syntax | Parameters / body | Success response | Error responses |
|---|---|---|---|---|---|
| US-032 | PUT | `curl -X PUT "{BASE_URL}/api/v1/financial-records/7" -H "Authorization: Bearer <token>" -H "If-Match: \"1\"" -H "Content-Type: application/json" -d '{"type":"Ingreso","category":"Venta de ganado","amount":3950,"date":"2026-10-15","description":"Venta de bovinos"}'` | Encabezado `If-Match` con la versión en la que se basó el cambio; el mismo encabezado se admite en `PATCH` y `DELETE`. Sin `If-Match` gana el último en escribir y `*` acepta cualquier versión. | `200` con el recurso actualizado, `version` incrementada y `ETag`. | `412` con `{"message":"...","currentVersion":2,"current":{...}}` si la versión no coincide, sin cambiar nada; `409` si dos cambios compiten en el mismo instante; `404`; `401`; `403`. |

Ante un `412`, el cliente conserva ambas copias y aplica la regla de resolución: conservar la del servidor descarta el cambio local, y conservar la propia reenvía el cambio con `If-Match: "<currentVersion>"`.

<a id="toc-4-2-3-8-software-deployment-evidence-for-sprint-review"></a>

### 4.2.3.8. Software Deployment Evidence for Sprint Review

Los cambios del Sprint 3 se construyeron y se verificaron primero en el entorno local: el backend se ejecutó con dotnet run y MySQL local, y las aplicaciones se instalaron en el emulador Medium_Phone_API_37.0. Después, el backend y la aplicación Android se integraron en main el 2026-11-27 y el servicio publicado en Render ejecuta ya el backend del sprint (la aplicación Flutter 1.1.0 se probó contra él, incluido el pago con Stripe en modo de prueba). El 2026-11-29 se subieron los dos APK a Firebase App Distribution y se distribuyeron al grupo «Equipo AniTec», que conserva las versiones anteriores de las aplicaciones. Esta sección registra lo publicado y lo que falta comprobar.

| Product | Platform | Configuration performed | Version / Commit | Public URL or Release | Status |
|---|---|---|---|---|---|
| Landing Page | GitHub Pages | Sin cambios en este sprint. | Sin cambios | <https://adm-1acc0238-2620-13975-grupo01.github.io/anitec-landing-page/> | Publicada (sin cambios) |
| Web Services | Render | Integrada la rama feature/TS-007-idempotent-sync en main (2026-11-27) y redesplegado el servicio. Las migraciones AddVeterinarianLinkClosedAt, AddIdempotencyRecords y AddRecordVersions se aplicaron al iniciar: el 2026-11-29 el servicio devuelve version en los animales y expone los endpoints de consentimiento. | main, commit de fusión 2df902e | API: <https://anitec-backend-android.onrender.com>. Swagger: <https://anitec-backend-android.onrender.com/swagger/index.html> | Publicado (redesplegado) |
| Android | Firebase App Distribution | Integrada la rama feature/TS-007-US-020-android-sync-and-consent en main (2026-11-27), versión 0.3.0 (versionCode 4) y compilado el APK release firmado con las versiones de Room 8 y 9. Subido a App Distribution el 2026-11-29 a las 6:51 p. m. (UTC-5) con la nota «Version final anitec android». Al probarlo se halló que el escáner QR se cerraba en el release, se corrigió y la versión 0.3.1 (versionCode 5) se subió ese día a las 8:36 p. m. (UTC-5) con la nota «ultima versión corregida del app Android»; después se quitó del texto de los términos de servicio la frase que lo describía como borrador y la versión 0.3.2 (versionCode 6) se subió el 2026-11-30 a las 12:22 a. m. (UTC-5) con la nota «ultima versión corregida»; al probar el release se halló que la solicitud de acceso del veterinario fallaba, porque R8 eliminaba la clase que recibe su respuesta y la llamada no llegaba a enviarse, se conservaron las clases serializables y la versión 0.3.3 (versionCode 7) se subió ese día a las 2:26 p. m. (UTC-5) con la nota «ultima versión corregida final»; las cuatro se distribuyeron al grupo «Equipo AniTec». La actualización sobre una versión anterior usa migraciones de Room y no la migración destructiva, para conservar las operaciones pendientes de la cola. | main, commit 67c58e0, versión 0.3.3 (7) | Firebase App Distribution, proyecto «AniTec»: versión 0.3.3 (7) publicada, junto a la 0.3.2 (6), la 0.3.1 (5) y la 0.3.0 (4) (Figura 4.2.3.8.1); enlaces de invitación del grupo en el anexo | Publicada |
| Flutter | Firebase App Distribution | Compilado el APK release 1.1.0+2 con la misma clave de firma de la 1.0.0 (versionCode 2) y comprobada su instalación sobre la 1.0.0 en el emulador, con la sesión conservada. Subido a App Distribution el 2026-11-29 a las 6:53 p. m. (UTC-5) con la nota «versión final anitec flutter» y distribuido al grupo «Equipo AniTec». Tras quitar la frase de borrador de los términos de servicio se compiló la 1.1.1+3 (versionCode 3, misma firma), que se subió el 2026-11-30 a las 12:23 a. m. (UTC-5) con la nota «ultima versión flutter corregida» y se distribuyó al mismo grupo. | Versión 1.1.1+3, main, commit 73b8c4d | Firebase App Distribution, proyecto «AniTec»: versión 1.1.1 (3) publicada, junto a la 1.1.0 (2) (Figura 4.2.3.8.2); enlaces de invitación del grupo en el anexo | Publicada |

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-8-06-firebase-android-0-3-3.png" alt="App Distribution con la aplicación AniTec seleccionada: las versiones 0.3.3 (7), 0.3.2 (6), 0.3.1 (5) y 0.3.0 (4), invitadas a 3 verificadores, junto a las versiones 0.2.0 anteriores" width="600">
  <p><i>Figura 4.2.3.8.1. Versiones 0.3.3 (7), 0.3.2 (6), 0.3.1 (5) y 0.3.0 (4) de la aplicación Android en Firebase App Distribution. Fuente: elaboración propia (captura de Firebase).</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-4/sprint3/fig-4-2-3-8-05-firebase-flutter-1-1-1.png" alt="App Distribution con la aplicación AniTec Flutter seleccionada: las versiones 1.1.1 (3) y 1.1.0 (2), invitadas a 3 verificadores, junto a la versión 1.0.0 anterior" width="600">
  <p><i>Figura 4.2.3.8.2. Versiones 1.1.1 (3) y 1.1.0 (2) de la aplicación Flutter en Firebase App Distribution. Fuente: elaboración propia (captura de Firebase).</i></p>
</div>

**Pasos del despliegue (Web Services):** los dos primeros se completaron y los dos últimos siguen pendientes.

1. Hecho: las ramas de trabajo se integraron en main el 2026-11-27; el push a main inicia el despliegue automático en Render.
2. Hecho: el servicio aplicó las tres migraciones al iniciar sobre la base publicada, porque el 2026-11-29 devuelve version en los animales y los endpoints de consentimiento figuran en su Swagger.
3. Verificar el servicio publicado con el flujo de consentimiento (solicitud de un veterinario y respuesta del ganadero), una repetición con la misma `Idempotency-Key` y una edición con `If-Match` desfasado.
4. Capturar en el Swagger publicado los endpoints de la sección 4.2.3.7.

**Pasos para las aplicaciones móviles:** la versión de Android se incrementó a 0.3.0 (versionCode 4) después a 0.3.1 (versionCode 5) con la corrección del escáner QR después a 0.3.2 (versionCode 6) con los términos de servicio sin la frase de borrador y por último a 0.3.3 (versionCode 7) con la corrección de la solicitud de acceso del veterinario; el APK release se generó con ./gradlew assembleRelease, se subió a App Distribution el 2026-11-29 y se distribuyó al grupo «Equipo AniTec». La aplicación Flutter 1.1.0+2 se subió y distribuyó el mismo día y la 1.1.1+3, con los términos corregidos, el 2026-11-30. Falta confirmar con el grupo, instalando desde Firebase sobre la versión anterior, que las actualizaciones conservan la sesión y, en Android, la cola de operaciones.

<a id="toc-4-2-3-9-team-collaboration-insights-during-sprint"></a>

### 4.2.3.9. Team Collaboration Insights during Sprint

Esta sección interpreta la participación del equipo a partir de las tareas del Sprint Backlog (sección 4.2.3.3), de los commits de los repositorios y de la colaboración por producto. Las métricas se analizan en contexto y no se usan de forma aislada para medir aporte. Los repositorios del proyecto son:

- Informe: <https://github.com/ADM-1ACC0238-2620-13975-Grupo01/Informe>
- Landing Page: <https://github.com/ADM-1ACC0238-2620-13975-Grupo01/anitec-landing-page>
- Web Services: <https://github.com/ADM-1ACC0238-2620-13975-Grupo01/anitec-backend>
- Android: <https://github.com/ADM-1ACC0238-2620-13975-Grupo01/anitec-android>
- Flutter: <https://github.com/ADM-1ACC0238-2620-13975-Grupo01/anitec-flutter>

Los commits del sprint registrados hasta la fecha son 7 en el backend, 16 en Android y 44 en Flutter (sin contar las cinco fusiones de los módulos), todos en ramas de trabajo con el formato Conventional Commits y con las historias o tareas técnicas relacionadas en el mensaje.

| Integrante | Productos / aspectos | Contribución en el sprint | Evidencia | Reflexión |
|---|---|---|---|---|
| Sebastian Martin Beingolea Montalvo | Backend; despliegue | Backend: consentimiento veterinario con sus estados (Pending, Accepted, Rejected y Revoked), claves de idempotencia para no duplicar operaciones y versiones de los registros con ETag e If-Match, con sus migraciones. Tiene asignadas también la protección de las credenciales y los datos, el redespliegue en Render y la corrección de registros sanitarios (US-018), que sigue pendiente. | Tareas T-062, T-063, T-064, T-078, T-079 y T-080 del Sprint Backlog 3 (sección 4.2.3.3). | Aprendí que un reintento sin clave de idempotencia puede duplicar un registro, y que con una clave por operación el servidor responde lo mismo la segunda vez. También que, para detectar ediciones simultáneas, el servidor debe comparar la versión de If-Match con la actual y responder 412 con la copia vigente. Entendí que las migraciones se aplican al iniciar el servicio en Render, por lo que hay que cuidarlas tanto como el código. |
| Josep Eliu Melgarejo Quiroz | Android; Flutter (veterinario); documentación | Android: una clave de idempotencia por operación guardada en la cola, pantalla de consentimiento del ganadero y resolución de conflictos con un diálogo de tres salidas. Flutter: inicio del veterinario, pacientes e historial clínico. Documentó el Sprint 3 en el informe. | Tareas T-065, T-066, T-067, T-076 y T-084 del Sprint Backlog 3 (sección 4.2.3.3). | Aprendí que la clave de idempotencia debe crearse antes del primer intento y conservarse en la cola, para que no cambie entre reintentos. El diálogo de conflicto me mostró que el usuario necesita ver qué difiere para elegir con criterio. También comprobé que reproducir los flujos en el emulador descubre defectos que las pruebas unitarias no ven. |
| Saul Ortega Muñoz | Android (recordatorios); Flutter | Android: recordatorios locales con WorkManager a las 08:00 y permiso de notificaciones. Flutter: base local con drift, cola de operaciones con conflictos, navegación por rol, pagos con Stripe y escáner QR. | Tareas T-068, T-077, T-081 y T-086 del Sprint Backlog 3 (sección 4.2.3.3). | Aprendí que WorkManager no garantiza la hora exacta de una notificación, así que hay que documentar ese límite. La persistencia local con drift me obligó a decidir qué se encola sin conexión y qué exige red. Descubrí que si dos procesos abren la misma base de SQLite aparece el error «database is locked», y que hay que compartir la conexión. |
| Luciana Celeste Sanchez Silva | UX/UI; Android; Flutter | Android: acciones de atender, reprogramar y cancelar una actividad, próximo control como actividad, contraste WCAG AA y nombres accesibles. Flutter: fincas, corrales y animales (lista, formulario, lote y foto), finanzas, analíticas y dispositivos. | Tareas T-069, T-070, T-071, T-072, T-082 y T-085 del Sprint Backlog 3 (sección 4.2.3.3). | Aprendí que un color que se ve bien puede no cumplir la accesibilidad: el verde principal sobre crema tenía un contraste de 3,46:1 y tuvimos que oscurecer el verde de los textos pequeños hasta 5,7:1 para llegar a WCAG AA. Con el texto al 200 % algunas filas se desbordan, por lo que hay que probar ese caso en cada pantalla. Me quedó claro que la accesibilidad se diseña desde el inicio. |
| Giuseppe Villanueva Rodriguez | Testing; Flutter; documentación y despliegue | Android: revisión de accesibilidad documentada, pruebas de integración con servidor falso y pruebas de interfaz de punta a punta. Flutter: sanidad, actividades y recordatorios, envío en segundo plano, accesibilidad, pruebas automáticas y la versión 1.1.0. | Tareas T-073, T-074, T-075, T-083, T-087 y T-088 del Sprint Backlog 3 (sección 4.2.3.3). | Aprendí que una prueba de integración con un servidor falso que sigue las reglas del API detecta errores que las pruebas unitarias no ven. También que, antes de distribuir una versión, hay que comprobar que la actualización conserva la sesión y la cola pendiente del usuario. Entendí que automatizar las pruebas de los flujos críticos evita que un cambio rompa lo que ya funcionaba. |

Los analíticos de colaboración y de commits de GitHub (**Insights → Contributors** y **Insights → Commits**) de cada repositorio solo cuentan los commits de la rama principal; las ramas del sprint ya están integradas en `main`, por lo que pueden consultarse allí.

**Conclusión del trabajo en equipo.** A la fecha de redacción, el sprint entregó el consentimiento del ganadero sobre el acceso veterinario, la sincronización con claves de idempotencia y detección de conflictos, los recordatorios locales de las actividades, el contraste y los nombres accesibles de las pantallas principales de Android y las pruebas automáticas de los flujos críticos. La aplicación Flutter alcanzó la versión 1.1.0 con el mismo alcance funcional que Android, base local, sincronización también en segundo plano y accesibilidad verificada. El backend pasó de 150 a 226 pruebas, Android de 214 a 309 pruebas unitarias y de 16 a 42 instrumentadas, y Flutter de 88 a 692 pruebas. De las 17 historias, 16 están completas (algunas con una limitación) y 1 queda pendiente; el backend y las aplicaciones están integrados en main, el servicio publicado se redesplegó y las dos aplicaciones se distribuyeron en Firebase App Distribution el 2026-11-29, y sigue abierta la corrección de registros sanitarios con trazabilidad (US-018). Como aprendizajes, el equipo destaca que reproducir los flujos en el emulador descubrió defectos que las pruebas unitarias no cubrían (botones fuera de vista, totales visibles sin consentimiento y campos vacíos que no viajaban), que una prueba de integración con un servidor falso que sigue las reglas del API detecta errores de lectura del cuerpo de las respuestas, y que fijar el contraste con una prueba evita que la accesibilidad se degrade al cambiar el tema. Como límites conocidos, los recordatorios se programan a las 08:00 y WorkManager no garantiza la hora exacta, la actividad creada desde el próximo control no queda enlazada al registro sanitario, If-Match no se envía todavía en las eliminaciones ni en el cambio de estado de un animal, la etiqueta «Actividades» de la barra inferior se recorta con texto mayor al 100 %, no se recorrió TalkBack con gestos en cada pantalla y el tiempo de respuesta de las operaciones frecuentes no se midió de forma sistemática.
